# Page 3: GitHub Repository & Semaphore Integration

## Overview
All Ansible playbooks, Jinja2 documentation templates, helper scripts, and collection requirements are version-controlled in a private GitHub repository (`<org>/<ansible-repo>`) rather than stored locally on the control node. Every time a Task Template executes, Semaphore automatically pulls the latest commit from the `main` branch before running Ansible.

---

## 1. Repository Details & Folder Layout

| Attribute | Value |
| :--- | :--- |
| **Repository URL (SSH)** | `user@example.com:<org>/<ansible-repo>.git` |
| **Web URL** | [<ansible-repo>](https://github.com) |
| **Visibility** | Private |
| **Default Branch** | `main` |
| **Authentication** | Repository Deploy Key (`GitHub Deploy Key` / `Ansible SSH Key` from Vaultwarden) |

### Directory Structure
```text
<ansible-repo>/
├── collections/    # Ansible Galaxy collection requirements (requirements.yml)
├── files/          # Helper Bash and Python scripts executed on target hosts
├── playbooks/      # Patching, backup, certificate, and BookStack sync playbooks
├── tasks/          # Shared reusable task files (e.g., load_openbao_secrets.yml, BookStack API publishing)
├── templates/      # Jinja2 Markdown templates (.md.j2) for auto-documentation
└── README.md       # Repository overview
```

> **Security Rule:** Never commit plain-text IP inventories, SSH private keys, API tokens, or SMTP credentials to GitHub. All inventories live inside Semaphore's encrypted SQLite database, non-secret service URLs/parameters live in Semaphore **Variable Groups**, and all passwords/API tokens are fetched dynamically at runtime from **OpenBao**.

---

## 2. GitHub Deploy Key Setup
1. Generate an **Ed25519** SSH key pair inside **Vaultwarden (Bitwarden)**.
2. In GitHub, open **`<org>/<ansible-repo>` -> Settings -> Deploy keys -> Add deploy key**:
   * **Title:** `Semaphore LXC`
   * **Key:** Paste the public key from Vaultwarden (`ssh-ed25519 ...`).
   * **Allow write access:** Unchecked (read-only pull access is all Semaphore requires).
3. In Semaphore, open **Key Store -> New Key**:
   * **Name:** `GitHub Deploy Key` *(or `Ansible SSH Key`)*
   * **Type:** `SSH Key`
   * **Private Key:** Paste the full private key block (`<REDACTED_PEM_KEY>`).
4. In Semaphore, open **Repositories -> New Repository**:
   * **Name:** `<ansible-repo>`
   * **URL or path:** `user@example.com:<org>/<ansible-repo>.git`
   * **Branch:** `main`
   * **Access Key:** `GitHub Deploy Key`

---

## 3. Centralized Secrets & Semaphore Variable Groups (`OpenBAO`)
Because Semaphore Community Edition does not include native external secret-store syncing, all sensitive credentials (API tokens, service passwords, database root passwords, and SMTP credentials) are centralized in **OpenBao** (`<org>/<repo>`, `secret/<engine-or-scope>`, and `secret/docker-host`) and pulled dynamically at runtime:

1. **Semaphore `OpenBAO` Variable Group:**
   * Navigate to **Variable Groups -> `OpenBAO`** and store two **Environment Variables** (sourced from Vaultwarden **`OpenBAO-Arcane Tokens`**):

| Variable Name | Description | Source |
| :--- | :--- | :--- |
| `OPENBAO_URL` | (`https://<service>.example.com`) | Infrastructure standard |
| `OPENBAO_TOKEN` | Read-only `arcane-secrets` service token (`arcane-read` policy) | Vaultwarden (`OpenBAO-Arcane Tokens`) |

2. **Non-Secret Service Variable Groups:**
   * Existing service Variable Groups (`BookStack API`, `ProxmoxVE API`, `OPNsense API`, `SMTP Credentials`, `Authentik LDAP`, etc.) retain **only** non-secret configuration under the **VARIABLES** tab (`bookstack_url`, `proxmox_url`, `smtp_to`, `ldap_uri`, etc.), with zero entries under **SECRETS**.
3. **Reusable Loader Task (`tasks/load_openbao_secrets.yml`):**
   * Playbooks include `../tasks/load_openbao_secrets.yml` as their first task, which queries OpenBao's KV v2 HTTP API (`no_log: true`), automatically registers every key from `<org>/<repo>` as a lowercase playbook variable, and maps `GLOBAL_EMAIL_*` from `secret/<engine-or-scope>` to `smtp_host`, `smtp_port`, `smtp_user`, `smtp_pass`, and `smtp_from`.

---

## 4. Notification & Alerting Architecture
Homelab uses a dual-layer notification setup:

1. **Detailed Run Summaries (Ansible `community.general.mail`):** Patching and backup playbooks send custom HTML emails directly via Dynu SMTP (`STARTTLS`, port `587`) using credentials fetched from `secret/<engine-or-scope>` in OpenBao.
2. **Task Failure Alerts (Semaphore Built-In Alerts):**
   * Project-level alerts are enabled under **Dashboard -> Settings -> Allow alerts**.
   * User-level alerts are enabled on the primary Semaphore admin account (**Send alerts** checked, and listed under **Project -> Team**).
   * Standard `TASK` templates automatically email the admin alert address if a playbook crashes before reaching its email step.