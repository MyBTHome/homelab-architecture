# Running SQL Queries & Verification Workflows

## Summary
[DbGate](https://<service>.example.com) provides a centralized web GUI for inspecting schemas, browsing tables, and running ad-hoc queries against shared homelab database containers (`mariadb-host`, `postgres-host`, and `mongo-host`) without needing terminal `docker exec` password flags.

---

## Running Ad-Hoc SQL Queries

1. Open [DbGate](https://<service>.example.com) and expand the target database engine (e.g., **MariaDB**) in the left **Connections** panel.
2. Right-click the target database and select **New query**.
[> *[Image placeholder: image-1798839108318.png]*](https://<service>.example.com/uploads/images/gallery/homelab-vm/image-1798839108318.png)

3. Write your SQL statement in the query editor tab and click **Execute** (or press `F5`).
[> *[Image placeholder: image-1798839179902.png]*](https://<service>.example.com/uploads/images/gallery/homelab-vm/image-1798839179902.png)

---

## Common Verification Queries

### MariaDB (`mariadb-host`)

* **Verify Active InnoDB Buffer Pool Size** (confirms `tuning.cnf` overrides took effect; `2147483648` = `2.0 GiB`):
  ```sql
  SHOW VARIABLES LIKE 'innodb_buffer_pool_size';
  ```

* **Check Active Database Connections & Running Queries:**
  ```sql
  SHOW PROCESSLIST;
  ```

* **Inspect Database Sizes (in MB):**
  ```sql
  SELECT table_schema AS "Database",
         ROUND(SUM(data_length + index_length) / 1024 / 1024, 2) AS "Size (MB)"
  FROM information_schema.tables
  GROUP BY table_schema
  ORDER BY 2 DESC;
  ```

---

## Related Documentation
* **Network & Storage Architecture:** [Architecture & Network Isolation](/books/docker/page/architecture-network-isolation)
* **Database Connections & Users:** [Database Connections & Delegated Users](/books/docker/page/database-connections-delegated-users)
* **MariaDB Configuration Overrides:** [MariaDB (mariadb-host) — tuning.cnf & Buffer Pool](/books/docker/page/mariadb-mariadb-host-tuningcnf-buffer-pool)