# Database Connections & Delegated Users

## Summary
Database connections in **DbGate** (`db-admin-app`) are configured directly inside the web administration GUI and persisted in `${DBGATE_DATA_DIR}` (`/home/automation/.dbgate`). Rather than connecting with local-only `root` accounts or environment-injected Compose variables, each database engine uses a dedicated **delegated remote admin user** over its internal Docker bridge network.

---

## Configured GUI Connections

| Display Name | Engine | Server (Docker Hostname) | Port | Delegated User | OpenBao Secret Path | Password Mode |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **MariaDB** | MariaDB `10.11` | `mariadb-host` | `3306` | `db-admin-user` | `<org>/<repo>/mariadb` (`DB_ADMIN_PASSWORD`) | Save and encrypt |
| **Postgres** | PostgreSQL | `postgres-host` | `5432` | `pg-admin-user` | `<org>/<repo>/postgres` (`PG_ADMIN_PASSWORD`) | Save and encrypt |
| **MongoDB** | MongoDB | `mongo-host` | `27017` | `mongo-admin-user` | `<org>/<repo>/mongo` (`MONGO_ADMIN_PASSWORD`) | Save and encrypt |

> **Docker Hostname Note:** Because `db-admin-app` runs inside Docker, `localhost` and `127.0.0.1` resolve to the `db-admin-app` container itself. Always use the target container name (`mariadb-host`, `postgres-host`, `mongo-host`) as the **Server** address.

---

## Connection Setup & Credential Management

### 1. Why Delegated Remote Users Are Used
* **Network Authentication:** Default `root@localhost` accounts only permit socket or loopback connections inside their own containers. Dedicated remote users (`db-admin-user`, `pg-admin-user`, `mongo-admin-user`) are granted full administrative privileges across internal Docker bridge subnets so `db-admin-app` can inspect schemas, manage databases, and run runtime configuration queries.
* **Zero Hardcoded Compose Secrets:** Connection profiles are not defined in `compose.yaml` or injected by Arcane—they are entered once in the DbGate UI and stored encrypted on disk.

### 2. Adding or Restoring a Connection
1. Open [DbGate](https://<service>.example.com) and click the **`+` (Add connection)** icon in the top **Connections** toolbar.
2. Retrieve `remote_user_password` (usernames are stored in the table above) from the corresponding engine path in **OpenBao** (`Homelab`).
3. Set **Connection mode** to `Host and port`, enter the container hostname and port from the table above, and set **Password mode** to `Save and encrypt`.

[> *[Image placeholder: image-1798838330305.png]*](https://<service>.example.com/uploads/images/gallery/homelab-vm/image-1798838330305.png)
[> *[Image placeholder: image-1798838385979.png]*](https://<service>.example.com/uploads/images/gallery/homelab-vm/image-1798838385979.png)
[> *[Image placeholder: image-1798838409275.png]*](https://<service>.example.com/uploads/images/gallery/homelab-vm/image-1798838409275.png)
[> *[Image placeholder: image-1798838557879.png]*](https://<service>.example.com/uploads/images/gallery/homelab-vm/image-1798838557879.png)

4. Click **Test** to verify connectivity over the internal Docker bridge network, then click **Save**.

---

## Related Documentation
* **Network & Storage Architecture:** [Architecture & Network Isolation](/books/docker/page/architecture-network-isolation)
* **SQL Query Workflows:** [Running SQL Queries & Verification Workflows](/books/docker/page/running-sql-queries-verification-workflows)
* **MariaDB Configuration Overrides:** [MariaDB (mariadb-host) — tuning.cnf & Buffer Pool](/books/docker/page/mariadb-mariadb-host-tuningcnf-buffer-pool)