# Authentik Identity, Outposts & RAC Sync

🤖 **Automation Type:** Self-Updating Infrastructure Documentation  
**Orchestrator:** <a href="{{ semaphore_public_url }}" target="_blank" rel="noopener noreferrer">Ansible Semaphore</a> (`Sync Docs - Authentik`)  
**Target Destination:** **[Authentik](https://<service>.example.com/books/docker/page/authentik)** Book → **Core Deployment & Outposts**, **Providers & Application Integrations**, **Flows, Stages & MFA Policies**, **Users, Groups & Onboarding**, & **Remote Access Control (RAC)**

---

## 📋 Overview

This playbook queries the **Authentik REST API v3** directly from Semaphore (`localhost`) without requiring SSH access. Using a non-admin `ansible-sync` service account assigned to the `authentik Read-only` role (with global `Can view Provider`, `Can view Application`, `Can view Device`, `Can view Flow`, `Can view Flow stage binding`, and `Can view Brand` permissions), it compiles deployed outposts, SSO-protected applications and providers, custom authentication/enrollment flows and stages, directory groups and user/service accounts, and Remote Access Control (RAC) endpoints into six separate reference pages across your existing `Authentik` chapters.

---

## 📑 Synced Chapters & Pages

| 📚 Chapter & Target Page | 📄 Template (`templates/`) | 📝 Contents |
| :--- | :--- | :--- |
| **Core Deployment & Outposts**<br>↳ 📄 <a href="/books/authentik/page/outposts-inventory" target="_blank" rel="noopener noreferrer"><strong>Outposts Inventory</strong></a> | `authentik_outposts.md.j2` | Deployed outposts, types (`PROXY`, `LDAP`, `RAC`), managed providers, and embedded vs. external deployment modes. |
| **Providers & Application Integrations**<br>↳ 📄 <a href="/books/authentik/page/applications-providers-inventory" target="_blank" rel="noopener noreferrer"><strong>Applications & Providers Inventory</strong></a> | `authentik_apps.md.j2` | SSO applications, slugs, launch URLs, bound providers (`OAUTH2`, `PROXY`, `LDAP`, `RAC`), and categories. |
| **Flows, Stages & MFA Policies**<br>↳ 📄 <a href="/books/authentik/page/authentication-enrollment-flows" target="_blank" rel="noopener noreferrer"><strong>Authentication & Enrollment Flows</strong></a> | `authentik_flows.md.j2` | Curated custom flows (`main-authentication-flow`, `ldap-authentication-flow`, `enrollment`), brand/provider assignments, and ordered stage pipelines. |
| **Flows, Stages & MFA Policies**<br>↳ 📄 <a href="/books/authentik/page/configured-stages" target="_blank" rel="noopener noreferrer"><strong>Configured Stages</strong></a> | `authentik_stages.md.j2` | Custom non-default stages extracted from active flow bindings, stage types, and bound flow step order. |
| **Users, Groups & Onboarding**<br>↳ 📄 <a href="/books/authentik/page/users-groups-directory" target="_blank" rel="noopener noreferrer"><strong>Users & Groups Directory</strong></a> | `authentik_users_groups.md.j2` | Directory groups with member lists, human user accounts with group memberships, and service accounts with assigned RBAC roles. |
| **Remote Access Control (RAC)**<br>↳ 📄 <a href="/books/authentik/page/rac-endpoints-inventory" target="_blank" rel="noopener noreferrer"><strong>RAC Endpoints Inventory</strong></a> | `authentik_rac.md.j2` | Identity-bound RDP, SSH, and VNC endpoints, target host addresses/ports, and bound providers. |

---

## 📂 Repository Files (GitHub - <a href="{{ github_repo_url }}" target="_blank" rel="noopener noreferrer"><ansible-repo></a> private repository)

| 📁 File Path | ⚙️ Role |
| :--- | :--- |
| `playbooks/sync_authentik_docs.yml` | Main playbook querying Authentik v3 API endpoints and publishing all 6 pages across existing chapters. |
| `templates/authentik_outposts.md.j2` | Jinja2 template formatting deployed outposts and managed provider lists. |
| `templates/authentik_apps.md.j2` | Jinja2 template formatting SSO applications, clickable launch URLs, and bound providers. |
| `templates/authentik_flows.md.j2` | Jinja2 template formatting custom flows, brand/provider bindings, and numbered stage pipelines. |
| `templates/authentik_stages.md.j2` | Jinja2 template extracting custom stages from flow bindings and mapping step positions. |
| `templates/authentik_users_groups.md.j2` | Jinja2 template separating human vs. service accounts, group memberships, and RBAC roles. |
| `templates/authentik_rac.md.j2` | Jinja2 template listing RAC RDP/SSH/VNC endpoints, target hosts, and bound providers. |
| `tasks/publish_to_bookstack.yml` | Shared reusable BookStack API helper that locates existing chapters and creates or updates each page. |

---

## 🔌 Authentik API Endpoints & Authentication

* **Service Account:** `ansible-sync` (`Service Account` assigned to `authentik Read-only` role + global `Can view Provider`, `Can view Application`, `Can view Device`, `Can view Flow`, `Can view Flow stage binding`, & `Can view Brand` permissions; Bearer API token stored in Semaphore Variable Group `Authentik API`)
* **Endpoints Queried:**
  * `GET /api/v3/outposts/instances/?page_size=200` — Outpost instances and managed providers
  * `GET /api/v3/core/applications/?page_size=200&superuser_full_list=true` — SSO applications, slugs, launch URLs, and groups
  * `GET /api/v3/providers/all/?page_size=200` — Configured authentication/proxy/LDAP/RAC providers
  * `GET /api/v3/core/users/?page_size=200` & `/api/v3/core/groups/?page_size=200` — Directory users, account types, RBAC roles, and group memberships
  * `GET /api/v3/endpoints/devices/?page_size=200` — Managed endpoint devices and Remote Access Control (RAC) connection configs
  * `GET /api/v3/flows/instances/?page_size=200` & `/api/v3/flows/bindings/?page_size=200` — Custom authentication/enrollment flows and ordered stage bindings
  * `GET /api/v3/core/brands/?page_size=200` — Configured domain brands and default flow assignments

---

## ⚙️ Semaphore Configuration

* **Task Template:** `Sync Docs - Authentik`
* **Variable Groups Attached:**
  * `BookStack API` (`bookstack_url`, `bookstack_token_id`, `bookstack_token_secret`, `semaphore_public_url`, `github_repo_url`)
  * `Authentik API` (`authentik_url`, `authentik_api_token`)
* **Schedule:** Runs sequentially via **`Sync Docs - All Services`** (`15 3 * * *` — Daily at 3:15 AM CST)