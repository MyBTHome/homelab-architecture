# Page 2: Multi-Engine Database Backup Pipeline

## Overview
Homelab centralizes daily logical dumps for all containerized database engines running on `<service>.example.com` (**MariaDB**, **PostgreSQL**, and **MongoDB**) onto dedicated mounted storage (`/dir/appdata/db`).

## Repository & Runtime Details
* **Playbook:** `playbooks/backup_databases.yml`
* **Payload Script:** `files/dbbackups.sh`
* **Target Host:** `<service>.example.com` (`docker-host` inventory)
* **Variable Groups:** `OpenBAO`, `SMTP Credentials` *(non-secret `smtp_to` recipient only)*
* **Local Log Mirror:** `/var/log/db_backup_latest.log`

## Execution Workflow
1. **Dynamic Credential Retrieval (`OpenBao`):** `backup_databases.yml` includes `tasks/load_openbao_secrets.yml` for shared SMTP credentials (`secret/<engine-or-scope>`) and fetches `MARIADB_ROOT_PASSWORD`, `POSTGRES_ROOT_PASSWORD`, and `MONGO_ROOT_PASSWORD` from `secret/docker-host` via OpenBao's KV v2 API (`no_log: true`), passing them into `files/dbbackups.sh` via environment variables (`M_PASS`, `P_PASS`, `MO_PASS`).
2. **Mountpoint Safety Guard:** Verifies `mountpoint -q /dir/appdata` before writing any data. If unmounted, the script aborts immediately (`exit 1`) to prevent filling the host root filesystem.
3. **Dynamic Catalog Discovery:** Queries each database engine (`mariadb-host`, `postgres-host`, `mongo-host`), automatically backing up newly added application databases while excluding system schemas (`information_schema`, `performance_schema`, `mysql`, `sys`, `nextcloud_db`, `postgres`, `admin`, `config`, `local`).
4. **Compressed Export:** Streams dumps through `gzip` with `set -o pipefail` enabled into `/dir/appdata/db/<engine>/<db_name>/<db_name>_YYYYMMDD.sql.gz` (or `.archive.gz` for MongoDB).
5. **Retention Pruning:** Deletes archive files older than **7 days** (`-mtime +7`) and purges empty directories for retired databases.
6. **HTML Summary Reporting:** Parses `SUMMARY_OK:` and `SUMMARY_FAIL:` markers from script stdout and dispatches a formatted HTML status report from the Semaphore control node.