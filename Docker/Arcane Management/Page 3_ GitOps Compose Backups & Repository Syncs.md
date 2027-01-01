# Page 3: GitOps Compose Backups & Repository Syncs

## Overview
All 39 Docker Compose project definitions across `docker-host`, `BT-Mail`, and `TrueNAS` are backed up to GitHub (`main` branch) via **Arcane Git Sync** in **`Push`** mode. Whenever a Compose stack is edited in Arcane, the updated configuration is pushed to version control for disaster recovery and change tracking.

<p class="callout info"><strong>Sync Mode & Auto-Sync Policy:</strong> All stacks operate in <strong>Push</strong> direction on branch <code>main</code> with automatic background sync set to <code>Disabled</code> (manual push on configuration change) to prevent unintended overwrites.</p>

## Managed Compose Stacks by Agent

### 1. docker-host (`30 Stacks`)

| Git Sync Job | Project / Stack Name | Direction | Branch |
| :--- | :--- | :--- | :--- |
| `actual_server backup` | `actual_server` | Push | `main` |
| `authentik backup` | `authentik` | Push | `main` |
| `collabora backup` | `collabora` | Push | `main` |
| `dbgate backup` | `dbgate` | Push | `main` |
| `duplicati backup` | `duplicati` | Push | `main` |
| `ezbookkeeping backup` | `ezbookkeeping` | Push | `main` |
| `glances backup` | `glances` | Push | `main` |
| `grafana backup` | `grafana` | Push | `main` |
| `libreoffice backup` | `libreoffice` | Push | `main` |
| `mariadb backup` | `mariadb` | Push | `main` |
| `mealie backup` | `mealie` | Push | `main` |
| `mongodb backup` | `mongodb` | Push | `main` |
| `nebula-sync backup` | `nebula-sync` | Push | `main` |
| `nextcloud backup` | `nextcloud` | Push | `main` |
| `nutweb backup` | `nutweb` | Push | `main` |
| `ollama backup` | `ollama` | Push | `main` |
| `orbital-sync backup` | `orbital-sync` | Push | `main` |
| `pairdrop backup` | `pairdrop` | Push | `main` |
| `pihole backup` | `pihole` | Push | `main` |
| `pihole2 backup` | `pihole2` | Push | `main` |
| `postgres backup` | `postgres` | Push | `main` |
| `proxy_managers backup` | `proxy_managers` | Push | `main` |
| `rocketchat backup` | `rocketchat` | Push | `main` |
| `synapse backup` | `synapse` | Push | `main` |
| `synapse-admin backup` | `synapse-admin` | Push | `main` |
| `syncthing backup` | `syncthing` | Push | `main` |
| `tabby-web backup` | `tabby-web` | Push | `main` |
| `tugtainer backup` | `tugtainer` | Push | `main` |
| `unifi backup` | `unifi` | Push | `main` |
| `vaultwarden backup` | `vaultwarden` | Push | `main` |

---

### 2. BT-Mail (`1 Stack`)

| Git Sync Job | Project / Stack Name | Direction | Branch |
| :--- | :--- | :--- | :--- |
| `mail_npm backup` | `mail_npm` | Push | `main` |

---

### 3. TrueNAS (`8 Stacks`)

| Git Sync Job | Project / Stack Name | Direction | Branch |
| :--- | :--- | :--- | :--- |
| `books backup` | `books` | Push | `main` |
| `npm_truenas backup` | `npm_truenas` | Push | `main` |
| `pia-wireguard backup` | `pia-wireguard` | Push | `main` |
| `plex_brainz backup` | `plex_brainz` | Push | `main` |
| `plex_downloaders backup` | `plex_downloaders` | Push | `main` |
| `plex_metadata backup` | `plex_metadata` | Push | `main` |
| `plex_user_portals backup` | `plex_user_portals` | Push | `main` |
| `tugtainer_agent backup` | `tugtainer_agent` | Push | `main` |

## Operational Notes & Recovery
* **Push vs. Pull Workflow:** Because these entries are configured in **Push** mode, Arcane acts as the source of truth for stack edits and pushes YAML changes to GitHub. When modifying any Compose file in Arcane, check the status badge to ensure `Pending changes` transitions back to `Backed up`.
* **Disaster Recovery:** In the event of host loss, any Compose stack can be recreated on a fresh agent by importing the corresponding directory from the GitHub backup repository and populating host-specific `.env` secrets from Vaultwarden.