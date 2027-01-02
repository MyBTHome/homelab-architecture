# Docker Compose & Arcane Stack Sync

🤖 **Automation Type:** Self-Updating Infrastructure Documentation  
**Orchestrator:** <a href="https://<service>.example.com/project/1/views/1/templates/20/tasks" target="_blank" rel="noopener noreferrer">Ansible Semaphore</a> (`Sync Docs - Compose Stacks`)  
**Target Destination:** [Docker](https://<service>.example.com/books/docker) Book → **docker-host Stacks / TrueNAS Stacks / BT-Mail Stacks** → **Per-Stack Pages (`<stack_name>`)**

---

## 📋 Overview

Queries the **Arcane REST API** across all managed Docker environments (`docker-host`, `truenas-vm`, and `homelab-vm`) to retrieve live project statuses (`Running`, `Stopped`, `Archived`), combines them with sanitized `compose.yaml` definitions cloned once from the consolidated **`<org>/<repo>`** GitHub monorepo, parses service metadata via Jinja2, automatically creates or updates individual stack documentation pages inside the **Docker** book, and prunes orphaned pages when stacks are removed.

---

## 📑 Synced Chapters & Pages

| 📚 Chapter & Target Page | 📄 Template (`templates/`) | 📝 Contents |
| :--- | :--- | :--- |
| **[docker-host Stacks](/books/docker/chapter/docker-host-stacks)**<br>↳ 📄 `<stack_name>` *(1 page per project)* | `compose_stack.md.j2` | Live Arcane status badge, host node (`docker-host`), Arcane/GitHub links, auto-parsed service/container/image/network/volume table, and full `compose.yaml` definition from `docker-host/`. |
| **[TrueNAS Stacks](/books/docker/chapter/truenas-stacks)**<br>↳ 📄 `<stack_name>` *(1 page per project)* | `compose_stack.md.j2` | Live Arcane status badge, host node (`truenas-vm`), Arcane/GitHub links, auto-parsed service/container/image/network/volume table, and full `compose.yaml` definition from `TrueNAS/`. |
| **[BT-Mail Stacks](/books/docker/chapter/bt-mail-stacks)**<br>↳ 📄 `<stack_name>` *(1 page per project)* | `compose_stack.md.j2` | Live Arcane status badge, host node (`homelab-vm`), Arcane/GitHub links, auto-parsed service/container/image/network/volume table, and full `compose.yaml` definition from `BT-Mail/`. |

---

## 📂 Repository Files (GitHub - <a href="https://github.com" target="_blank" rel="noopener noreferrer"><ansible-repo></a> private repository)

| 📁 File Path | ⚙️ Role |
| :--- | :--- |
| `playbooks/sync_compose_docs.yml` | Main playbook loading secrets from OpenBao, locating the **Docker** book ID, cloning `homelab-stacks` once into `/tmp/compose_sync/homelab-stacks`, iterating over the three host directories/environments, and cleaning up `/tmp/compose_sync`. |
| `tasks/load_openbao_secrets.yml` | Dynamically retrieves BookStack and Arcane API tokens/environment IDs from **OpenBao** at runtime. |
| `tasks/sync_single_compose_repo.yml` | Resolves the target chapter ID, queries Arcane's active and archived project lists to build a status lookup map, processes stack folders under `<HostFolder>/`, and prunes orphaned BookStack pages. |
| `tasks/sync_single_compose_page.yml` | Reads each `compose.yaml`, formats the live status badge (`🟢 Running`, `🟡 Partially Running`, `🔴 Stopped`, `📦 Archived`), renders the template, and upserts the BookStack page via API. |
| `templates/compose_stack.md.j2` | Jinja2 template parsing `compose.yaml` via `from_yaml` into an overview summary, service breakdown table, and formatted YAML code block. |
| `playbooks/sync_all_docs.yml` | Master documentation playbook importing `sync_compose_docs.yml` for automated daily runs. |

---

## 🔌 Data Sources & Authentication

* **Authentication:**
  * **Secrets Provider:** Dynamically fetched at runtime via `tasks/load_openbao_secrets.yml` (**OpenBao**)
  * **Arcane API:** Read-only API key passed via `X-Api-Key` header
  * **GitHub Repository:** Private GitOps Compose monorepo (`<org>/<repo>`) cloned via SSH deploy key
* **Endpoints / Sources Queried:**
  * `GET /api/agents/{env_id}/projects?limit=200` — Retrieves active Compose projects and container states (`running`, `stopped`) per host
  * `GET /api/agents/{env_id}/projects?limit=200&archived=true` — Retrieves archived Compose projects (`isArchived: true`) per host
  * `user@example.com:<org>/<repo>` — Single clone containing host directories (`docker-host/`, `TrueNAS/`, `BT-Mail/`) with sanitized `compose.yaml` project files (excluding `.env` secrets, which remain strictly inside Arcane and nightly PBS backups)
  * `GET /api/books`, `GET /api/chapters`, `GET|POST|PUT|DELETE /api/pages` — Upserts individual stack pages and deletes orphaned pages in BookStack

---

## ⚙️ Semaphore Configuration

* **Task Templates:** `Sync Docs - Compose Stacks` *(standalone)* & `Sync Docs - All Services` *(master)*
* **Runtime Secrets (`OpenBao`):** `bookstack_url`, `bookstack_token_id`, `bookstack_token_secret`, `arcane_url`, `arcane_api_key`, `arcane_env_apptainer`, `arcane_env_truenas`, `arcane_env_btmail`
* **Schedule:** Runs sequentially via `Sync Docs - All Services` (`15 3 * * *` — Daily at 3:15 AM CST)