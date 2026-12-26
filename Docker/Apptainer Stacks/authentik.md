# authentik

> 🔄 **Last Synced:** 2026-12-26 03:16:22 CST via <a href="https://ansible.example.com" target="_blank" rel="noopener noreferrer">Ansible Semaphore</a> (**Sync Docs - Docker Compose**)

## 🐳 Stack Overview

| 📊 Status | 🖥️ Host Node | 🎛️ Orchestration | 📦 Services | 🌐 Networks |
| :---: | :---: | :---: | :---: | :---: |
| 🟢 **Running** | `117-apptainer` | <a href="https://arcane.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> / <a href="https://github.com/Homelab/Apptainer-Main-Apps/tree/main/authentik" target="_blank" rel="noopener noreferrer">GitHub</a> | **4** | `postgres`, `authentik`, `proxy` |

> 🔐 **Environment Variables (`.env`):** Managed securely inside the <a href="https://arcane.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> management portal and backed up nightly via **Proxmox Backup Server (PBS)**.

---

## 🧩 Services & Containers

| 🏷️ Service Name | 📦 Container Name | 🖼️ Docker Image | 🌐 Networks | 💾 Host Volumes |
| :--- | :---: | :--- | :---: | :--- |
| **server** | `auth_server` | `${AUTHENTIK_IMAGE:-ghcr.io/goauthentik/server}:${AUTHENTIK_TAG:-2026.8.1}` | `postgres, authentik, proxy` | `/srv/authentik/data`, `/srv/authentik/custom-templates` |
| **worker** | `auth_worker` | `${AUTHENTIK_IMAGE:-ghcr.io/goauthentik/server}:${AUTHENTIK_TAG:-2026.8.1}` | `postgres, authentik` | `/srv/authentik/data`, `/srv/authentik/certs`, `/srv/authentik/certs/ldap`, `/srv/authentik/custom-templates` |
| **authentik_ldap** | `auth_ldap` | `ghcr.io/goauthentik/ldap:${AUTHENTIK_TAG:-2026.8.1}` | `authentik` | — |
| **authentik_rac** | `auth_rac` | `ghcr.io/goauthentik/rac:${AUTHENTIK_TAG:-2026.8.1}` | `authentik` | — |
---

## 📄 Compose Definition (`compose.yaml`)

```yaml
services:
  server:
    image: ${AUTHENTIK_IMAGE:-ghcr.io/goauthentik/server}:${AUTHENTIK_TAG:-2026.8.1}
    container_name: auth_server
    command: server
    ports:
      - ${COMPOSE_PORT_HTTP}
    restart: unless-stopped
    shm_size: 512mb
    env_file:
      - .env
    environment:
      AUTHENTIK_POSTGRESQL__HOST: ${PG_HOST}
      AUTHENTIK_POSTGRESQL__NAME: ${PG_DB:-authentik}
      AUTHENTIK_POSTGRESQL__USER: ${PG_USER:-authentik}
      AUTHENTIK_POSTGRESQL__PASSWORD: <REDACTED>}
      AUTHENTIK_SECRET_KEY: ${AUTHENTIK_SECRET_KEY}
      AUTHENTIK_OUTPOSTS__BOOTSTRAP_TOKEN: <REDACTED>}
      AUTHENTIK_OUTPOSTS__CONTAINER_IMAGE_BASE: ghcr.io/goauthentik/%(type)s:%(version)s
    volumes:
      - /srv/authentik/data:/data
      - /srv/authentik/custom-templates:/templates
    networks:
      - postgres
      - authentik
      - proxy

  worker:
    image: ${AUTHENTIK_IMAGE:-ghcr.io/goauthentik/server}:${AUTHENTIK_TAG:-2026.8.1}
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
      AUTHENTIK_POSTGRESQL__NAME: ${PG_DB:-authentik}
      AUTHENTIK_POSTGRESQL__USER: ${PG_USER:-authentik}
      AUTHENTIK_POSTGRESQL__PASSWORD: <REDACTED>}
      AUTHENTIK_SECRET_KEY: ${AUTHENTIK_SECRET_KEY}
      AUTHENTIK_STORAGE__REPORTS__PATH: /data/media
      AUTHENTIK_OUTPOSTS__BOOTSTRAP_TOKEN: <REDACTED>}
      AUTHENTIK_OUTPOSTS__CONTAINER_IMAGE_BASE: ghcr.io/goauthentik/%(type)s:%(version)s
    volumes:
      - /srv/authentik/data:/data
      - /srv/authentik/certs:/certs
      - /srv/authentik/certs/ldap:/certs/ldap
      - /srv/authentik/custom-templates:/templates
#      - /var/run/docker.sock:/var/run/docker.sock
    networks:
      - postgres
      - authentik
      
  authentik_ldap:
    image: ghcr.io/goauthentik/ldap:${AUTHENTIK_TAG:-2026.8.1}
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
    image: ghcr.io/goauthentik/rac:${AUTHENTIK_TAG:-2026.8.1}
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
  postgres:
    external: true
  authentik:
    external: true
  proxy:
    external: true
```