# Host Persistent Storage Standard (docker-host)

All active container bind mounts and database directories on **docker-host** (`docker-host`) reside on dedicated storage under **`/dir/appdata/`** (legacy `/srv/` paths and named Docker volumes under `/var/lib/docker/volumes` have been retired) so all persistent application data is captured in unified Proxmox Backup Server (PBS) jobs.

### Directory Layout
* **Arcane Orchestration & Compose Definitions:** `/dir/appdata/arcane/compose/<stack>/`
* **Application Configs & Data:** `/dir/appdata/<service>/`
* **Shared Database Data Directories:**
  * **PostgreSQL (`postgres-host`):** `/dir/appdata/postgres/data`
  * **MariaDB (`mariadb-host`):** `/dir/appdata/mariadb/data`
  * **MongoDB (`mongo-host`):** `/dir/appdata/mongodb/data` & `/dir/appdata/mongodb/config`
  * **Prometheus (`grafana-prometheus`):** `/dir/appdata/prometheus/data`
  * **DbGate (`db-admin-app`):** `/dir/appdata/dbgate/data`

---

## Centralized Secrets & Environment Standard
* **Secrets Backend ([OpenBAO Book](https://<service>.example.com/books/openbao)):** All stack passwords, API tokens, database root credentials, and shared `GLOBAL_EMAIL_*` SMTP settings are stored in [OpenBAO Portal](`https://<service>.example.com`) under host-scoped KV v2 paths (`secret/<engine-or-scope>`, `secret/docker-host`, `secret/mail-server`, `secret/<engine-or-scope>`) and injected via **Arcane** External Secret Providers.
* **Stack `.env` Files:** Retain only non-sensitive configuration (container tags, ports, timezones, internal hostnames, and `/dir/appdata/...` bind-mount paths).
* **Retired `docker_secrets/`:** File-based `/run/secrets/*.txt` mounts have been replaced with OpenBao environment variables.
  * *Exception:* `/dir/appdata/mongodb/mongodb-keyfile` (`chmod 400`, `999:999`) remains bind-mounted on disk as required by MongoDB replica set (`rs01`) authentication.

<p class="callout info"><strong>Deployment Reminder:</strong> Whenever keys are added or rotated in OpenBAO, click <strong>Sync</strong> under <strong>Arcane -> Variables -> Secrets</strong> and use <strong>Redeploy</strong> on the project stack inside Arcane's web UI (CLI <code>docker compose up -d</code> does not inject OpenBao variables).</p>

[> *[Image placeholder: image-1798350610818.png]*](https://<service>.example.com/uploads/images/gallery/homelab-vm/image-1798350610818.png)