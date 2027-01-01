# mailserver

> 🔄 **Last Synced:** homelab-vm 03:16:19 CST via <a href="https://<service>.example.com" target="_blank" rel="noopener noreferrer">Ansible Semaphore</a> (**Sync Docs - Docker Compose**)

## 🐳 Stack Overview

| 📊 Status | 🖥️ Host Node | 🎛️ Orchestration | 📦 Services | 🌐 Networks |
| :---: | :---: | :---: | :---: | :---: |
| 📦 **Archived** | `homelab-vm` | <a href="https://<service>.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> / <a href="https://github.com" target="_blank" rel="noopener noreferrer">GitHub</a> | **4** | `secure-mail-net` |

> 🔐 **Environment Variables (`.env`):** Managed securely inside the <a href="https://<service>.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> management portal and backed up nightly via **Proxmox Backup Server (PBS)**.

---

## 🧩 Services & Containers

| 🏷️ Service Name | 📦 Container Name | 🖼️ Docker Image | 🌐 Networks | 💾 Host Volumes |
| :--- | :---: | :--- | :---: | :--- |
| **mailserver** | `mailserver` | `ghcr.io/docker-mailserver/docker-mailserver:latest` | `secure-mail-net` | `${DMS_MAIL_DATA_DIR}`, `${DMS_MAIL_STATE_DIR}`, `${DMS_MAIL_LOGS_DIR}`, `${DMS_CONFIG_DIR}`, `${NPM_DATA_DIR}/letsencrypt` |
| **postgres** | `mail-postgres` | `postgres:16-alpine` | `secure-mail-net` | `${POSTGRES_DATA_DIR}` |
| **roundcube** | `roundcube-webmail` | `roundcube/roundcubemail:latest` | `secure-mail-net` | `${ROUNDCUBE_CONFIG_DIR}` |
| **npm** | `nginx-proxy-manager` | `jc21/nginx-proxy-manager:latest` | `secure-mail-net` | `${NPM_DATA_DIR}/data`, `${NPM_DATA_DIR}/letsencrypt` |
---

## 📄 Compose Definition (`compose.yaml`)

```yaml
services:
  # --- PURE DOCKER MAILSERVER CORE ---
  mailserver:
    image: ghcr.io/docker-mailserver/docker-mailserver:latest
    container_name: mailserver
    hostname: ${MAILSERVER_HOST}
    restart: unless-stopped
    ports:
      - "25:25"
      - "993:993" 
    volumes:
      - ${DMS_MAIL_DATA_DIR}:/var/mail/
      - ${DMS_MAIL_STATE_DIR}:/var/mail-state/
      - ${DMS_MAIL_LOGS_DIR}:/var/log/mail/
      - ${DMS_CONFIG_DIR}:/tmp/docker-mailserver/
      - ${NPM_DATA_DIR}/letsencrypt:/etc/letsencrypt:ro
    environment:
      - ENABLE_SPAMASSASSIN=1
      - ENABLE_CLAMAV=0
      - ENABLE_FAIL2BAN=1
      - ENABLE_SASLAUTHD=1
      - ONE_DIR=1
      - DMS_DEBUG=0
      - SSL_TYPE=manual
      - SSL_CERT_PATH=/etc/letsencrypt/live/npm-1/fullchain.pem
      - SSL_KEY_PATH=/etc/letsencrypt/live/npm-1/privkey.pem
      - RELAY_HOST=${DYNU_RELAY_HOST}
      - RELAY_PORT=${DYNU_RELAY_PORT}
      - RELAY_USER=${DYNU_RELAY_USER}
      - RELAY_PASSWORD: <REDACTED>}
    networks:
      secure-mail-net:
        aliases:
          - ${MAILSERVER_HOST}

  # --- POSTGRESQL DATABASE ---
  postgres-net:
    image: postgres:16-alpine
    container_name: mail-postgres
    restart: unless-stopped
    environment:
      - POSTGRES_DB=${ROUNDCUBE_DB_NAME}
      - POSTGRES_USER=${ROUNDCUBE_DB_USER}
      - POSTGRES_PASSWORD: <REDACTED>}
    volumes:
      - ${POSTGRES_DATA_DIR}:/var/lib/postgresql/data
    networks:
      - secure-mail-net

  # --- ROUNDCUBE WEBMAIL CLIENT ---
  roundcube:
    image: roundcube/roundcubemail:latest
    container_name: roundcube-webmail
    restart: unless-stopped
    ports:
      - "${ROUNDCUBE_WEB_PORT}:80"
    environment:
      - ROUNDCUBEMAIL_DEFAULT_HOST=ssl://${MAILSERVER_HOST}
      - ROUNDCUBEMAIL_DEFAULT_PORT=homelab-vm=ssl://${MAILSERVER_HOST}
      - ROUNDCUBEMAIL_SMTP_PORT=homelab-vm=pgsql
      - ROUNDCUBEMAIL_DB_HOST=postgres
      - ROUNDCUBEMAIL_DB_USER=${ROUNDCUBE_DB_USER}
      - ROUNDCUBEMAIL_DB_PASSWORD: <REDACTED>}
      - ROUNDCUBEMAIL_DB_NAME=${ROUNDCUBE_DB_NAME}      
      # --- AUTHENTIK OAUTH2 CONFIGURATIONS (ENV BOUND) ---
      - ROUNDCUBEMAIL_OAUTH_PROVIDER=${ROUNDCUBE_OAUTH_PROVIDER}
      - ROUNDCUBEMAIL_OAUTH_PROVIDER_NAME=${ROUNDCUBE_OAUTH_PROVIDER_NAME}
      - ROUNDCUBEMAIL_OAUTH_CLIENT_ID: <REDACTED>}
      - ROUNDCUBEMAIL_OAUTH_CLIENT_SECRET: <REDACTED>}
      - ROUNDCUBEMAIL_OAUTH_AUTH_URI=${ROUNDCUBE_OAUTH_AUTH_URI}
      - ROUNDCUBEMAIL_OAUTH_TOKEN_URI=${ROUNDCUBE_OAUTH_TOKEN_URI}
      - ROUNDCUBEMAIL_OAUTH_IDENTITY_URI=${ROUNDCUBE_OAUTH_IDENTITY_URI}
      - ROUNDCUBEMAIL_OAUTH_SCOPE=${ROUNDCUBE_OAUTH_SCOPE}
      - ROUNDCUBEMAIL_OAUTH_IDENTITY_FIELDS=${ROUNDCUBE_OAUTH_IDENTITY_FIELDS}
      - ROUNDCUBEMAIL_OAUTH_LOGIN_REDIRECT=${ROUNDCUBE_OAUTH_LOGIN_REDIRECT}
    volumes:
      - ${ROUNDCUBE_CONFIG_DIR}:/var/roundcube/config
    depends_on:
      - mailserver
      - postgres-net
    networks:
      - secure-mail-net
            
  npm:
    image: jc21/nginx-proxy-manager:latest
    container_name: nginx-proxy-manager
    restart: unless-stopped
    ports:
    #  - "80:80"   # Public HTTP
      - "443:443" # Public HTTPS
      - "81:81"   # NPM Admin Web UI Port
    volumes:
      - ${NPM_DATA_DIR}/data:/data
      - ${NPM_DATA_DIR}/letsencrypt:/etc/letsencrypt
    networks:
      - secure-mail-net

networks:
  secure-mail-net:
    driver: bridge
    name: mail-net
```