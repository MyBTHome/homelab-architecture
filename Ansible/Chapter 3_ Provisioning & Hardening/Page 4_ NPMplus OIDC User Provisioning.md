# Page 4: NPMplus OIDC User Provisioning

🤖 **Automation Type:** Identity & Access Provisioning (OIDC Pre-Provisioning)  
**Orchestrator:** <a href="https://ansible.example.com/project/1/views/1/templates/28/tasks" target="_blank" rel="noopener noreferrer">Ansible Semaphore</a> (`Sync NPMplus Users`)  
**Target Destination:** **NPMplus** Instances (`proxy`, `nasproxy`, `mailproxy`)

---

## 📋 Overview

Because NPMplus does not automatically create local user accounts upon initial OIDC login, this playbook queries the Authentik API for active members of the `ldapadmins` group and pre-provisions matching local administrator accounts (`roles: ["admin"]`) across all three NPMplus reverse proxy instances (`proxy`, `nasproxy`, and `mailproxy`).

---

## 🎯 Target Instances & Scope

| 🖥️ Instance | 🔗 Target Variable | 👤 Provisioned Role | 📝 Sync Behavior |
| :--- | :--- | :--- | :--- |
| **proxy** | `npm_proxy_url` | `admin` (`is_disabled: false`) | Idempotent; skips existing emails (case-insensitive) and creates missing accounts. |
| **nasproxy** | `npm_nasproxy_url` | `admin` (`is_disabled: false`) | Idempotent; skips existing emails (case-insensitive) and creates missing accounts. |
| **mailproxy** | `npm_mailproxy_url` | `admin` (`is_disabled: false`) | Idempotent; skips existing emails (case-insensitive) and creates missing accounts. |

---

## 📂 Repository Files (GitHub - <a href="https://github.com/Homelab/homelab-ansible/tree/main" target="_blank" rel="noopener noreferrer">homelab-ansible</a> private repository)

| 📁 File Path | ⚙️ Role |
| :--- | :--- |
| `playbooks/sync_npm_users.yml` | Main playbook that validates Semaphore variables, fetches active `ldapadmins` members from Authentik, and loops through all three NPMplus instances. |
| `tasks/sync_single_npm_users.yml` | Reusable task file that authenticates against a single NPMplus API, checks existing user emails, and creates missing OIDC admin accounts. |

---

## 🔌 Data Sources & Authentication

* **Authentication:**
  * **Authentik:** Bearer token stored in Semaphore Variable Group `Authentik API` (`authentik_api_token`)
  * **NPMplus:** API token generated dynamically per instance via `POST /api/tokens` using `npm_identity` and `npm_secret` from Variable Group `NPM API`
* **Endpoints Queried:**
  * `GET /api/v3/core/groups/?name=ldapadmins&include_users=true` *(Authentik)* — Retrieves full user objects (`pk`, `username`, `name`, `email`, `is_active`) for members of `ldapadmins`.
  * `POST /api/tokens` *(NPMplus)* — Authenticates admin credentials and retrieves a short-lived Bearer token.
  * `GET /api/users` *(NPMplus)* — Lists existing local NPMplus accounts to prevent duplicate user creation.
  * `POST /api/users` *(NPMplus)* — Pre-creates missing OIDC users with `admin` privileges so email claims match on login.

---

## ⚙️ Semaphore Configuration

* **Task Template:** `Sync NPMplus Users`
* **Playbook Filename:** `playbooks/sync_npm_users.yml`
* **Variable Groups Attached:**
  * `Authentik API` (`authentik_url`, `authentik_admin_group`, `authentik_api_token`)
  * `NPM API` (`npm_proxy_url`, `npm_nasproxy_url`, `npm_mailproxy_url`, `npm_identity`, `npm_secret`)
* **Schedule:** Run manually when onboarding new admins, on a recurring cron schedule, or via an Authentik Event/Webhook trigger when `ldapadmins` membership changes.  There is no automated schedule currently set.