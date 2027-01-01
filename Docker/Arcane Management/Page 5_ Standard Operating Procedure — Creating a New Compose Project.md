# Page 5: Standard Operating Procedure — Creating a New Compose Project

## Overview
Persistent data on **docker-host** (`<service>.example.com` / `docker-host`) has been standardized onto dedicated storage under **`/dir/appdata/`** (with specialized network mounts under `/mnt/` for Nextcloud and database dumps). Legacy `/srv/` bind mounts, file-based `/srv/docker_secrets/`, and named Docker volumes under `/var/lib/docker/volumes/` have been retired. Keeping persistent application state under `/dir/appdata/<service>/` strictly separated from `/dir/appdata/arcane/compose/<stack>/` ensures Compose definitions can be recreated cleanly without risking application data.

## Storage Tier Summary

| Storage Location | Purpose | Backup Coverage |
| :--- | :--- | :--- |
| `/dir/appdata/arcane/compose/<stack>/` | Active `compose.yaml` and non-sensitive `.env` files managed by Arcane | Arcane Git Sync (`Push` to GitHub) + Nightly PBS VM Backup |
| `/dir/appdata/<service>/` | Active host bind-mounted application configs, assets, and persistent files | Nightly PBS VM Backup |
| `/dir/appdata/<db_engine>/data` | Shared database data directories (`postgres`, `mariadb`, `mongodb`, `prometheus`, `dbgate`) | Logical DB dumps (`10:30 PM`) + Nightly PBS VM Backup |
| `/dir/storage-mount` | Mounted backup target for daily compressed database dumps | Pruned on a 7-day rolling retention (`10:30 PM` job) |
| `/dir/cloud-storage/` | Nextcloud user data directory and `nextcloud_db` staging dumps | Incremental PBS `cloud_data.pxar` backup (`2:00 AM` job) |
| `/srv/` *(Retired / Legacy)* | Historical host bind mounts and `docker_secrets/` (migrated to `/dir/appdata/` & OpenBAO) | Retained temporarily pending final cleanup |
| `/var/lib/docker/volumes/` *(Retired)* | Legacy named Docker volumes (migrated to `/dir/appdata/` bind mounts) | Candidate for `docker volume prune` once verified unused |

---

## Active Host Bind-Mount Directories (`/dir/appdata/`)
* **Orchestration & Shared Databases:** `arcane` (`/dir/appdata/arcane/compose/<stack>/`), `dbgate`, `mariadb`, `mongodb` *(includes `mongodb-keyfile`)*, `postgres`, `prometheus`
* **Core Infrastructure & Proxy:** `pihole`, `proxy` *(Nginx Proxy Manager)*, `unifi`, `vaultwarden`
* **Identity & Collaboration:** `authentik`, `bookstack`, `collabora`, `jitsi-meet`, `matrix`, `onlyoffice`, `rocket`
* **Productivity & Media:** `actual`, `ezbookkeeping`, `firefly`, `freeradius`, `guacamole-docker-compose`, `immich`, `libre`, `mealie`, `mealie2`, `nextcloud`, `ollama-docker`, `openproject`, `tabby-web`, `termix`, `trilium`, `yaffa`
* **Monitoring:** `grafana` *(paired with `/dir/appdata/prometheus/data`)*

---

## Retired Legacy Storage (`/srv/` & Named Volumes)

### Legacy `/srv/` Directories *(Candidates for Cleanup)*
All active services above have been migrated to `/dir/appdata/<service>/`. Remaining folders under `/srv/`—including `docker_secrets` *(replaced by OpenBAO)*, `dockhand`, `gaucamole-docker-compose`, `infisical`, `komodo`, `portainer`, and `docs-install.sh`—are inactive legacy artifacts awaiting removal.

### Retired Named Docker Volumes (`/var/lib/docker/volumes/`)
The following named volumes have been superseded by bind mounts under `/dir/appdata/` and can be removed once verified unreferenced by any active container:

| Legacy Volume Name | Migrated Target Path | Associated Service |
| :--- | :--- | :--- |
| `mariadb` | `/dir/appdata/mariadb/data` | `mariadb-host` |
| `postgres` | `/dir/appdata/postgres/data` | `postgres-host` |
| `mongo_data` / `mongo_config` | `/dir/appdata/mongodb/data` & `/dir/appdata/mongodb/config` | `mongo-host` |
| `dbgate` | `/dir/appdata/dbgate/data` | `dbgate` |
| `arcane` / `arcane-backups` / caches | `/dir/appdata/arcane/...` | `arcane` |
| `devo` / `Nutweb` | `/dir/appdata/<service>/` | `devo`, `nutweb` |
| `portainer_data` | *Retired* | Legacy `portainer` (pre-Arcane) |

---

## Docker Network Architecture (`docker-host`)
Rather than placing all services on a single flat bridge network, `docker-host` isolates traffic across dedicated external Docker networks. Every newly deployed web application must attach to **`proxy`** (for Nginx Proxy Manager / Cloudflare Tunnel routing) plus **only** the specific database network it requires:

| External Network Name | Purpose & Attached Services |
| :--- | :--- |
| `proxy` | Shared reverse-proxy-net network connecting web-facing containers to **Nginx Proxy Manager** and **Cloudflare Tunnel** |
| `mariadb` | Isolated database network for services connecting to **`mariadb-host`** |
| `postgres` | Isolated database network for services connecting to **`postgres-host`** |
| `mongo` | Isolated database network for services connecting to **`mongo-host`** |
| `authentik` | Dedicated internal network for Authentik (`auth_server`, `auth_worker`, `auth_ldap`, `auth_rac`) |
| `cloud` | Dedicated internal network for Nextcloud (`cloud`) and Collabora/Talk services |
| `guac` | Dedicated internal network for Apache Guacamole stack |
| `ollama` | Dedicated internal network for local LLM / Ollama services |

## Standard New Project Compose Boilerplate
When creating a new Compose stack in `/dir/appdata/arcane/compose/<project>/`, bind-mount persistent data under `/dir/appdata/<project>/`, inject sensitive secrets from **OpenBAO** via Arcane, and declare `proxy` plus the required database network (`mariadb`, `postgres`, or `mongo`) as **`external: true`**:

```yaml
services:
  <app_name>:
    image: <image>:<tag>
    container_name: <app_name>
    restart: unless-stopped
    volumes:
      - /dir/appdata/<project>/data:/data
    environment:
      TZ: America/Chicago
      DB_HOST: postgres-host        # Use mariadb-host, postgres-host, or mongo-host
      DB_PASSWORD: <REDACTED>} # Injected via Arcane OpenBAO Secret Provider
    networks:
      - proxy-net
      - postgres                  # Include only the required DB network (mariadb, postgres, or mongo)

networks:
  proxy-net:
    external: true
  postgres-net:
    external: true
```