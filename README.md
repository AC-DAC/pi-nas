# Pi-NAS

Self-hosted NAS on a Raspberry Pi 4B. Replaces an end-of-life network-attached storage device with a maintainable, documented alternative using commodity hardware and open-source software.

---

## Architecture

```
Computer
  |
  | rsync over SSH (daily, anacron)
  |
Router (ethernet)
  |
Raspberry Pi 4B (Debian Trixie ARM64) — fixed IP via DHCP reservation on the router
  |
  +-- Powered USB Hub
        |
        +-- NVMe Enclosure --> 1TB NVMe SSD
        +-- NVMe Enclosure --> 1TB NVMe SSD
              |
              mdadm RAID 1
                    |
                    ext4 filesystem
                          |
                          /mnt/nas
                                |
                                +-- FileBrowser Quantum (LAN only)
                                +-- apps/    live app data, incl. the observability stack
                                +-- backups/ nightly and daily backups

Internet
  |
Cloudflare Edge (Brisbane/Sydney)
  |
  | Cloudflare Tunnel (outbound, no open ports)
  |
Raspberry Pi 4B
  |
  Nginx → Aersia web player
```

---

## Stack

| Layer | Component | Notes |
|---|---|---|
| OS | Debian Trixie ARM64 | |
| RAID | mdadm RAID 1 (software mirror) | |
| Filesystem | ext4 | |
| File manager | FileBrowser Quantum | LAN only |
| Backup | rsync over SSH via anacron | |
| External access | Cloudflare Tunnel | Replaces port forwarding — ISP-agnostic |
| Metrics | Prometheus + Grafana + Node Exporter | On the Pi (Docker Compose), data on the array |
| Logs | Grafana Alloy + Loki + Grafana | On the Pi, data on the array |
| Alerting | Grafana alert rules → email | Prometheus + Loki alert rules |
| Service management | systemd | |

---

## Design Decisions

### What was evaluated and rejected

**Raspberry Pi 5** — PCIe NVMe support via HAT eliminates the USB power budget constraint entirely. Ended up not selected because the Pi 4B was already in service and a powered hub resolves the power limitation at lower cost. Pi 5 remains the cleaner hardware choice for a greenfield build.

**OpenMediaVault** — Designed for clean OS installs. Would conflict with existing Nginx, Certbot, and cron configuration already running on the Pi for another project. Rejected in favour of composing individual tools.

**Samba** — Initially considered for Time Machine support. Dropped when Time Machine was dropped; it requires AFP emulation via the `fruit` module and is all-or-nothing. rsync handles the actual backup requirement with less complexity.

**Time Machine** — Cannot be scoped to a single folder. It snapshots the full system state regardless of exclusions. rsync is selective by design.

**Port forwarding + dynamic DNS** — Originally used on previous ISP. Replaced by Cloudflare Tunnel after ISP change to a residential plan that blocks inbound ports 80/443. Tunnel is also more secure — no open inbound ports, no dynamic DNS maintenance, ISP-agnostic.

**WireGuard VPN** — The correct long-term solution for remote access, but deferred. One-time setup cost, near-zero maintenance after.

**Filebrowser (original)** — v2.63.4 has an unresolved routing bug (`e.params.catchAll is not iterable`). Switched to FileBrowser Quantum, the actively maintained fork.

**cron** — Skips missed jobs. If the computer is asleep or the connection drops, the backup simply doesn't run. anacron runs missed jobs on next availability; correct behaviour for a backup that doesn't need to run at a specific clock time.

**DHCP reservation for Pi static IP** — Unreliable when router reboots cause IP reassignment before reservation takes effect. Replaced with static IP configured directly on the Pi via systemd-networkd. **Superseded (October 2026):** the Pi now runs NetworkManager, with its IP fixed by a DHCP reservation on the router.

**Promtail for log shipping** — Promtail was removed from Loki releases at v3.x and receives no security updates. Grafana Alloy is the supported replacement. Installed from the official Grafana apt repository so it receives security patches via `apt upgrade`.

---

## Hardware Constraint: Pi 4B USB Power Budget

The Pi 4B has a 1.2A shared budget across all USB-A ports. Two bus-powered NVMe enclosures exceed this on spin-up; confirmed via `dmesg`.

Resolution: A powered USB hub with independent PSU. Drives draw from the hub PSU, Pi sees normal USB traffic.

This is a known limitation when using the Pi 4B outside its original design intent. It's not a flaw, it's a constraint to design around.

---

## Backup Scope

**From the computer:** daily dated snapshots of selected folders over rsync/SSH, managed by anacron (tolerates missed runs). Each snapshot lives in `backups/<device>/YYYY-MM-DD/`; unchanged files are hard links to the previous day (`rsync --link-dest`), so a day costs only what changed, and 30 days are kept. A deletion or corruption on the source no longer wipes the only copy, which a plain mirror would. The copy is root-only (`--chmod=D700,F600 --chown=root:root`): FileBrowser can't read it, and restores go over SSH with sudo. Re-downloadable model files are excluded. A wrapper script captures the exit code of every rsync job and writes a `backup_last_success` metric to Node Exporter's textfile collector — making backup health visible in Prometheus without log parsing.

**On the Pi:** live app data sits on the array under `apps/`, never the SD card, and each service has `RequiresMountsFor=/mnt/nas` so it won't start on a bare mountpoint. Nightly jobs write dated, root-only copies to `backups/`: SQLite databases via `sqlite3 .backup` (30 kept), the observability stack as a tarball taken with the stack briefly stopped (7 kept), and what a rebuild of the Pi needs (Pi-hole Teleporter export, package and unit lists, and whole folders such as `/etc` and the home directory rather than a file list, which goes stale; 30 kept). The config itself stays on the SD card, because DNS, the tunnel and nginx must not depend on the array mounting. Each job records its own success timestamp, so a single stale job alerts by name. Every backup has been restored to a scratch directory and checked (integrity, row counts, checksums), and in December 2026 the Pi was rebuilt on a new boot card from them and a copy of the old card.

---

## Security Posture

- **Least privilege** — FileBrowser Quantum runs as a dedicated system user with no login shell
- **LAN only** — FileBrowser not exposed publicly; no open inbound ports on router
- **SSH key auth** — passwordless SSH uses ed25519 key pair, no password auth
- **FileBrowser credentials** — the admin password lives in its database (mode 0600, backed up nightly), not in the config file
- **Cloudflare Tunnel** — external access via outbound-only tunnel; origin server never directly reachable from internet
- **CVE response** — updated to latest stable same session as release (path traversal in public shares, GHSA-qqqm-5547-774x)
- **Intrusion detection** — fail2ban active (3-strike, 30-day SSH ban); SSH brute force Grafana alert fires on >5 refused logins in 5 minutes
- **Centralised logging** — the Pi's systemd journal and the router's system log shipped to Loki via Alloy; UFW blocks, SSH failures, and sudo events queryable in Grafana

---

## Operational Reliability

- `nofail` flag in `/etc/fstab` — Pi boots normally if array fails to mount
- UUID-based fstab entry — array mounts correctly regardless of device name (`md127` varies by boot)
- systemd `Restart=on-failure` — FileBrowser Quantum and cloudflared restart automatically on crash
- mdadm write-intent bitmap — on power loss, only changed regions resync rather than the full array
- Monthly mdadm scrub (`mdcheck` systemd timers) — reads and compares both mirrors to catch bad blocks before a disk is needed
- Early-warning alert on USB/UAS link resets and disk I/O errors — these precede mdadm dropping a disk from the array
- Fixed IP via DHCP reservation on the router (NetworkManager on the Pi)
- Persistent journald logging — crash evidence survives reboots (`/var/log/journal`)
- tmux — long-running rsync sessions survive SSH disconnects

---

## Monitoring & Observability

System health is monitored via a Prometheus + Grafana stack for metrics and a Loki + Grafana stack for logs. All of it runs on the Pi: Prometheus, Loki and Grafana via Docker Compose (data on the array), with Grafana Alloy and Node Exporter as systemd services. Two external checks from a phone cover what the Pi can't report on itself (see Design Decisions).

### Screenshot

![Pi Monitor Dashboard](assets/screenshots/grafana-pi-monitor.png)

### Metrics Stack

| Layer | Component |
|---|---|
| Metrics collection | Node Exporter (port 9100, LAN only) |
| Metrics storage | Prometheus (on the Pi, `127.0.0.1:9090`, scrapes every 15s) |
| Visualisation | Grafana — Pi Monitor dashboard |
| Alerting | Grafana alert rules → email |

### Logs Stack

| Layer | Component |
|---|---|
| Log collection | Grafana Alloy (systemd service on Pi) |
| Log storage | Loki (on the Pi, `127.0.0.1:3100`) |
| Visualisation | Grafana — Pi System Logs panel |
| Alerting | Grafana alert rules → email (LogQL-based) |

Alloy tails the systemd journal and ships all events to Loki with `job="pi"` and `host="rp4b-berrygood"` labels. It also receives the router's system log over UDP (`job="router"`), on a port the firewall opens to the router only. UFW blocks, SSH authentication failures, sudo sessions, and cron events are all visible and queryable in Grafana alongside the metrics panels.

### Dashboard — Pi Monitor

| Panel | Source | Metric / Query |
|---|---|---|
| CPU Usage % | Prometheus | `rate(node_cpu_seconds_total)` — idle inverted |
| Memory Available % | Prometheus | `node_memory_MemAvailable_bytes` |
| Disk Usage % | Prometheus | Root filesystem (`/`) |
| NAS Disk Usage % | Prometheus | NAS mount (`/mnt/nas`) |
| Load Average | Prometheus | `node_load1` |
| Pi System Logs | Loki | `{job="pi"}` |

### Custom Metrics — Textfile Collector

**`backup_last_success`** — Written by the backup wrapper script after each anacron run. Value `1` if all rsync jobs exited cleanly, `0` if any job failed.

**`backup_job_last_success_timestamp{backup="<job>"}`** — Written by a small `backup-mark <job>` helper when a Pi-side backup job succeeds. One series per job, so a stale alert names the job.

**`pihole_dns_last_success_timestamp`** — Written every 2 minutes when Pi-hole answers a test query, so a DNS stall alerts even while the service looks up.

**`os_security_updates_pending`** — Written by a daily check that refreshes the package lists and counts waiting Debian security updates.

RAID health needs no custom metric: it comes from Node Exporter's native `node_md_*` series (see Design Decisions). An early `raid_health` script was retired in December 2026.

### Alert Rules

Provisioned from git (read-only in the Grafana UI). All route to email and repeat at most once every 24 hours.

| Rule | Datasource | Condition | Pending |
|---|---|---|---|
| RAID Health | Prometheus | `node_md_disks_required - node_md_disks{state="active"} > 0`, or host up but array metrics missing | 5m |
| Disk link errors | Loki | Any `uas_eh_abort_handler`, `USB disconnect` or disk I/O error in the last hour | None |
| SD card errors | Loki | Any read/write or ext4 error on the boot card in the last 24 hours | None |
| Disk space low | Prometheus | `/` or `/mnt/nas` more than 85% full (one alert per disk) | 30m |
| Pi-hole not answering DNS | Prometheus | No successful test query for > 6 minutes | 1m |
| Pi NAS unreachable | Prometheus | `up{job="pi"} == 0` | 10m |
| Backup Last Success | Prometheus | `backup_last_success == 0` | 1h |
| Backup Stale | Prometheus | Backup metric not written for > 36h | None |
| Pi Backup Stale | Prometheus | Any Pi-side backup job's last success > 26h old (one alert per job) | None |
| Certbot renewal failed | Loki | A failed certbot renewal in the journal | None |
| High CPU | Prometheus | CPU > 80% | 10m |
| Pi temperature high | Prometheus | > 70 °C | 10m |
| SSH Brute Force | Loki | More than 5 refused logins in 5 minutes | 1m |

The SSH rule first matched `Failed password`, which a key-only server never logs, so it could never have fired. It now matches the lines sshd writes when a login without a valid key is dropped.

A second provisioned group covers updates: Pi-hole, `cloudflared` and OS security updates available, and any of those checks failing.

Metric rules keep their last state on missing data rather than resolving and re-firing. Host unreachable covers the case that hides: with no fresh data, every other rule would stay silently in its last state. Log-based rules treat no data as OK (no failed logins means no log lines).

### Design Decisions

**Monitoring moved onto the Pi (November 2026)** — it originally ran on a separate host (a laptop) so the observer wouldn't share a failure domain with the system it watches. In practice the laptop was the weak link: sleep gaps caused false and re-firing alerts, the stack depended on a desktop app starting at login, and there was no monitoring while the laptop was off or away. The Pi had the headroom (about 0.5 GB of 3.8 GB used; the stack needs about 0.8 GB). The shared failure domain is covered from outside instead:
- **Pi down:** a phone uptime monitor checks a site served from the Pi.
- **Grafana down while the Pi is up:** the same monitor checks Grafana's `/api/health` through the Cloudflare Tunnel, behind Cloudflare Access that admits only the enrolled phone (device posture, not a secret in the URL).
- **Prometheus or Loki down while Grafana is up:** Grafana's own datasource-error alerts.

Data lives on the array, never the SD card, and Docker won't start until the array is mounted. Dashboards are exported to git, alongside the already-provisioned alert rules and data sources, so everything except metric and log history can be rebuilt from the repo.

**Textfile collector over log scraping for metrics** — anacron exit codes are not natively exposed by Node Exporter. A wrapper script captures the exit code and writes a `.prom` file. Simpler and more reliable than parsing journal logs.

**Alloy over Promtail** — Promtail was removed from Loki releases at v3.x and is no longer maintained. Alloy is the supported replacement, installed from the official Grafana apt repository. Functionally equivalent for this use case — tail journal, attach labels, ship to Loki.

**Loki label override** — Alloy's default behaviour sets the `job` label to the internal component name (`loki.source.journal.pi_journal`). A `loki.relabel` block forces `job="pi"` for consistent, readable label values in Grafana queries.

**Binary metric for backup** — `1` (healthy) or `0` (unhealthy). No intermediate states. Alert condition is unambiguous.

**Native mdadm metrics over a custom script for RAID** — Node Exporter already exposes required vs active disks per array. The rule alerts on missing mirrors directly, with no cron job to fail silently. Native metrics vanish if the array is not assembled, so the rule also fires when the host is up but the array's metrics are missing.

**Early warning from kernel logs** — a failing USB link logs resets well before mdadm drops the disk. Alerting on those lines in Loki gives time to act while the mirror is still intact.

**24h repeat interval** — the Grafana default (4h) turned one ongoing fault into several emails a day. One reminder a day keeps an unresolved fault visible without training the reader to ignore it.

**Metric labels** — Custom metrics must not define a `job` label in `.prom` files. Prometheus rewrites conflicting labels to `exported_job`, breaking alert queries.

---

## Configuration

### `/opt/filebrowser/config.yaml`

```yaml
http:
  port: 8080
  baseURL: "/"
server:
  database:
    path: /mnt/nas/apps/filebrowser/filebrowser.sqlite
  cacheDir: /opt/filebrowser/tmp
  sources:
    - path: "/mnt/nas"
      config:
        defaultEnabled: true
auth:
  methods:
    password:
      enabled: true
```

### `/etc/systemd/system/filebrowser.service`

```ini
[Unit]
Description=FileBrowser Quantum
After=network.target

[Service]
Type=simple
User=filebrowser
WorkingDirectory=/opt/filebrowser
ExecStart=/usr/local/bin/filebrowser -c /opt/filebrowser/config.yaml
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

### `/etc/cloudflared/config.yml`

```yaml
tunnel: <tunnel-id>
credentials-file: /etc/cloudflared/<tunnel-id>.json
ingress:
  - hostname: aersia.alexchuc.au
    service: https://localhost:443
    originRequest:
      noTLSVerify: true
  - service: http_status:404
```

### `/etc/alloy/config.alloy` (journal part)

```hcl
loki.source.journal "pi_journal" {
  forward_to = [loki.relabel.pi_labels.receiver]
  labels = {
    host = "rp4b-berrygood",
  }
}

loki.relabel "pi_labels" {
  forward_to = [loki.write.default.receiver]

  rule {
    target_label = "job"
    replacement  = "pi"
  }
}

loki.write "default" {
  endpoint {
    url = "http://localhost:3100/loki/api/v1/push"
  }
}
```

---

## Updates

Notify automatically, update deliberately — every update keeps exactly one previous version to roll back to.

- **Monitoring stack (Prometheus, Grafana, Loki):** images pinned to exact versions in Docker Compose. Self-hosted [Renovate](https://docs.renovatebot.com/) runs on GitHub Actions, signed in as a private GitHub App so its PRs trigger email notifications, and opens PRs weekly (security fixes any time) once a new release is 7 days old. Each PR is reviewed against the release notes and open upstream issues, merged, then applied with `docker compose up -d`.
- **FileBrowser Quantum:** version pinned in Ansible vars (also tracked by Renovate). An Ansible playbook stops the service, keeps the current binary and database as `.prev`, installs the new release, health-checks the web UI, and restores the previous version automatically if the check fails.
- **Cloudflare Tunnel (`cloudflared`):** installed from Cloudflare's apt source with auto-update off. A daily systemd timer compares the installed and available versions and logs the result to the journal → Alloy → Loki; Grafana emails when an update is available, when the check keeps failing, or when a rolled-back binary no longer matches the installed package. An Ansible playbook keeps the current binary, updates, checks the service, the tunnel's connections and a public site through the tunnel, and puts the previous binary back (and holds the package) if any check fails.
- **OS packages:** a daily check refreshes the package lists and Grafana emails when Debian security updates are waiting. They are applied by hand.

---

## Maintenance

```bash
# Array health
cat /proc/mdstat

# Detailed array status
sudo mdadm --detail /dev/md127

# NAS mount status
df -h | grep nas

# Tunnel status
sudo systemctl status cloudflared

# Service status
sudo systemctl status filebrowser

# Alloy (log shipper) status
sudo systemctl status alloy
sudo journalctl -u alloy -f

# Verify Loki receiving logs
curl -s "http://localhost:3100/loki/api/v1/label/job/values" | python3 -m json.tool

# Backup metric
cat /var/lib/node_exporter/textfile_collector/backup_all.prom

# Backup log
cat /var/log/backup-all.log | tail -20

# Backup job history
sudo journalctl | grep "macbook-backup-all" | tail -5

# Force manual backup
sudo bash /usr/local/bin/backup-all.sh

# Update FileBrowser Quantum
sudo systemctl stop filebrowser
curl -fsSL -o filebrowser https://github.com/gtsteffaniak/filebrowser/releases/latest/download/linux-arm64-filebrowser
chmod +x filebrowser
sudo mv filebrowser /usr/local/bin/filebrowser
sudo systemctl start filebrowser
```

---

## Related Projects

- [aersia-vip-player-android](https://github.com/AC-DAC/aersia-vip-player-android) — self-hosted music player, also running on this Pi
