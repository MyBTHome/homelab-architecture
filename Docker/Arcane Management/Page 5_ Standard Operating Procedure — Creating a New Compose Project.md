# Page 5: Standard Operating Procedure — Creating a New Compose Project

## Overview
Persistent data on `apptainer.example.com` is split across **host bind mounts** (`/srv/<project>`), **dedicated network/storage mounts** (`/mnt/...`), and **named Docker volumes** (`/var/lib/docker/volumes/`). Keeping persistent data strictly separated from `/srv/arcane/compose/` ensures Compose definitions can be recreated cleanly without risking application state.

## Storage Tier Summary

| Storage Location | Purpose | Backup Coverage |
| :--- | :--- | :--- |
| `/srv/arcane/compose/<project>/` | Active `docker-compose.yml` and `.env` files managed by Arcane | Arcane Git Sync (`Push` to GitHub) + Nightly PBS VM Backup |
| `/srv/<project>/` | Host bind-mounted application configs, assets, and persistent files | Nightly PBS VM Backup |
| `/srv/docker_secrets/` | Root credentials for `db-maria`, `db-postgres`, and `db-mongo` | Nightly PBS VM Backup |
| `/mnt/db/` | Mounted backup target for daily compressed database dumps | Pruned on a 7-day rolling retention (`10:30 PM` job) |
| `/mnt/nxtcld/` | Nextcloud user data directory and `clouddb` staging dumps | Incremental PBS `cloud_data.pxar` backup (`2:00 AM` job) |
| `/var/lib/docker/volumes/` | Named Docker volumes for database engines and internal app state | Logical DB dumps (`10:30 PM`) + Nightly PBS VM Backup |

---

## Host Bind-Mount Directories (`/srv/`)
* **Core Infrastructure & Proxy:** `arcane`, `docker_secrets`, `pihole`, `proxy` *(Nginx Proxy Manager)*, `unifi`, `vaultwarden`
* **Identity & Collaboration:** `authentik`, `bookstack`, `collabora`, `jitsi-meet`, `matrix`, `onlyoffice`, `rocket`
* **Productivity & Media:** `actual`, `ezbookkeeping`, `firefly`, `freeradius`, `guacamole-docker-compose`, `immich`, `libre`, `mealie`, `mealie2`, `nxtcld`, `ollama-docker`, `openproject`, `tabby-web`, `termix`, `trilium`, `yaffa`
* **Monitoring:** `grafana`, `prometheus`
* **Legacy / Inactive Directories *(Review for Cleanup)*:** `dockhand`, `gaucamole-docker-compose` *(duplicate typo)*, `infisical`, `komodo`, `portainer`, `docs-install.sh`

---

## Named Docker Volumes (`/var/lib/docker/volumes/`)

| Volume Name | Associated Service | Notes |
| :--- | :--- | :--- |
| `mariadb` | `db-maria` | Core MariaDB data directory (backed up logically via `10:30 PM` dump) |
| `postgres` | `db-postgres` | Core PostgreSQL data directory (backed up logically via `10:30 PM` dump) |
| `mongo_data` / `mongo_config` | `db-mongo` | Core MongoDB data and config directories (backed up logically via `10:30 PM` dump) |
| `arcane` | `arcane` | Arcane controller internal app data (`/app/data`) |
| `arcane-backups` | `arcane` | Arcane internal backup storage |
| `arcane-rustic-cache` / `arcane-trivy-cache` | `arcane` | Internal cache volumes for Rustic and Trivy |
| `dbgate` | `dbgate` | Database web UI settings and saved connections |
| `devo` | `devo` | Application state volume |
| `Nutweb` | `nutweb` | UPS monitoring web UI state |
| `portainer_data` | *Legacy (`portainer`)* | Retained from pre-Arcane Portainer setup (candidate for removal if unused) |

## Docker Network Architecture (`Apptainer`)
Rather than placing all services on a single flat bridge network, `Apptainer` isolates traffic across dedicated external Docker networks. Every newly deployed web application must attach to **`proxy`** (for Nginx Proxy Manager / Cloudflare Tunnel routing) plus **only** the specific database network it requires:

| External Network Name | Purpose & Attached Services |
| :--- | :--- |
| `proxy` | Shared reverse-proxy network connecting web-facing containers to **Nginx Proxy Manager** and **Cloudflare Tunnel** |
| `mariadb` | Isolated database network for services connecting to **`db-maria`** |
| `postgres` | Isolated database network for services connecting to **`db-postgres`** |
| `mongo` | Isolated database network for services connecting to **`db-mongo`** |
| `authentik` | Dedicated internal network for Authentik (`auth_server`, `auth_worker`, `auth_ldap`, `auth_rac`) |
| `cloud` | Dedicated internal network for Nextcloud (`cloud`) and Collabora/Talk services |
| `guac` | Dedicated internal network for Apache Guacamole stack |
| `ollama` | Dedicated internal network for local LLM / Ollama services |

## Standard New Project Compose Boilerplate
When creating a new Compose stack in `/srv/arcane/compose/<project>/`, declare `proxy` and the required database network (`mariadb`, `postgres`, or `mongo`) as **`external: true`** so Docker attaches the container to the existing shared networks rather than creating isolated project-scoped duplicates:

```yaml
services:
  <app_name>:
    image: <image>:<tag>
    container_name: <app_name>
    restart: unless-stopped
    volumes:
      - /srv/<project>/data:/data
    environment:
      - TZ=America/Chicago
      - DB_HOST=db-postgres   # Use db-maria, db-postgres, or db-mongo
    networks:
      - proxy
      - postgres              # Include only the required DB network (mariadb, postgres, or mongo)

networks:
  proxy:
    external: true
  postgres:
    external: true
```