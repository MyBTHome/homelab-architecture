# vaultwarden

> 🔄 **Last Synced:** homelab-vm 03:16:17 CST via <a href="https://<service>.example.com" target="_blank" rel="noopener noreferrer">Ansible Semaphore</a> (**Sync Docs - Docker Compose**)

## 🐳 Stack Overview

| 📊 Status | 🖥️ Host Node | 🎛️ Orchestration | 📦 Services | 🌐 Networks |
| :---: | :---: | :---: | :---: | :---: |
| 🟢 **Running** | `docker-host` | <a href="https://<service>.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> / <a href="https://github.com" target="_blank" rel="noopener noreferrer">GitHub</a> | **1** | `proxy`, `postgres` |

> 🔐 **Environment Variables (`.env`):** Managed securely inside the <a href="https://<service>.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> management portal and backed up nightly via **Proxmox Backup Server (PBS)**.

---

## 🧩 Services & Containers

| 🏷️ Service Name | 📦 Container Name | 🖼️ Docker Image | 🌐 Networks | 💾 Host Volumes |
| :--- | :---: | :--- | :---: | :--- |
| **vaultwarden** | `vaultwarden` | `vaultwarden/server:latest` | `proxy, postgres` | `${DATA_DIR}` |
---

## 📄 Compose Definition (`compose.yaml`)

```yaml
services: 
  vaultwarden: 
    container_name: vaultwarden 
    image: vaultwarden/server:latest
    restart: unless-stopped 
    volumes: 
      - ${DATA_DIR}:/data/
    networks:
      - proxy-net
      - postgres-net
#    ports: 
#      - 8081:80
    environment: 
      - DOMAIN=${VAULT_DOMAIN}
      - DB_TYPE=postgresql
      - DATABASE_URL=${DATABASE_URL}
      - LOGIN_RATELIMIT_MAX_BURST=10 
      - LOGIN_RATELIMIT_SECONDS=60 
      - ADMIN_RATELIMIT_MAX_BURST=10 
      - ADMIN_RATELIMIT_SECONDS=60 
      - ADMIN_TOKEN: <REDACTED>}
      - ROCKET_ADDRESS=0.0.0.0
      - RUST_BACKTRACE=1
      - SENDS_ALLOWED=true
      - EMERGENCY_ACCESS_ALLOWED=true 
      - WEB_VAULT_ENABLED=true 
      - SIGNUPS_ALLOWED=false 
      - SIGNUPS_VERIFY=true 
      - SIGNUPS_VERIFY_RESEND_TIME=homelab-vm=5 
      - SIGNUPS_DOMAINS_WHITELIST=${DOMAIN_WHITELIST}
      - EXPERIMENTAL_CLIENT_FEATURE_FLAGS=ssh-agent,ssh-key-vault-item
      - SSO_ENABLED=true
      - SSO_CLIENT_ID: <REDACTED>}
      - SSO_CLIENT_SECRET: <REDACTED>}
      - SSO_AUTHORITY=${SSO_AUTHORITY}
      - SSO_ACCEPT_ALL_INVITES=true
      - SSO_SCOPES="openid email profile offline_access"
      - SSO_ALLOW_UNKNOWN_EMAIL_VERIFICATION=false
      - SS0_SIGNUPS_MATCH_EMAIL=true
      - SSO_CLIENT_CACHE_EXPIRATION=0
networks:
  postgres-net:
    external: true
  proxy-net:
    external: true
```