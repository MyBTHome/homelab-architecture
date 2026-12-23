# ezbookkeeping

> 🔄 **Last Synced:** 2026-12-23 03:16:23 CST via <a href="https://ansible.example.com" target="_blank" rel="noopener noreferrer">Ansible Semaphore</a> (**Sync Docs - Docker Compose**)

## 🐳 Stack Overview

| 📊 Status | 🖥️ Host Node | 🎛️ Orchestration | 📦 Services | 🌐 Networks |
| :---: | :---: | :---: | :---: | :---: |
| 🟢 **Running** | `117-apptainer` | <a href="https://arcane.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> / <a href="https://github.com/Homelab/Apptainer-Main-Apps/tree/main/ezbookkeeping" target="_blank" rel="noopener noreferrer">GitHub</a> | **1** | `proxy` |

> 🔐 **Environment Variables (`.env`):** Managed securely inside the <a href="https://arcane.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> management portal and backed up nightly via **Proxmox Backup Server (PBS)**.

---

## 🧩 Services & Containers

| 🏷️ Service Name | 📦 Container Name | 🖼️ Docker Image | 🌐 Networks | 💾 Host Volumes |
| :--- | :---: | :--- | :---: | :--- |
| **ezbookkeeping** | `ezbookkeeping` | `mayswind/ezbookkeeping` | `proxy` | `${HOST_LOCALTIME}`, `${HOST_SSL_CERTS}`, `${HOST_APP_STORAGE}`, `${HOST_APP_LOG}` |
---

## 📄 Compose Definition (`compose.yaml`)

```yaml
services:
  ezbookkeeping:
    image: mayswind/ezbookkeeping
    container_name: ezbookkeeping
    hostname: "docker"
    networks:
      - proxy
#    ports:
#      - "8082:8080"
    restart: unless-stopped
    environment:
    #  - "EBK_SERVER_DOMAIN=${SERVER_DOMAIN}"
      - "EBK_SERVER_ENABLE_GZIP=true"
    #  - "EBK_SERVER_PROTOCOL=https"
      - "EBK_SERVER_ROOT_URL=${ROOT_URL}"
    #  - "EBK_SERVER_CERT_FILE=${CERT_FILE}
    #  - "EBK_SERVER_CERT_KEY_FILE=${KEY_FILE}"
      - "EBK_DATABASE_TYPE=sqlite3"
      - "EBK_DATABASE_DB_PATH=${DB_PATH}"
      - "EBK_LOG_MODE=file"
      - "EBK_SECURITY_SECRET_KEY=${SECRET_KEY}"
      - "EBK_MAIL_ENABLE_SMTP=true"
      - "EBK_MAIL_SMTP_HOST=${SMTP_HOST}"
      - "EBK_MAIL_SMTP_USER=${SMTP_USER}"
      - "EBK_MAIL_SMTP_PASSWD: <REDACTED>}"
      - "EBK_MAIL_SMTP_SKIP_TLS_VERIFY=true"
      - "EBK_MAIL_FROM_ADDRESS=${SMTP_FROM_ADDRESS}"
      - "EBK_USER_ENABLE_REGISTER=false"
      - "EBK_USER_AVATAR_PROVIDER=gravatar"
      - "EBK_AUTH_ENABLE_OAUTH2_AUTH=true"
      - "EBK_AUTH_OAUTH2_PROVIDER=oidc"
      - "EBK_AUTH_OAUTH2_AUTO_REGISTER=true"
      - "EBK_AUTH_OAUTH2_CLIENT_ID: <REDACTED>}"
      - "EBK_AUTH_OAUTH2_CLIENT_SECRET: <REDACTED>}"
      - "EBK_AUTH_OIDC_PROVIDER_BASE_URL=${PROVIDER_URL}"
      - "EBK_AUTH_ENABLE_OIDC_DISPLAY_NAME=true"
      - "EBK_AUTH_OIDC_CUSTOM_DISPLAY_NAME=authentik"
      - "EBK_AUTH_ENABLE_INTERNAL_AUTH=false"
    volumes:
      - "${HOST_LOCALTIME}:/etc/localtime:ro"
      - "${HOST_SSL_CERTS}:/ezbookkeeping/storage/certs"
      - "${HOST_APP_STORAGE}:/ezbookkeeping/storage" # make sure the UID:GID is 1000:1000
      - "${HOST_APP_LOG}:/ezbookkeeping/log" # make sure the UID:GID is 1000:1000
networks: 
  proxy:
    external: true
```