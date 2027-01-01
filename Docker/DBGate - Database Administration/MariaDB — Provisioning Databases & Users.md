# MariaDB — Provisioning Databases & Users

## Summary
Standard runbook for provisioning a new application database and dedicated service account on **MariaDB (`mariadb-host`)** using [DbGate](https://<service>.example.com), with credentials stored in **OpenBao**.

---

## Step 1: Generate & Store Password in OpenBao
Before running the SQL commands, generate a strong password in Vault Generator and then store it in [OpenBao](https://<service>.example.com) under `secret/docker-host` (**generally** stored under `docker-host` when building Docker Compose connections with secrets - use your needed path!) so it is saved for reference and container environment injection (see [Variables & Secrets Providers](/books/docker/page/page-8-variables-secrets-providers) and [Arcane & App Secret Integration](/books/openbao/page/arcane-app-secret-integration)).

[> *[Image placeholder: image-1798840884777.png]*](https://<service>.example.com/uploads/images/gallery/homelab-vm/image-1798840884777.png)
---

## Step 2: Provision Database & User in DbGate

1. Open [DbGate](https://<service>.example.com), expand **MariaDB**, right-click the wanted database engine, and select **New Query (server)**.
[> *[Image placeholder: image-1798840420863.png]*](https://<service>.example.com/uploads/images/gallery/homelab-vm/image-1798840420863.png)
2. Paste the 4-statement provisioning template below into the query editor and fill in your `<app_db>`, `<app_user>`, and the generated password (generate password in Vault Generator and stored in OpenBao):

```sql
-- 1. Create the application database (utf8mb4 recommended for modern web apps)
CREATE DATABASE `<app_db>` CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

-- 2. Create the dedicated application user (scoped to Docker bridge networks)
CREATE USER '<app_user>'@'%' IDENTIFIED BY '<generated-password>';

-- 3. Grant full privileges strictly to the new database
GRANT ALL PRIVILEGES ON `<app_db>`.* TO '<app_user>'@'%';

-- 4. Reload privilege tables
FLUSH PRIVILEGES;
```

3. **Execute step-by-step (Recommended):** Highlight one statement at a time and press **`Ctrl+Enter`** (or right-click → **Execute current**), confirming each statement succeeds before running the next.
[> *[Image placeholder: image-1798840549456.png]*](https://<service>.example.com/uploads/images/gallery/homelab-vm/image-1798840549456.png)

---

## Step 3: Verify Permissions & Database Creation

1. Right-click **MariaDB** in the left **Connections** panel and select **Refresh** to confirm `<app_db>` appears in the database list.
2. Highlight and run the grant check to confirm `<app_user>` only has access to `<app_db>`:
   ```sql
   SHOW GRANTS FOR '<app_user>'@'%';
   ```

---

## Related Documentation
* **Database Connections & Users:** [Database Connections & Delegated Users](/books/docker/page/database-connections-delegated-users)
* **Running SQL Queries:** [Running SQL Queries & Verification Workflows](/books/docker/page/running-sql-queries-verification-workflows)