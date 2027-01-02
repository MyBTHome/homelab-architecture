# authentik

> 🔄 **Last Synced:** homelab-vm 03:16:17 CST via <a href="https://<service>.example.com" target="_blank" rel="noopener noreferrer">Ansible Semaphore</a> (**Sync Docs - Docker Compose**)

## 🐳 Stack Overview

| 📊 Status | 🖥️ Host Node | 🎛️ Orchestration | 📦 Services | 🌐 Networks |
| :---: | :---: | :---: | :---: | :---: |
| 🟢 **Running** | `docker-host` | <a href="https://<service>.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> / <a href="https://github.com" target="_blank" rel="noopener noreferrer">GitHub</a> | **4** | `postgres`, `authentik`, `proxy` |

> 🔐 **Environment Variables (`.env`):** Managed securely inside the <a href="https://<service>.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> management portal and backed up nightly via **Proxmox Backup Server (PBS)**.

---

## 🧩 Services & Containers

| 🏷️ Service Name | 📦 Container Name | 🖼️ Docker Image | 🌐 Networks | 💾 Host Volumes |
| :--- | :---: | :--- | :---: | :--- |
| **server** | `auth_server` | `${AUTHENTIK_IMAGE:-ghcr.io/goauthentik/server}:${AUTHENTIK_TAG:-2026.8.1}` | `postgres, authentik, proxy` | `${AUTHENTIK_DATA_DIR}`, `${AUTHENTIK_TEMPLATES_DIR}` |
| **worker** | `auth_worker` | `${AUTHENTIK_IMAGE:-ghcr.io/goauthentik/server}:${AUTHENTIK_TAG}` | `postgres, authentik` | `${AUTHENTIK_DATA_DIR}`, `${AUTHENTIK_CERTS_DIR}`, `${AUTHENTIK_TEMPLATES_DIR}` |
| **authentik_ldap** | `auth_ldap` | `ghcr.io/goauthentik/ldap:${AUTHENTIK_TAG}` | `authentik` | — |
| **authentik_rac** | `auth_rac` | `ghcr.io/goauthentik/rac:${AUTHENTIK_TAG}` | `authentik` | — |
---

## 📄 Compose Definition (`compose.yaml`)

```yaml
services:
  server:
    image: ${AUTHENTIK_IMAGE:-ghcr.io/goauthentik/server}:${AUTHENTIK_TAG:-2026.8.1}
    container_name: auth_server
    command: server
#    ports:
#      - ${COMPOSE_PORT_HTTP}
    restart: unless-stopped
    shm_size: 512mb
    env_file:
      - .env
    environment:
      AUTHENTIK_POSTGRESQL__HOST: ${PG_HOST}
      AUTHENTIK_POSTGRESQL__NAME: ${AUTHENTIK_PG_DB}
      AUTHENTIK_POSTGRESQL__USER: ${AUTHENTIK_PG_USER}
      AUTHENTIK_POSTGRESQL__PASSWORD: <REDACTED>}
      AUTHENTIK_EMAIL__HOST: ${GLOBAL_EMAIL_HOST}
      AUTHENTIK_EMAIL__PORT: ${GLOBAL_EMAIL_PORT}
      AUTHENTIK_EMAIL__USERNAME: ${GLOBAL_EMAIL_USERNAME}
      AUTHENTIK_EMAIL__PASSWORD: <REDACTED>}
      AUTHENTIK_EMAIL__FROM: ${GLOBAL_EMAIL_FROM}
      AUTHENTIK_SECRET_KEY: ${AUTHENTIK_SECRET_KEY}
      AUTHENTIK_OUTPOSTS__BOOTSTRAP_TOKEN: <REDACTED>}
      AUTHENTIK_OUTPOSTS__CONTAINER_IMAGE_BASE: ghcr.io/goauthentik/%(type)s:%(version)s
    volumes:
      - ${AUTHENTIK_DATA_DIR}:/data
      - ${AUTHENTIK_TEMPLATES_DIR}:/templates
    networks:
      - postgres-net
      - authentik
      - proxy-net

  worker:
    image: ${AUTHENTIK_IMAGE:-ghcr.io/goauthentik/server}:${AUTHENTIK_TAG}
    container_name: auth_worker
    command: worker
    restart: unless-stopped
    shm_size: 512mb
    user: root
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"
    env_file:
      - .env
    environment:
      AUTHENTIK_POSTGRESQL__HOST: ${PG_HOST}
      AUTHENTIK_POSTGRESQL__NAME: ${AUTHENTIK_PG_DB}
      AUTHENTIK_POSTGRESQL__USER: ${AUTHENTIK_PG_USER}
      AUTHENTIK_POSTGRESQL__PASSWORD: <REDACTED>}
      AUTHENTIK_EMAIL__HOST: ${GLOBAL_EMAIL_HOST}
      AUTHENTIK_EMAIL__PORT: ${GLOBAL_EMAIL_PORT}
      AUTHENTIK_EMAIL__USERNAME: ${GLOBAL_EMAIL_USERNAME}
      AUTHENTIK_EMAIL__PASSWORD: <REDACTED>}
      AUTHENTIK_EMAIL__FROM: ${GLOBAL_EMAIL_FROM}
      AUTHENTIK_SECRET_KEY: ${AUTHENTIK_SECRET_KEY}
      AUTHENTIK_STORAGE__REPORTS__PATH: /data/media
      AUTHENTIK_OUTPOSTS__BOOTSTRAP_TOKEN: <REDACTED>}
      AUTHENTIK_OUTPOSTS__CONTAINER_IMAGE_BASE: ghcr.io/goauthentik/%(type)s:%(version)s
    volumes:
      - ${AUTHENTIK_DATA_DIR}:/data
      - ${AUTHENTIK_CERTS_DIR}:/certs
      - ${AUTHENTIK_TEMPLATES_DIR}:/templates
#      - /var/run/docker.sock:/var/run/docker.sock
    networks:
      - postgres-net
      - authentik
      
  authentik_ldap:
    image: ghcr.io/goauthentik/ldap:${AUTHENTIK_TAG}
    container_name: auth_ldap
    restart: unless-stopped
    ports:
      - "389:3389"
      - "636:6636"
    environment:
      AUTHENTIK_HOST: ${AUTHENTIK_DOMAIN}
      AUTHENTIK_INSECURE: "false"
      AUTHENTIK_TOKEN: <REDACTED>}
    networks:
      - authentik

  authentik_rac:
    image: ghcr.io/goauthentik/rac:${AUTHENTIK_TAG}
    container_name: auth_rac
    restart: unless-stopped
    ports:
      - "3389:3389"
    environment:
      AUTHENTIK_HOST: ${AUTHENTIK_DOMAIN}
      AUTHENTIK_INSECURE: "false"
      AUTHENTIK_TOKEN: <REDACTED>}
    networks:
      - authentik

networks:
  postgres-net:
    external: true
  authentik:
    external: true
  proxy-net:
    external: true
```