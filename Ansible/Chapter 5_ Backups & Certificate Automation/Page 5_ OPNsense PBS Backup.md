# Page 5: OPNsense PBS Backup

## Overview
This playbook automates daily off-host backups of the live OPNsense firewall configuration (`config.xml`) to Proxmox Backup Server (`pbs-primary.example.com`). Because OPNsense runs on FreeBSD rather than Debian/Ubuntu, the backup script executes locally on the Ubuntu-based **Ansible Semaphore** control node (`localhost`), pulls the active XML configuration over the OPNsense REST API, verifies its structure, and pushes it to PBS using `proxmox-backup-client`.

<p class="callout info"><strong>Centralized Retention:</strong> Client-side pruning is intentionally omitted from the script. Retention (<code>Last: 1, Daily: 7, Weekly: 4, Monthly: 3</code>) is enforced centrally on PBS datastore <code>Seagate</code> at <code>2:30 AM</code> daily, followed by Garbage Collection at <code>3:00 AM</code>.</p>

## Architecture & Execution Flow

| Component | Detail |
| :--- | :--- |
| **Semaphore Template** | `Backup OPNsense (PBS)` |
| **Playbook** | `playbooks/backup_opnsense_pbs.yml` |
| **Script** | `files/pbs_opnsense_backup.sh` |
| **Schedule** | `15 2 * * *` (2:15 AM CST Daily) |
| **Target Host** | `localhost` (Ansible Semaphore node) |
| **PBS Destination** | `pbs-primary.example.com:8007` → Datastore `Seagate` → `host/opnsense` |
| **Variable Groups** | `OPNsense API`, `PBS Credentials`, `SMTP Credentials` |

## Workflow Steps
1. **TLS Fingerprint Verification:** Queries `pbs-primary.example.com:8007` via `openssl s_client` to dynamically populate `PBS_FINGERPRINT` so `proxmox-backup-client` validates the self-signed PBS certificate non-interactively.
2. **API Config Download:** Authenticates against `https://example.com` using the `ansible` API user (assigned group privilege **Diagnostics: Configuration History**) and writes to a temporary file in `/var/backups/opnsense/`.
3. **XML Sanity Check & Rotation:** Confirms the downloaded file is non-empty and contains `<opnsense>` before replacing the previous local staging copy (`opnsense-config_YYYYMMDD.xml`).
4. **PBS Push & HTML Report:** Uploads `opnsense_config.pxar` to `host/opnsense` on PBS with `no_log: true` enabled on credentialed tasks, strips ANSI escape codes from `stdout_lines`, and emails a formatted HTML summary report.

## Disaster Recovery Procedure
1. Install a matching or newer version of **OPNsense** on replacement hardware/VM and configure basic WAN/LAN access.
2. Open the **PBS WebUI** (`https://example.com`) → **Datastore (`Seagate`)** → **Content** → `host/opnsense` and download the latest `opnsense-config_YYYYMMDD.xml` from `opnsense_config.pxar`.
3. In the fresh OPNsense WebUI, navigate to **System → Configuration → Backups**, upload `opnsense-config_YYYYMMDD.xml`, and reboot (OPNsense will automatically reinstall any configured packages once internet access initializes).