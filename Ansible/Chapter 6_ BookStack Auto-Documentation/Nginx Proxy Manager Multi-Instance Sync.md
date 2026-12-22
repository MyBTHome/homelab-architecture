# Nginx Proxy Manager Multi-Instance Sync

🤖 **Automation Type:** Self-Updating Infrastructure Documentation  
**Orchestrator:** <a href="{{ semaphore_public_url }}" target="_blank" rel="noopener noreferrer">Ansible Semaphore</a> (`Sync Docs - Nginx Proxy Manager`)  
**Target Destination:** **Reverse Proxy** Book → **Chapter 1: Proxy**, **Chapter 2: Nasproxy**, & **Chapter 3: Mailproxy** (`Proxy Hosts & SSL Inventory` Page)

---

## 📋 Overview

This playbook queries the **Nginx Proxy Manager (NPM) REST API** across all three Docker-hosted reverse proxy instances (`Proxy` on `117-apptainer`, `Nasproxy` on `119-truenas`, and `Mailproxy` on `108-mail-server`) directly from Semaphore (`localhost`) without requiring SSH access. For each instance, it authenticates using a dedicated non-2FA read-only `user@example.com` service account, pulls all configured proxy hosts, forward targets (`Scheme://IP:Port`), SSL/Force-HTTPS status, feature flags (`WS`, `ExploitBlock`, `Cache`, `ACL`), SSL certificates, and redirection hosts, and publishes an alphabetically sorted inventory page into each corresponding BookStack chapter.

---

## 📑 Synced Chapters & Pages

| 📚 Chapter & Target Page | 🌐 NPM Instance | 🖥️ Host VM / Node |
| :--- | :--- | :--- |
| **Chapter 1: Proxy**<br>↳ 📄 <a href="/books/reverse-proxy/page/proxy-hosts-ssl-inventory" target="_blank" rel="noopener noreferrer"><strong>Proxy Hosts & SSL Inventory</strong></a> | Primary NPM Portal | `117-apptainer` (Docker) |
| **Chapter 2: Nasproxy**<br>↳ 📄 <a href="/books/reverse-proxy/page/proxy-hosts-ssl-inventory-iO9" target="_blank" rel="noopener noreferrer"><strong>Proxy Hosts & SSL Inventory</strong></a> | Storage & Media NPM Portal | `119-truenas` (Docker) |
| **Chapter 3: Mailproxy**<br>↳ 📄 <a href="/books/reverse-proxy/page/proxy-hosts-ssl-inventory-Md7" target="_blank" rel="noopener noreferrer"><strong>Proxy Hosts & SSL Inventory</strong></a> | Mail-Dedicated NPM Portal | `108-mail-server` (Docker) |

---

## 📂 Repository Files (GitHub - <a href="{{ github_repo_url }}" target="_blank" rel="noopener noreferrer">homelab-ansible</a> private repository)

| 📁 File Path | ⚙️ Role |
| :--- | :--- |
| `playbooks/sync_npm_docs.yml` | Main playbook defining the three NPM instances (`Proxy`, `Nasproxy`, `Mailproxy`) and looping through each portal. |
| `tasks/sync_single_npm.yml` | Helper task file that authenticates against `/api/tokens`, queries proxy hosts, certificates, redirects, and streams, and invokes the BookStack publisher. |
| `templates/npm_inventory.md.j2` | Jinja2 template sorting proxy hosts alphabetically by domain and rendering summary cards, proxy routing tables, SSL certificate expirations, and redirection hosts. |
| `tasks/publish_to_bookstack.yml` | Shared reusable BookStack API helper that locates the `Reverse Proxy` book and chapters and creates or updates each page. |

---

## 🔌 Nginx Proxy Manager API Endpoints & Authentication

* **Service Account:** `user@example.com` (non-2FA service account created on all three NPM portals with **View** permissions on Proxy Hosts, Certificates, Redirection Hosts, and Streams)
* **Endpoints Queried per Instance:**
  * `POST /api/tokens` — Authenticates with `identity` and `secret` to retrieve a short-lived Bearer JWT token.
  * `GET /api/nginx/proxy-hosts` — Lists domain names, forward schemes/hosts/ports, SSL certificate associations, Force SSL flags, and feature toggles.
  * `GET /api/nginx/certificates` — Lists stored SSL certificates, SANs, providers, and expiration dates.
  * `GET /api/nginx/redirection-hosts` & `/api/nginx/streams` — Lists HTTP redirection rules and TCP/UDP streams.

---

## ⚙️ Semaphore Configuration

* **Task Template:** `Sync Docs - Nginx Proxy Manager`
* **Variable Groups Attached:**
  * `BookStack API` (`bookstack_url`, `bookstack_token_id`, `bookstack_token_secret`, `semaphore_public_url`, `github_repo_url`)
  * `NPM API` (`npm_proxy_url`, `npm_nasproxy_url`, `npm_mailproxy_url`, `npm_identity`, `npm_secret`)
* **Schedule:** Runs sequentially via **`Sync Docs - All Services`** (`15 3 * * *` — Daily at 3:15 AM CST)