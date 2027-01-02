# Page 5: Resetting Public Documentation Git History

## Summary
The `playbooks/reset_public_docs_history.yml` playbook squashes the commit history of the public sanitized showcase repository ([<org>/<public-portfolio-repo>](https://github.com)) down to a **single clean snapshot commit**.

### When to Use This Runbook
Run this playbook whenever new PII, internal hostnames, or sanitization patterns are added to `files/sanitize_rules.json` or `files/sanitize_bookstack_export.py` and you need to purge previously committed history from GitHub while preserving the current sanitized files and custom `README.md`.

---

## Configuration & Repository Paths

| Component | Path / Value | Notes |
| :--- | :--- | :--- |
| **Playbook Path** | [`playbooks/reset_public_docs_history.yml`](https://github.com) | Stored in `<ansible-repo>` |
| **Target Repository** | `user@example.com:<org>/<public-portfolio-repo>.git` | Public sanitized documentation repo |
| **Local Staging Directory** | `/path/to/local/staging` | Must be populated by [`backup_bookstack_github.yml`](https://github.com) first |
| **SSH Deploy Key** | `~/.ssh/<DEPLOY_KEY>` | Used via `GIT_SSH_COMMAND` (`IdentitiesOnly=yes`) |
| **Semaphore Variable Groups** | **None required** | No OpenBao secrets are needed for this task |

> **Important:** Always run your primary BookStack backup & sanitization playbook (`playbooks/backup_bookstack_github.yml`) **first** so `/path/to/local/staging` contains the latest scrubbed files and passes the leak audit before rewriting Git history.
{.callout .warning}

---

## Execution Workflow

1. **Run Sanitized Backup First:** Trigger your BookStack GitHub backup template [Push Bookstack to Github](https://<service>.example.com/project/1/views/1/templates/27/tasks) so `/path/to/local/staging` is freshly scrubbed and pushed.
2. **Trigger History Reset:** Run the [`Reset Public Docs History`](https://<service>.example.com/project/1/views/1/templates/32/tasks) task template (`playbooks/reset_public_docs_history.yml`) in Semaphore.
   * **What the playbook executes:**
     1. Verifies `/path/to/local/staging/.git` exists and syncs `main`.
     2. Checks out a history-free orphan branch (`latest_branch`).
     3. Stages all current files (`git add -A`, preserving the root `README.md`) and creates a single commit.
     4. Replaces the old `main` branch (`git branch -D main` → `git branch -m main`) and force-pushes (`git push -f origin main`).

---

## Verification

1. **Semaphore Console Output:** Confirm the task finishes with `failed=0` and prints:
   ```text
   HISTORY_RESET_STATUS: Public GitHub history wiped and replaced with 1 clean commit.
   ```
2. **GitHub Repository Check:** Open [<org>/<public-portfolio-repo>](https://github.com) and confirm the commit history badge displays **`1 Commit`** and your root `README.md` renders intact.

---

## Related Documentation
* **Sanitization Rules:** [`files/sanitize_rules.json`](https://github.com) & [`files/sanitize_bookstack_export.py`](https://github.com)
* **Automated Wiki Backup Pipeline:** [`playbooks/backup_bookstack_github.yml`](https://github.com)