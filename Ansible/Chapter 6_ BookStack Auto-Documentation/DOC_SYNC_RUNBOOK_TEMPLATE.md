# DOC_SYNC_RUNBOOK_TEMPLATE

### Purpose

This template creates a standardized **"How This Documentation Works"** runbook page inside the **Ansible** book under **Chapter 6: BookStack Auto-Documentation** (`Page X: <Service> Sync`). While your `.md.j2` Jinja2 templates output live infrastructure inventory into each service's dedicated BookStack book, these Chapter 6 pages document the **automation plumbing** behind every sync pipeline in one central place.

### When to Use It

* **Documenting a New Book Sync:** Whenever you finish setting up a new `sync_<service>_docs.yml` playbook in `homelab-ansible`, copy this template into a new page in **Ansible → Chapter 6: BookStack Auto-Documentation** (following the `Page X: <Service Name> Sync` naming sequence).
* **Prompting Future AI Chats:** Feed this runbook template (alongside **BookStack Template**) into a new AI chat session whenever you want to spin up auto-documentation for a new service, or feed an existing `Page X` runbook when asking the AI to generate its matching Chapter 6 documentation page after a new book sync is live.
* **Troubleshooting & Maintenance:** Quickly check which API endpoints are queried, which Semaphore Variable Groups must be attached, and which `.j2` template controls a specific BookStack page if a nightly sync (`15 3 * * *`) fails or needs updates.

### Placeholder Reference

* `SERVICE_NAME` / `SERVICE`: Display name and lowercase slug of the target system (e.g., `UniFi` / `unifi`).
* `TARGET_BOOK` / `BOOK_SLUG`: Destination BookStack book title and URL slug where the live inventory is published (e.g., `Unifi` / `unifi`).
* `TARGET_CHAPTER` / `TARGET_PAGE` / `PAGE_SLUG`: Destination chapter and page link inside the target book.

---

🤖 **Automation Type:** Self-Updating Infrastructure Documentation  
**Orchestrator:** <a href="https://ansible.example.com" target="_blank" rel="noopener noreferrer">Ansible Semaphore</a> (`Sync Docs - SERVICE_NAME`)  
**Target Destination:** **TARGET_BOOK** Book → **TARGET_CHAPTER** → **TARGET_PAGE**

---

## 📋 Overview

Brief summary of what API or CLI endpoints this playbook queries and what live documentation it generates in BookStack.

---

## 📑 Synced Chapters & Pages

| 📚 Chapter & Target Page | 📄 Template (`templates/`) | 📝 Contents |
| :--- | :--- | :--- |
| **TARGET_CHAPTER** *(or `BOOK_NAME (Book Root)`)*<br>↳ 📄 <a href="/books/BOOK_SLUG/page/PAGE_SLUG" target="_blank" rel="noopener noreferrer"><strong>TARGET_PAGE</strong></a> | `SERVICE_inventory.md.j2` | Summary of the live tables, status indicators, and configuration details rendered on this page. |

---

## 📂 Repository Files (GitHub - <a href="https://github.com/Homelab/homelab-ansible" target="_blank" rel="noopener noreferrer">homelab-ansible</a> private repository)

| 📁 File Path | ⚙️ Role |
| :--- | :--- |
| `playbooks/sync_SERVICE_docs.yml` | Main playbook querying SERVICE_NAME and pushing the rendered Markdown to BookStack. |
| `templates/SERVICE_inventory.md.j2` | Jinja2 template formatting the collected data into Markdown tables. |
| `tasks/publish_to_bookstack.yml` | Shared reusable BookStack API helper that locates the target book/chapter and creates or updates the page. |

---

## 🔌 Data Sources & Authentication

* **Authentication:** Credentials stored in Semaphore Variable Group `SERVICE API`
* **Endpoints / Commands Queried:**
  * `GET /api/...` — Description of data retrieved

---

## ⚙️ Semaphore Configuration

* **Task Template:** `Sync Docs - SERVICE_NAME`
* **Variable Groups Attached:**
  * `BookStack API` (`bookstack_url`, `bookstack_token_id`, `bookstack_token_secret`, `semaphore_public_url`, `github_repo_url`)
  * `SERVICE API` (`...`)
* Schedule: Runs sequentially via Sync Docs - All Services (15 3 * * * — Daily at 3:15 AM CST)