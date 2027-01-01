# NPM Reverse Proxy & SSL Cert Sync

## 📋 Overview
Nginx Proxy Manager (`<service>.example.com`) runs as a Docker container on `homelab-vm` (with persistent data mounted at `/srv/npm`) in front of Mailcow and handles automated Let's Encrypt DNS-01 renewals via the **Cloudflare API** for `<service>.example.com` (`npm-1`). Because Certbot runs inside the isolated NPM Docker container without access to Mailcow's host paths or Docker socket, an **Ansible Semaphore** playbook syncs renewed certificates to Mailcow and reloads mail services.

---

## 🔄 Certificate Sync Architecture

* **NPM Docker Host & Volume (`homelab-vm`):** `/srv/npm` (container data volume)
* **DNS-01 Challenge Provider:** Cloudflare API (configured inside NPM for automated Let's Encrypt renewals)
* **NPM Certificate Source (`homelab-vm`):** `/srv/npm/letsencrypt/live/npm-1/` (`fullchain.pem` & `privkey.pem`)
* **Mailcow SSL Target (`homelab-vm`):** `/opt/mailcow-dockerized/data/assets/ssl/` (`cert.pem` `0644` & `key.pem` `0600`)
* **Mailcow ACME Setting:** `SKIP_LETS_ENCRYPT=y` in `/opt/mailcow-dockerized/mailcow.conf` (disables Mailcow's built-in `acme-mailcow` container)
* **Automation Playbook:** `playbooks/sync_mailcow_certs.yml` in <a href="https://github.com" target="_blank" rel="noopener noreferrer"><ansible-repo></a>
* **Semaphore Task Template:** `Sync Certs - Mailcow` (runs weekly on Sundays at 4:00 AM CST; only restarts `postfix-mailcow`, `dovecot-mailcow`, and `nginx-mailcow` when file checksums change)

---

## 🛠️ Manual Verification & Force Sync

If you ever need to check the active certificate expiration on Mailcow or trigger a sync manually:

1. **Check active Mailcow certificate dates on `homelab-vm`:**
   ```bash
   openssl x509 -in /opt/mailcow-dockerized/data/assets/ssl/cert.pem -noout -subject -issuer -dates
   ```
2. **Trigger manual sync:** Run **`Sync Certs - Mailcow`** in <a href="https://<service>.example.com" target="_blank" rel="noopener noreferrer">Ansible Semaphore</a>.

---

## 🔗 Related Documentation

* **Ansible Book:** <a href="/books/ansible/page/mailcow-ssl-certificate-sync" target="_blank" rel="noopener noreferrer">Mailcow SSL Certificate Sync</a>