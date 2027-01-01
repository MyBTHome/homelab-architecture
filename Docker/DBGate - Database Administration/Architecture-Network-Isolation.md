# Architecture-Network-Isolation

## Summary
**DbGate** (`db-admin-app`) serves as a centralized, local-only web administration interface on `docker-host` for managing shared homelab database engines (**MariaDB**, **PostgreSQL**, and **MongoDB**). Rather than exposing database ports to the host or external networks, `db-admin-app` attaches directly to each engine's dedicated Docker bridge network.

---

## Network Architecture & Isolation

| Network Name | Role | Access Scope |
| :--- | :--- | :--- |
| **`proxy-net`** | Reverse proxy routing (`https://example.com`) via docker-host proxy | **Local-only** (no external/WAN exposure) |
| **`mariadb-net`** | Direct internal communication with `mariadb-host` (`mariadb:10.11`) | Internal Docker bridge (`port 3306`) |
| **`postgres-net`** | Direct internal communication with `postgres-host` | Internal Docker bridge (`port 5432`) |
| **`mongo-net`** | Direct internal communication with `mongo-host` | Internal Docker bridge (`port 27017`) |

> **Security Note:** No host ports (`8091:3000`) are published on `docker-host`. All web traffic routes exclusively through the local-only `proxy-net` network, and all database traffic stays isolated on dedicated internal Docker networks.
{.callout .info}

---

## Persistent Storage

| Host Variable | Container Path | Mode | Status / Purpose |
| :--- | :--- | :--- | :--- |
| `${DBGATE_DATA_DIR}` | `/home/automation/.dbgate` | Read/Write | **Active:** Saved GUI connections, query history, and encrypted credentials |
| `${NXTCLD_DB_BAK_DIR}` | `/home/automation/.dbgate/files/nextcloud` | Read-Only (`:ro`) | **Commented Out:** Nextcloud DB dump directory (requires Premium license) |
| `${GENERAL_DB_BAK_DIR}` | `/home/automation/.dbgate/files/general` | Read-Only (`:ro`) | **Commented Out:** General DB backup directory (requires Premium license) |

> **Backup & File Browser Note:** The read-only backup volume mounts (`${NXTCLD_DB_BAK_DIR}`, `${GENERAL_DB_BAK_DIR}`) and `FILE_BROWSER_ROOT: /backups` are commented out in `compose.yaml` because DbGate's file browser and backup/restore features require a paid Premium license (`API error:DBGM-00000 Route has no access policy` in Community Edition). If a Premium license is ever obtained, uncomment those lines and redeploy the stack to enable GUI backup creation and restoration.
> 
[> *[Image placeholder: image-1798837436224.png]*](https://<service>.example.com/uploads/images/gallery/homelab-vm/image-1798837436224.png)

---

## Related Documentation
* **Auto-Synced Stack Definition:** [dbgate Stack](/books/docker/page/dbgate)
* **Database Connections & Users:** [Database Connections & Delegated Users](/books/docker/page/database-connections-delegated-users)
* **SQL Query Workflows:** [Running SQL Queries & Verification Workflows](/books/docker/page/running-sql-queries-verification-workflows)