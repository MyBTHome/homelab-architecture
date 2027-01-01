# MariaDB (mariadb-host) — tuning.cnf & Buffer Pool

## Summary
Custom configuration overrides for the shared `mariadb-host` (`mariadb:10.11`) container on `docker-host` are stored in `/dir/appdata/mariadb/tuning.cnf` and mounted read-only into the container.

---

## File Locations & Mount Mapping

| Component | Path / Value | Notes |
| :--- | :--- | :--- |
| **Host VM** | `docker-host` | Accessed via **Termix** (SSH) |
| **Container Name** | `mariadb-host` | `mariadb:10.11` |
| **Arcane Compose Directory** | `/dir/appdata/arcane/compose/mariadb` | Git-synced stack (`compose.yaml`); secrets injected via **OpenBao** (`BAO_Apptainer`) |
| **Persistent Data Directory** | `/dir/appdata/mariadb/data` | Mapped to `/var/lib/mysql` (`root` / container UID restricted) |
| **Custom Config Override** | `/dir/appdata/mariadb/tuning.cnf` | Mapped read-only to `/etc/mysql/conf.d/tuning.cnf:ro` via `TUNING_CNF_PATH` |

> **Important:** Keep `tuning.cnf` outside `/dir/appdata/mariadb/data` and maintain `644` permissions (`-rw-r--r--`). MariaDB silently ignores any `.cnf` file that is world-writable (`666` or `777`), and keeping it in `/dir/appdata/mariadb/` avoids permission conflicts with the locked-down `data/` directory.
{.callout .warning}

---

## Active `tuning.cnf` Contents

```ini
[mariadb]
table_open_cache = 4000
innodb_buffer_pool_size = 2G
innodb_log_file_size = 256M
slow_query_log = ON
long_query_time = 2
```

* **`innodb_buffer_pool_size = 2G`:** Overrides MariaDB's `128M` (`0.1 GiB`) default to satisfy Nextcloud Memories requirements and improve query performance across shared databases (`nextcloud_db`, `bookstack`, etc.).

---

## Applying Changes

* **Editing `tuning.cnf` values:** Restart `mariadb-host` in **Arcane** (or run `docker restart mariadb-host` via **Termix**). MariaDB reads `/etc/mysql/conf.d/*.cnf` only at container startup.
* **Changing `TUNING_CNF_PATH` in OpenBao / Arcane:** Must **redeploy/recreate** the stack in **Arcane** so Docker updates the bind-mount source path (`docker restart` alone retains stale mount paths).

---

## Verification

### 1. GUI Verification via DbGate
1. Open [DbGate](https://<service>.example.com) and select **MariaDB** in the left **Connections** panel.
2. Right-click the target database and select **New query**.
[> *[Image placeholder: image-1798835685820.png]*](https://<service>.example.com/uploads/images/gallery/homelab-vm/image-1798835685820.png)
3. Run the verification query (`by clicking execute`):
   ```sql
   SHOW VARIABLES LIKE 'innodb_buffer_pool_size';
   ```
   *(A result of `2147483648` confirms `2.0 GiB` is active.)*
[> *[Image placeholder: image-1798835766283.png]*](https://<service>.example.com/uploads/images/gallery/homelab-vm/image-1798835766283.png)

### 2. CLI Verification on `docker-host`
SSH to `docker-host` via [Termix](https://<service>.example.com) to confirm the active bind-mount path, file permissions, and startup logs:
```bash
# Confirm active bind-mount source path
docker inspect mariadb-host --format '{{range .Mounts}}{{if eq .Destination "/etc/mysql/conf.d/tuning.cnf"}}{{.Source}}{{end}}{{end}}'

# Verify permissions (-rw-r--r--)
ls -ld /dir/appdata/mariadb/tuning.cnf

# Confirm buffer pool allocation in startup logs
docker logs mariadb-host --tail 25
```

---

## Related Documentation
* **Nextcloud Media Indexing:** [Media Indexing & Troubleshooting](/books/nextcloud/page/media-indexing-troubleshooting)