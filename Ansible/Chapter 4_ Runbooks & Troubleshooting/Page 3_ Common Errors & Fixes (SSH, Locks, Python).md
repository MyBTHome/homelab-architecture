# Page 3: Common Errors & Fixes (SSH, Locks, Python)

## 1. Semaphore Fails to Start (`status=2/INVALIDARGUMENT`)
* **Symptom:** `systemctl restart semaphore` fails immediately after editing `/opt/semaphore/config.json`.
* **Cause:** Invalid JSON syntax (missing comma, duplicate `{ }` brackets, or an unsupported config key).
* **Fix:**
  1. Validate JSON syntax before restarting:
     ```bash
     python3 -m json.tool /opt/semaphore/config.json
     ```
  2. Inspect exact startup error details:
     ```bash
     journalctl -u semaphore -n 25 --no-pager
     ```

---

## 2. Authentik OIDC Button Missing or `redirect_uri_mismatch`
* **Symptom:** The **Sign in with Authentik** button does not appear on [Semaphore](`https://<service>.example.com`), or Authentik throws a redirect URI error.
* **Cause:**
  * In `/opt/semaphore/config.json`, `"redirect_url"` must be **only** the base domain (`https://<service>.example.com`), because Semaphore appends `/api/auth/oidc/authentik/redirect` automatically.
  * In Authentik's OAuth2/OIDC Provider settings, the Redirect URI must include the full callback path (`https://<service>.example.com/api/auth/oidc/authentik/redirect/`).
* **Fix:** Correct both URLs, restart Semaphore (`systemctl restart semaphore`), and hard-refresh the browser (`Ctrl + Shift + R`).

---

## 3. Blank Screen Behind Nginx Proxy Manager (NPM)
* **Symptom:** `https://<service>.example.com` loads a blank page or fails live task log streaming.
* **Fix:** In [NPM Proxy]('<service>.example.com`), verify the `<service>.example.com` Proxy Host has:
  * **Forward Scheme / IP / Port:** `http` -> `10.0.0.x` : `3000`
  * **Websockets Support:** **ON**
  * **Block Common Exploits:** **OFF**

---

## 4. Email Alerts Fail (`530 "SMTP authentication is required"`)
* **Symptom:** SMTP test or email task fails against Dynu SMTP relay on port `587`.
* **Cause:** `STARTTLS` was not explicitly enabled in `/opt/semaphore/config.json`.
* **Fix:** Ensure both `"email_secure": true` and `"email_tls": true` are set alongside `"email_port": "587"` in `/opt/semaphore/config.json`, and confirm all 3 variables (`smtp_host`, `smtp_user`, `smtp_pass`) are placed under **Extra Variables** (not Secrets) in the `SMTP Credentials` Variable Group.

---

## 5. SSH Errors (`Host key verification failed` or Self-SSH on `semaphore`)
* **Symptom A:** `Host key verification failed` when onboarding a new host.
  * **Fix:** Scan the host's public key fingerprint into `~/.ssh/<DEPLOY_KEY>` on `homelab-vm`:
    ```bash
    ssh-keyscan -H <hostname>.example.com >> ~/.ssh/known_hosts
    ```
* **Symptom B:** `semaphore` fails to SSH into itself (`10.0.0.x`).
  * **Fix:** Keep `semaphore ansible_connection=local` under `[control_node]` in `Homelab Fleet` so tasks run locally without SSH.
* **Symptom C:** `Could not match supplied host pattern, ignoring: <group_name>`
  * **Fix:** Check the **Limit** pill spelling on the Task Template to ensure it matches the exact `[bracketed]` group name or host alias in the selected Inventory.

---

## 6. APT Lock Contention (`Could not get lock /var/lib/dpkg/lock-frontend`)
* **Symptom:** `apt` task fails because another package process holds the dpkg lock.
* **Fix:** Verify `unattended-upgrades`, `apt-daily.timer`, and `apt-daily-upgrade.timer` are stopped and disabled on the affected host using `playbooks/disable-unattended-upgrades.yml`.