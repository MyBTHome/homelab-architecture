# Docker Compose & Arcane Stack Sync

🤖 **Automation Type:** Self-Updating Infrastructure Documentation  
**Orchestrator:** <a href="https://ansible.example.com" target="_blank" rel="noopener noreferrer">Ansible Semaphore</a> (`Sync Docs - Compose Stacks`)  
**Target Destination:** **Docker** Book → **Apptainer Stacks / TrueNAS Stacks / BT-Mail Stacks** → **Per-Stack Pages (`<stack_name>`)**

---

## 📋 Overview

Queries the **Arcane REST API** across all managed Docker environments (`117-apptainer`, `119-truenas`, and `108-mail-server`) to retrieve live project statuses (`Running`, `Stopped`, `Archived`), combines them with sanitized `compose.yaml` definitions cloned from private **GitHub** GitOps repositories (`Apptainer-Main-Apps`, `TrueNAS-Media`, `BT-Mail`), parses service metadata via Jinja2, and automatically creates or updates individual stack documentation pages inside the **Docker** book.

---

## 📑 Synced Chapters & Pages

| 📚 Chapter & Target Page | 📄 Template (`templates/`) | 📝 Contents |
| :--- | :--- | :--- |
| **[Apptainer Stacks](https://bookstack.example.com/books/docker/chapter/apptainer-stacks)**<br>↳ 📄 `<stack_name>` *(1 page per project)* | `compose_stack.md.j2` | Live Arcane status badge, host node, Arcane/GitHub links, auto-parsed service/container/image/network/volume table, and full `compose.yaml` definition for `117-apptainer`. |
| **[TrueNAS Stacks](https://bookstack.example.com/books/docker/chapter/truenas-stacks)**<br>↳ 📄 `<stack_name>` *(1 page per project)* | `compose_stack.md.j2` | Live Arcane status badge, host node, Arcane/GitHub links, auto-parsed service/container/image/network/volume table, and full `compose.yaml` definition for `119-truenas`. |
| **[BT-Mail Stacks](https://bookstack.example.com/books/docker/chapter/bt-mail-stacks)**<br>↳ 📄 `<stack_name>` *(1 page per project)* | `compose_stack.md.j2` | Live Arcane status badge, host node, Arcane/GitHub links, auto-parsed service/container/image/network/volume table, and full `compose.yaml` definition for `108-mail-server`. |

---

## 📂 Repository Files (GitHub - <a href="https://github.com/Homelab/homelab-ansible" target="_blank" rel="noopener noreferrer">homelab-ansible</a> private repository)

| 📁 File Path | ⚙️ Role |
| :--- | :--- |
| `playbooks/sync_compose_docs.yml` | Main playbook locating the **Docker** book ID, iterating over the three host repositories/environments, and cleaning up `/tmp/compose_sync`. |
| `tasks/sync_single_compose_repo.yml` | Resolves the target chapter ID, queries Arcane's active and archived project lists to build a status lookup map, and clones the corresponding GitHub Compose repository. |
| `tasks/sync_single_compose_page.yml` | Reads each `compose.yaml`, formats the live status badge (`🟢 Running`, `🟡 Partially Running`, `🔴 Stopped`, `📦 Archived`), renders the template, and upserts the BookStack page via API. |
| `templates/compose_stack.md.j2` | Jinja2 template parsing `compose.yaml` via `from_yaml` into an overview summary, service breakdown table, and formatted YAML code block. |
| `playbooks/sync_all_docs.yml` | Master documentation playbook importing `sync_compose_docs.yml` for automated daily runs. |

---

## 🔌 Data Sources & Authentication

* **Authentication:**
  * **Arcane API:** Read-only API key passed via `X-Api-Key` header from Semaphore Variable Group `Arcane API`
  * **GitHub Repositories:** Private GitOps Compose repositories (`Homelab/Apptainer-Main-Apps`, `Homelab/TrueNAS-Media`, `Homelab/BT-Mail`) cloned via SSH deploy key
* **Endpoints / Sources Queried:**
  * `GET /api/agents/{env_id}/projects?limit=200` — Retrieves active Compose projects and container states (`running`, `stopped`) per host
  * `GET /api/agents/{env_id}/projects?limit=200&archived=true` — Retrieves archived Compose projects (`isArchived: true`) per host
  * `user@example.com:Homelab/{repo}.git` — Clones sanitized `compose.yaml` project files (excluding `.env` secrets, which remain strictly inside Arcane and nightly PBS backups)
  * `GET /api/books`, `GET /api/chapters`, `GET|POST|PUT /api/pages` — Upserts individual stack pages in BookStack

---

## ⚙️ Semaphore Configuration

* **Task Templates:** `Sync Docs - Compose Stacks` *(standalone)* & `Sync Docs - All Services` *(master)*
* **Variable Groups Attached:**
  * `BookStack API` (`bookstack_url`, `bookstack_token_id`, `bookstack_token_secret`, `semaphore_public_url`)
  * `Arcane API` (`arcane_url`, `arcane_api_key`, `arcane_env_apptainer`, `arcane_env_truenas`, `arcane_env_btmail`, `github_org_url`)
* Schedule: Runs sequentially via Sync Docs - All Services (15 3 * * * — Daily at 3:15 AM CST)