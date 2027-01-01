# BookStack GitHub Backup Sync

🤖 **Automation Type:** Off-Host Wiki & Asset Git Backup + Sanitized Public Portfolio Sync  
**Orchestrator:** <a href="https://<service>.example.com" target="_blank" rel="noopener noreferrer">Ansible Semaphore</a> (`Push Bookstack to Github`)  
**Target Destinations:**  
* **Private DR Backup:** **GitHub/<private-backup-repo>** (Private repository → `main` branch)  
* **Public Portfolio Docs:** **GitHub/<public-portfolio-repo>** (Public repository → `main` branch)

---

## 📋 Overview

This pipeline performs a daily, automated three-way export of the BookStack knowledge base. First, it exports the complete, unedited wiki—including all books, chapters, native Markdown pages, and uploaded screenshots—to a private disaster-recovery repository (`<org>/<private-backup-repo>`) while simultaneously syncing all non-empty Markdown pages into the self-hosted **Open WebUI** RAG Knowledge Base (`Homelab BookStack`). Immediately afterward, a Python sanitization pipeline scrubs sensitive data, omits binary screenshots and live inventory dumps, and pushes clean, readable Markdown guides to a public portfolio repository (`<org>/<public-portfolio-repo>`). It runs 15 minutes after `Sync Docs - All Services` completes so every nightly auto-synced infrastructure page and any manual documentation edits are processed together.

---

## 📑 Synced Structure & Assets

| 📚 Source Scope | 🔒 Private Repo (`<private-backup-repo>`) | 🌐 Public Repo (`<public-portfolio-repo>`) | 📝 Behavior & Sanitization |
| :--- | :--- | :--- | :--- |
| **Educational Guides & Runbooks** | `<Book Name>/<Chapter Name>/<Page Name>.md` | `<Book Name>/<Chapter Name>/<Page Name>.md` (with sanitized folder/file names) | Exported as native Markdown; public copy replaces internal hostnames/domains with readable aliases (`pve-node-01`, `example.com`) and redacts IPs, MACs, UUIDs, and secrets. |
| **Root-Level Pages** | `<Book Name>/<Page Name>.md` | `<Book Name>/<Page Name>.md` | Pages located directly at the root of a Book outside of a Chapter (excluding root `README.md`). |
| **Live Inventory & Sensitive Pages** | Full Markdown export | **Omitted** | Pages matching `SKIP_NAME_KEYWORDS` (user directories, DNS records, live VM/port tables, Wi-Fi SSIDs) or tagged with `&lt;!-- PRIVATE --&gt;` are excluded from the public repo. |
| **Uploaded Images & Screenshots** | `uploads/images/...` | **Omitted** (`> *[Image placeholder]*`) | Downloaded locally for the private repo; stripped from the public repo and replaced with clean Markdown image placeholders. |
| **Landing Page (`README.md`)** | Auto-generated repo README | Custom portfolio `README.md` preserved | `readme.md` is excluded from sanitization overwrite so the public repository's custom landing page stays intact. |

---

## 📂 Repository Files (GitHub - <a href="https://github.com" target="_blank" rel="noopener noreferrer"><private-backup-repo></a> (private repository) & Sanitized <a href="https://github.com" target="_blank" rel="noopener noreferrer"><public-portfolio-repo></a> (public repository)

| 📁 File Path | ⚙️ Role |
| :--- | :--- |
| `playbooks/backup_bookstack_github.yml` | Main Ansible playbook that clones/updates both `<private-backup-repo>` and `<public-portfolio-repo>`, triggers the exporter and sanitizer with `no_log: true`, commits/pushes changes to each repo independently, and emails a combined HTML summary report. |
| `files/export_bookstack_to_git.py` | Python script that paginates BookStack's REST API, exports pages to Markdown, downloads local `/uploads/` images into `/path/to/local/staging`, rewrites relative links, prunes deleted/renamed pages, and synchronously resets/re-indexes all non-empty `.md` pages into Open WebUI's `Homelab BookStack` Knowledge Base. |
| `files/sanitize_bookstack_export.py` | Python sanitization pipeline that reads `/path/to/local/staging`, filters out private/live-inventory pages, strips binary images, applies `ALIAS_MAP` and `SCRUB_RULES` regex redactions, and stages clean Markdown into `/path/to/local/staging`. |

---

## 🔌 Data Sources & Authentication

* **Secret Management (OpenBao):** Secrets are fetched dynamically at runtime via `tasks/load_openbao_secrets.yml` from `<org>/<repo>/ansible` (`bookstack_url`, `bookstack_token_id`, `bookstack_token_secret`, `open_webui_api_key`) and `<org>/<repo>/global` (SMTP credentials).
* **Open WebUI RAG Authentication:** `OPEN_WEBUI_URL` (`https://example.com`), `OPEN_WEBUI_API_KEY`, and `OPEN_WEBUI_KB_ID` (`<UUID>`) are injected into `export_bookstack_to_git.py` (with **API Key Endpoint Restrictions** disabled under Open WebUI **Admin Settings → General → Authentication**).
* **GitHub Authentication (Dual Write-Enabled Deploy Keys):**
  * **Private Backup Key:** `Semaphore BookStack Backup` on `<org>/<private-backup-repo>`, backed up in Vaultwarden and Semaphore **Key Store**, and stored locally on the Semaphore control node at `~/.ssh/<DEPLOY_KEY>` (`0600`).
  * **Public Docs Key:** `Semaphore Public Docs Sync` on `<org>/<public-portfolio-repo>`, stored locally on the Semaphore control node at `~/.ssh/<DEPLOY_KEY>` (`0600`).
* **Endpoints & Commands Queried:**
  * `GET /api/books`, `GET /api/chapters`, `GET /api/pages` — Retrieves the full BookStack hierarchy with pagination (`count=100`).
  * `GET /api/pages/{id}/export/markdown` — Exports each page's native Markdown content.
  * `GET /uploads/...` — Downloads referenced screenshots into `uploads/` for the private backup.
  * `POST /api/v1/knowledge/{kb_id}/reset` & `GET / DELETE /api/v1/files/` — Clears stale `.md` files from Open WebUI before syncing fresh exports.
  * `POST /api/v1/files/?process=true&process_in_background=false` & `POST /api/v1/knowledge/{kb_id}/file/add` — Synchronously embeds and attaches each non-empty Markdown page (`>= 10` bytes) to `Homelab BookStack`.
  * `git status --porcelain` / `git commit` / `git push origin main` — Commits and pushes independently to each repository only when file changes are detected.

---

## ⚙️ Semaphore Configuration

* **Task Template:** `Push Bookstack to Github`
* **Playbook Filename:** `playbooks/backup_bookstack_github.yml`
* **Survey / Extra Variables:**
  * `push_to_github` (Boolean, default `true` — set to `false` for local-only private staging in `/path/to/local/staging`)
  * `push_public` (Boolean, default `true` — set to `false` for local-only sanitized dry runs in `/path/to/local/staging`)
* **Variable Groups Attached:**
  * `BookStack API` (`bookstack_url`, `bookstack_token_id`, `bookstack_token_secret`)
  * `SMTP Credentials` (`smtp_host`, `smtp_port`, `smtp_user`, `smtp_pass`, `smtp_to`, `smtp_from`)
* **Schedule:** `30 3 * * *` — Daily at 3:30 AM CST (runs 15 minutes after `Sync Docs - All Services` completes at 3:15 AM CST).

---

## 🛡️ Sanitization Rules & Emergency History Scrubbing

For detailed documentation on how the sanitization pipeline filters sensitive pages, dry-run leak auditing commands, and the emergency procedure for squashing leaked commits from public Git history, see the companion runbook:
* **Related Guide:** *[Public Documentation Sanitization & Git History Scrubbing](books/ansible/page/public-documentation-sanitization-git-history-scrubbing)* (in this chapter)
<p class="callout info"><strong>Open WebUI & RAG Setup:</strong> For embedding parameters (<code>nomic-embed-text:latest</code>), <code>Homelab-CoPilot</code> model configuration, and SearXNG integration on docker-host, see <strong>Docker → Self-Hosted AI Stack (Ollama & Open WebUI) → <a href="/books/docker/page/open-webui-rag-homelab-copilot-searxng">Open WebUI RAG, Homelab-CoPilot & SearXNG</a></strong>.</p>