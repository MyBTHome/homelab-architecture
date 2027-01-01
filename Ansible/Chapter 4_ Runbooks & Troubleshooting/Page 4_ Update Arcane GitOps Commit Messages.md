# Page 4: Update Arcane GitOps Commit Messages

🤖 **Automation Type:** API Fleet Configuration & GitOps Standardization  
**Orchestrator:** <a href="https://<service>.example.com" target="_blank" rel="noopener noreferrer">Ansible Semaphore</a> (`Update Arcane/GitOps Commit Message`)  
**Target Destination:** **Docker** Book → **Arcane Management** ([`Page 7: Bulk-Updating Arcane GitOps Commit Messages`](https://<service>.example.com/books/docker/page/page-7-bulk-updating-arcane-gitops-commit-messages) SOP) & **Arcane REST API** (`docker-host`, `TrueNAS`, `BT-Mail`)

---

## 📋 Overview

This playbook queries the **Arcane REST API** (`https://<service>.example.com`) directly from Semaphore (`localhost`) without requiring SSH access to individual Docker hosts. Because Arcane uses a static commit message template per Git Sync configuration (`Pull and push` and `Push` modes) rather than prompting on individual stack saves, this automation authenticates using a **Global Admin** API key retrieved dynamically from **OpenBao** (`<org>/<repo>`), enumerates all connected agents (`docker-host`, `TrueNAS`, and `BT-Mail`), fetches both active and archived GitOps syncs with high pagination limits, and updates the `commitMessage` template across every push-capable sync in a single run.

---

## 🎯 Target Agents & Scope

| 🖥️ Arcane Agent | 🌐 Host Node | 🔄 Sync Scope |
| :--- | :--- | :--- |
| **docker-host** (`0`) | `docker-host` (Primary Docker Host) | All active & archived `Pull and push` / `Push` GitOps syncs |
| **TrueNAS** | `truenas-vm` (Storage & Media Docker Host) | All active & archived `Pull and push` / `Push` GitOps syncs |
| **BT-Mail** | `homelab-vm` (Mail-Dedicated Docker Host) | All active & archived `Pull and push` / `Push` GitOps syncs |

---

## 📂 Repository Files (GitHub - `<ansible-repo>` private repository)

| 📁 File Path | ⚙️ Role |
| :--- | :--- |
| [`playbooks/update_arcane_gitops_message.yml`](https://github.com) | Main playbook that loads OpenBao secrets, fetches all agents and GitOps syncs (active + archived), and patches `commitMessage` across all matching syncs. |
| [`tasks/load_openbao_secrets.yml`](https://github.com) | Shared OpenBao secret loader invoked with `openbao_extra_paths: ["Arcane"]` to expose `<org>/<repo>/Arcane` keys as lowercase Ansible facts (`arcane_api_key`). |

---

## 🔌 Arcane REST API Endpoints & Authentication

* **API Key:** Global Admin key stored in OpenBao under `<org>/<repo>` (`ARCANE_API_KEY`). *Must have **Global Admin** enabled; non-admin keys fail with `403 Forbidden` when querying remote agents.*
* **Authentication Header:** `X-Api-Key: {{ arcane_api_key }}` (do not send a `Bearer` token alongside it).
* **Endpoints Queried:**
  * `GET /api/agents?limit=500&pageSize=500` — Retrieves all local and remote Arcane agent IDs.
  * `GET /api/agents/{id}/gitops/syncs?limit=500&pageSize=500&includeArchived=true&archived=true` — Lists all active and archived GitOps sync configurations per agent, bypassing the default 20-item pagination limit.
  * `PATCH /api/agents/{id}/gitops/syncs/{syncId}` — Updates the `commitMessage` payload (`Sync {project} backup from Arcane by {user}`). Pull-only syncs are safely skipped via `ignore_errors: true`.

---

## ⚙️ Semaphore Configuration

* **Task Template:** [`Update Arcane/GitOps Commit Message`](https://<service>.example.com/project/1/views/1/templates/31/tasks)
* **Playbook:** `playbooks/update_arcane_gitops_message.yml`
* **Variable Groups / Environment Attached:** Standard OpenBao-enabled Semaphore environment (`OPENBAO_URL`, `OPENBAO_TOKEN`)
* **Survey Variables (Optional):** `custom_commit_message` (`String`) — Allows overriding the default `Sync {project} backup from Arcane by {user}` template at runtime in the Semaphore UI (`{project}` and `{user}` placeholders supported).
* **Execution Mode:** On-demand manual run whenever standardizing or updating GitOps commit templates across the fleet.