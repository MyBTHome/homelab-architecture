# Page 7: Bulk-Updating Arcane GitOps Commit Messages

## Overview
Arcane does not allow entering a custom commit message on individual stack saves; instead, it uses a static commit message template configured per Git Sync. This setting only applies to syncs that push commits back to GitHub (`Pull and push` or `Push` modes) and does not affect `Pull`-only syncs.

To avoid manually opening and editing dozens of sync configurations across multiple agents (`docker-host`, `TrueNAS`, `BT-Mail`), this Ansible playbook uses the Arcane REST API to bulk-update the `commitMessage` field across all active and archived GitOps syncs.


> **⚠️ Secrets Management Requirement** — Do not hardcode the Arcane API key in the playbook or Semaphore survey variables. The API key (`ARCANE_API_KEY`) is stored in **OpenBao** under `<org>/<repo>` and loaded dynamically at runtime via `tasks/load_openbao_secrets.yml`.

---

## Prerequisites

### 1. Arcane API Key Configuration
* **Location:** Arcane → **System → [API Keys](https://<service>.example.com/system/api-keys)**
* **Permissions:** Must have **Global Admin** enabled.
  * *Why:* Non-admin keys (`All permissions (non-admin)`) fail with `403 Forbidden` when querying remote agents (`TrueNAS`, `BT-Mail`) or listing GitOps syncs across agents.
* **Authentication Header:** `X-Api-Key: <ARCANE_API_KEY>` (do not send a `Bearer` token alongside it).

### 2. OpenBao Secret Path
* **Mount:** `Homelab`
* **Path:** `Arcane`
* **Key:** [`ARCANE_API_KEY`](https://<service>.example.com/ui/vault/secrets/<org>/<repo>/Arcane)

---
## Playbook & Semaphore Execution
* **Playbook Reference:** `playbooks/update_arcane_gitops_message.yml` *(See the **Update Arcane GitOps Commit Message Playbook** page in the **Ansible** book)*
* **Semaphore Template:** `Update Arcane/GitOps Commit Message`
* **Semaphore Environment:** Attach the standard OpenBao-enabled Semaphore environment (provides `OPENBAO_URL` and `OPENBAO_TOKEN` for `load_openbao_secrets.yml`).
* **Optional Override (Survey Variable):** Add `custom_commit_message` (`String`) in Semaphore's Survey Variables if you want to enter a custom template in the UI at runtime. Supported Arcane placeholders:
  * `{project}` — Replaced with the Arcane stack/project name.
  * `{user}` — Replaced with the username that triggered the sync/save.

---

## API Gotchas & Troubleshooting Notes
* **Pagination Cutoff:** `GET /api/agents/{id}/gitops/syncs` defaults to 20 results per page. Always keep `?limit=500&pageSize=500` in the query string so agents with more than 20 stacks (such as `docker-host`) are not truncated.
* **Archived Stacks:** Archived projects are excluded from the syncs list unless `includeArchived=true&archived=true` is passed.
* **Endpoint Naming:** Arcane v3.6.0 exposes agents at `/api/agents` (not `/api/environments`).
* **Pull-Only Syncs:** Any sync configured as `Pull` only does not accept a `commitMessage` field; `ignore_errors: true` on the `PATCH` task allows the playbook to skip those safely without failing the run.