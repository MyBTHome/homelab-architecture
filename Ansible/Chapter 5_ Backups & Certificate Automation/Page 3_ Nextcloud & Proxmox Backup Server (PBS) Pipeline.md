# Page 3: Nextcloud & Proxmox Backup Server (PBS) Pipeline

## Overview
Off-host incremental backups of Nextcloud user storage (`/dir/cloud-storage/`) and a point-in-time dump of `nextcloud_db` are pushed directly to [`pbs-primary Backup Server`](https://example.com) using `proxmox-backup-client`.

## Repository & Runtime Details
* [`Playbook`](https://github.com) Github Ansible Playbooks
* [`Payload Script`](https://github.com) Github Ansible Files
* [`Semaphore PBS Credentials`](https://<service>.example.com/project/1/environment) (`pbs_repository`)
* [`OpenBao Secrets`](https://<service>.example.com/ui/vault/secrets/<org>/<repo>) (`pbs_password`, `mariadb_root_password`, `smtp_*`)
* **Local Log Mirror:** `/var/log/pbs-nextcloud.log`

## Execution Workflow
1. **Credential & Fingerprint Handling:** Ansible dynamically fetches `pbs_password` (from OpenBao `<org>/<repo>`) and `mariadb_root_password` (from OpenBao `secret/docker-host`), while Semaphore injects `pbs_repository` from `PBS Credentials` without storing secrets in GitHub. The script dynamically extracts the current SHA-256 TLS certificate fingerprint from `<service>.example.com:8007` via `openssl s_client`.
2. **Maintenance Mode & Database Staging:** Enables Nextcloud maintenance mode (`occ maintenance:mode --on`), dumps `nextcloud_db` from `mariadb-host` using `--single-transaction` into `/dir/cloud-storage/database_backups/clouddb_YYYYMMDD.sql` *(uncompressed for optimal PBS zstd chunk deduplication)*, replaces the previous local dump, and writes `RESTORE_README.txt` before disabling maintenance mode on exit.
3. **Metadata-Mode PBS Backup:** Executes `/usr/bin/proxmox-backup-client backup cloud_data.pxar:/dir/cloud-storage/ --change-detection-mode metadata` for high-speed chunk deduplication.
4. **PBS Snapshot Retention:** Retention pruning is managed centrally by PBS datastore prune/GC schedules (`Keep Last: 1`, `Keep Daily: 7`, `Keep Weekly: 2`).
5. **HTML Summary Reporting:** Captures the trailing 35 lines of PBS transfer and deduplication statistics and emails an HTML report via `community.general.mail`.