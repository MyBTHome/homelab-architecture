# Page 1: Control Node Setup & Installation

## Overview
The Homelab Ansible control node runs inside a dedicated LXC container paired with **Semaphore UI** as the web dashboard and scheduler. Playbooks are version-controlled in a private GitHub repository [Homelab/homelab-ansible](https://github.com/Homelab/homelab-ansible/tree/main) and pulled dynamically at runtime.

---

## Container Specifications

| Attribute | Value |
| :--- | :--- |
| **Proxmox Host** | `pve-node-01` |
| **CT ID / Hostname** | `100` (`semaphore`) |
| **Internal IP** | `10.0.0.x` (Port `:3000`) |
| **Public / Reverse Proxy URL** | `https://ansible.example.com` (via NPM on `117-apptainer`) |
| **OS / Resources** | Ubuntu LXC — 2 vCPU, 2 GiB RAM, 30 GiB Boot Disk |
| **Ansible Version** | `ansible [core 2.16.3]` (`ansible.posix`, `community.general`) |
| **Semaphore Version** | `2.20.23` (SQLite backend) |

---

## Initial Deployment
Deployed using the Proxmox VE Community Scripts helper on `pve-node-01`:

```bash
bash -c "\$(curl -fsSL https://githubusercontent.com)"
```

* Default initial admin credentials were retrieved from `/home/automation/semaphore.creds` on `pve-node-01` prior to disabling local password login.

---

## Reverse Proxy Configuration (Nginx Proxy Manager)
External/internal HTTPS access is routed through Nginx Proxy Manager (`117-apptainer`) via an OPNsense Unbound split-DNS override pointing `ansible.example.com` to `117`:

* **Domain Name:** `ansible.example.com`
* **Forward Scheme / IP / Port:** `http` -> `10.0.0.x` : `3000`
* **Websockets Support:** Enabled (required for live task terminal logs)
* **Block Common Exploits:** Disabled (prevents false-positive blocks on Semaphore API/SPA assets)
* **SSL:** Wildcard certificate with **Force SSL** enabled

---

## Systemd Timezone Override
To ensure Semaphore's cron scheduler executes in local Central Time (`America/Chicago`) rather than UTC, a systemd drop-in override is configured at `/etc/systemd/system/semaphore.service.d/timezone.conf`:

```ini
[Service]
Environment="SEMAPHORE_SCHEDULE_TIMEZONE=America/Chicago"
```

Reload and restart commands after changes:
```bash
systemctl daemon-reload
systemctl restart semaphore
```

---

## Semaphore Configuration (`/opt/semaphore/config.json`)
Semaphore is configured to enforce Authentik OIDC SSO (with local password login disabled) and relay task notifications via Dynu SMTP (`STARTTLS` on port `587`):

```json
{
  "sqlite": {
    "host": "/opt/semaphore/database.sqlite"
  },
  "dialect": "sqlite",
  "tmp_path": "/opt/semaphore/tmp",
  "cookie_hash": <REDACTED>, 
  "cookie_encryption": <REDACTED>,
  "access_key_encryption": <REDACTED>,
  "password_login_disable": true,
  "web_host": "https://ansible.example.com",
  "email_alert": true,
  "email_sender": "user@example.com",
  "email_host": "Homelab-net-relay.dynu.com",
  "email_port": "587",
  "email_secure": true,
  "email_tls": false,
  "email_username": "user@example.com",
  "email_password": <REDACTED>,
   "oidc_providers": {
       "authentik": {
           "display_name": "Sign in with authentik",
           "provider_url": "https://authentik.example.com/application/o/semaphore/",
           "client_id": <REDACTED>,
           "client_secret": <REDACTED>,
           "redirect_url": "https://ansible.example.com/api/auth/oidc/authentik/redirect/",
           "username_claim": "preferred_username",
           "name_claim": "preferred_username",
           "email_claim": "email",
           "scopes": ["openid", "profile", "email"]
       }
   }
}
```

> **Note:** Always validate JSON syntax with `python3 -m json.tool /opt/semaphore/config.json` before running `systemctl restart semaphore`.