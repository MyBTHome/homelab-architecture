# Mailcow Sync

🤖 **Automation Type:** Self-Updating Infrastructure Documentation  
**Orchestrator:** <a href="https://ansible.example.com" target="_blank" rel="noopener noreferrer">Ansible Semaphore</a> (`Sync Docs - Mailcow`)  
**Target Destination:** **Mailcow** Book → **Inventory & Routing** & **Infrastructure & Configs**

---

## 📋 Overview

Queries the Mailcow REST API, extracts sanitized `mailcow.conf`, custom Compose/Postfix overrides (`outproxy`), and Unbound resolver configs from `108-mail-server` (`mail-server.example.com`), and verifies live public DNS authentication records (`MX`, `SPF`, `DKIM`, `DMARC`, `PTR`) to publish three structured inventory pages across two chapters in the **Mailcow** book.

---

## 📑 Synced Chapters & Pages

| 📚 Chapter & Target Page | 📄 Template (`templates/`) | 📝 Contents |
| :--- | :--- | :--- |
| **Inventory & Routing**<br>↳ 📄 <a href="/books/mailcow/page/domains-mailboxes-aliases" target="_blank" rel="noopener noreferrer"><strong>Domains, Mailboxes & Aliases</strong></a> | `mailcow_accounts.md.j2` | Summary scorecard, active mail domains, mailbox accounts & quota usage, and custom forwarding aliases. |
| **Inventory & Routing**<br>↳ 📄 <a href="/books/mailcow/page/dns-dynu-relay-outproxy" target="_blank" rel="noopener noreferrer"><strong>DNS, Dynu Relay & Outproxy</strong></a> | `mailcow_routing.md.j2` | Outbound Dynu SMTP relayhosts, live public DNS records (`MX`, `SPF`, `DKIM`, `DMARC`, `PTR`), and Postfix/Compose routing overrides. |
| **Infrastructure & Configs**<br>↳ 📄 <a href="/books/mailcow/page/containers-configs-unbound" target="_blank" rel="noopener noreferrer"><strong>Containers, Configs & Unbound</strong></a> | `mailcow_infra.md.j2` | Docker container health status, custom Unbound resolver configs (`data/conf/unbound/`), and sanitized `mailcow.conf`. |

---

## 📂 Repository Files (GitHub - <a href="https://github.com/Homelab/homelab-ansible" target="_blank" rel="noopener noreferrer">homelab-ansible</a> private repository)

| 📁 File Path | ⚙️ Role |
| :--- | :--- |
| `playbooks/sync_mailcow_docs.yml` | Main playbook querying Mailcow's REST API, host configs on `mail-server.example.com`, and live DNS records before pushing rendered Markdown to BookStack. |
| `templates/mailcow_accounts.md.j2` | Jinja2 template formatting domains, mailboxes, and aliases into Markdown tables. |
| `templates/mailcow_routing.md.j2` | Jinja2 template formatting Dynu relayhosts, live DNS checks, and Postfix/Compose overrides. |
| `templates/mailcow_infra.md.j2` | Jinja2 template formatting container health, Unbound configs, and sanitized `mailcow.conf`. |
| `tasks/publish_to_bookstack.yml` | Shared reusable BookStack API helper that locates or creates the target book/chapter and creates or updates each page. |

---

## 🔌 Data Sources & Authentication

* **Authentication:** Read-Only API key stored in Semaphore Variable Group `Mailcow API` (`X-API-Key` header) + SSH access (`bt-mail` key) to `mail-server.example.com`
* **Endpoints / Commands Queried:**
  * `GET /api/v1/get/domain/all` — Active mail domains, mailbox counts, and domain quotas
  * `GET /api/v1/get/mailbox/all` — Mailboxes, display names, and quota usage
  * `GET /api/v1/get/alias/all` — Custom forwarding aliases (`address != goto`)
  * `GET /api/v1/get/relayhost/all` — Configured outbound Dynu SMTP relayhosts
  * `GET /api/v1/get/status/containers` — Running status of all Mailcow Docker containers
  * Host CLI (`mail-server.example.com`) — Sanitized `mailcow.conf`, `docker-compose.override.yml`, `data/conf/postfix/extra.cf`, `data/conf/unbound/*`, and live `dig` checks (`MX`, `TXT`/`SPF`, `DKIM`, `DMARC`, `PTR`)

---

## ⚙️ Semaphore Configuration

* **Task Template:** `Sync Docs - Mailcow`
* **SSH Key:** `bt-mail`
* **Variable Groups Attached:**
  * `BookStack API` (`bookstack_url`, `bookstack_token_id`, `bookstack_token_secret`, `semaphore_public_url`, `github_repo_url`)
  * `Mailcow API` (`mailcow_url`, `mailcow_api_token`, `mailcow_domain`)
* **Schedule:** Runs sequentially via `Sync Docs - All Services` (`15 3 * * *` — Daily at 3:15 AM CST)