# guacamole

> 🔄 **Last Synced:** 2026-12-21 03:16:21 CST via <a href="https://ansible.example.com" target="_blank" rel="noopener noreferrer">Ansible Semaphore</a> (**Sync Docs - Docker Compose**)

## 🐳 Stack Overview

| 📊 Status | 🖥️ Host Node | 🎛️ Orchestration | 📦 Services | 🌐 Networks |
| :---: | :---: | :---: | :---: | :---: |
| 🟢 **Running** | `117-apptainer` | <a href="https://arcane.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> / <a href="https://github.com/Homelab/Apptainer-Main-Apps/tree/main/guacamole" target="_blank" rel="noopener noreferrer">GitHub</a> | **2** | `guac`, `postgres`, `proxy` |

> 🔐 **Environment Variables (`.env`):** Managed securely inside the <a href="https://arcane.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> management portal and backed up nightly via **Proxmox Backup Server (PBS)**.

---

## 🧩 Services & Containers

| 🏷️ Service Name | 📦 Container Name | 🖼️ Docker Image | 🌐 Networks | 💾 Host Volumes |
| :--- | :---: | :--- | :---: | :--- |
| **guacd** | `guac_d` | `guacamole/guacd` | `guac` | `${GUAC_STORAGE_DIR}/drive`, `${GUAC_STORAGE_DIR}/record`, `${GUAC_STORAGE_DIR}/keys` |
| **guacamole** | `guac_main` | `guacamole/guacamole` | `guac, postgres, proxy` | `${GUAC_STORAGE_DIR}/data/config`, `/etc/localtime`, `${GUAC_STORAGE_DIR}/guacamole` |
---

## 📄 Compose Definition (`compose.yaml`)

```yaml
networks:
  guac:
    name: guac
    driver: bridge
    driver_opts:
      com.docker.network.driver.mtu: "1400"
  postgres:
    external: true
  proxy:
    external: true

services:
  guacd:
    container_name: guac_d
    image: guacamole/guacd
    networks:
      guac:
    restart: unless-stopped
    volumes:
    - ${GUAC_STORAGE_DIR}/drive:/drive:rw
    - ${GUAC_STORAGE_DIR}/record:/record:rw
    - ${GUAC_STORAGE_DIR}/keys:/etc/guacamole/keys

  guacamole:
    container_name: guac_main
    depends_on:
    - guacd
    volumes:
    - ${GUAC_STORAGE_DIR}/data/config:/opt/local
    - /etc/localtime:/etc/localtime:ro
    - ${GUAC_STORAGE_DIR}/guacamole:/opt/guacamole/config
    environment:
      GUACD_HOSTNAME: guacd
      EXTENSIONS: auth_sso_openid
      ENABLE_ENVIRONMENT_PROPERTIES: true
      GUACAMOLE_HOME: /opt/guacamole/config
      API_SESSION_TIMEOUT: 60
      POSTGRESQL_DATABASE: ${POSTGRESQL_DATABASE}
      POSTGRESQL_PASSWORD: <REDACTED>}
      POSTGRESQL_USERNAME: ${POSTGRESQL_USERNAME}
      POSTGRESQL_HOSTNAME: postgres
#      POSTGRESQL_PORT: 5432
      PSTGRES_AUTO_CREATE_ACCOUNTS: true
      TZ: America/Chicago
#      TOTP_ENABLED: true
      OPENID_AUTHORIZATION_ENDPOINT: ${OPENID_AUTHORIZATION_ENDPOINT}
      OPENID_JWKS_ENDPOINT: ${OPENID_JWKS_ENDPOINT}
      OPENID_ISSUER: ${OPENID_ISSUER}
      OPENID_CLIENT_ID: <REDACTED>}
      OPENID_REDIRECT_URI: ${OPENID_REDIRECT_URI}
      OPENID_USERNAME_CLAIM_TYPE: preferred_username
      OPENID_GROUPS_CLAIM_TYPE: groups
      OPENID_SCOPE: openid email profile
      EXTENSION_PRIORITY: 'openid'
      WEBAPP_CONTEXT: ROOT
    image: guacamole/guacamole
    links:
    - guacd
    networks:
      guac:
      postgres:
      proxy:
#    ports:
## enable next line if not using nginx
#    - 8085:8080/tcp # Guacamole is on :8080/guacamole, not /.
## enable next line when using nginx
#    - 8080/tcp
    restart: unless-stopped

########### optional ##############
  # nginx
#  nginx:
#   container_name: guac_nginx
#   restart: always
#   image: nginx
#   volumes:
#   - ./nginx/templates:/etc/nginx/templates:ro
#   - /etc/ssl/Homelab:/etc/nginx/ssl:ro
#   - /etc/ssl/Homelab/key.pem:/etc/nginx/ssl/key.pem:ro
#   ports:
#   - 44303:443
#   links:
#   - guacamole
#   networks:
#     guacnetwork_compose:
#####################################################################################
```