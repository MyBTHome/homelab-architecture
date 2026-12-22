# Page 2: Multi-Engine Database Backup Pipeline

## Overview
Homelab centralizes daily logical dumps for all containerized database engines running on `apptainer.example.com` (**MariaDB**, **PostgreSQL**, and **MongoDB**) onto a dedicated mounted storage volume (`/mnt/db`).

## Repository & Runtime Details
* **Playbook:** `playbooks/backup_databases.yml`
* **Payload Script:** `files/dbbackups.sh`
* **Target Host:** `apptainer.example.com` (`Apptainer` inventory)
* **Variable Groups:** `SMTP Credentials`
* **Local Log Mirror:** `/var/log/db_backup_latest.log`

## Execution Workflow
1. **Mountpoint Safety Guard:** Verifies `mountpoint -q /mnt/db` before writing any data. If unmounted, the script aborts immediately (`exit 1`) to prevent filling the host root filesystem.
2. **Dynamic Catalog Discovery:** Queries each database engine (`db-maria`, `db-postgres`, `db-mongo`) using root secrets mounted in `/srv/docker_secrets/`, automatically backing up newly added application databases while excluding system schemas (`information_schema`, `performance_schema`, `mysql`, `sys`, `postgres`, `admin`, `config`, `local`).
3. **Compressed Export:** Streams dumps through `gzip` with `set -o pipefail` enabled into `/mnt/db/<engine>/<db_name>/<db_name>_YYYYMMDD.sql.gz` (or `.archive.gz` for MongoDB).
4. **Retention Pruning:** Deletes archive files older than **7 days** (`-mtime +7`) and purges empty directories for retired databases.
5. **HTML Summary Reporting:** Parses `SUMMARY_OK:` and `SUMMARY_FAIL:` markers from script stdout and dispatches a formatted HTML status report from the Semaphore control node.