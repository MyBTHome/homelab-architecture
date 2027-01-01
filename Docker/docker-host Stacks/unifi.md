# unifi

> 🔄 **Last Synced:** homelab-vm 03:16:19 CST via <a href="https://<service>.example.com" target="_blank" rel="noopener noreferrer">Ansible Semaphore</a> (**Sync Docs - Docker Compose**)

## 🐳 Stack Overview

| 📊 Status | 🖥️ Host Node | 🎛️ Orchestration | 📦 Services | 🌐 Networks |
| :---: | :---: | :---: | :---: | :---: |
| 📦 **Archived** | `docker-host` | <a href="https://<service>.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> / <a href="https://github.com" target="_blank" rel="noopener noreferrer">GitHub</a> | **1** | `mongo`, `proxy` |

> 🔐 **Environment Variables (`.env`):** Managed securely inside the <a href="https://<service>.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> management portal and backed up nightly via **Proxmox Backup Server (PBS)**.

---

## 🧩 Services & Containers

| 🏷️ Service Name | 📦 Container Name | 🖼️ Docker Image | 🌐 Networks | 💾 Host Volumes |
| :--- | :---: | :--- | :---: | :--- |
| **unifi** | `unifi` | `linuxserver/unifi-network-application:latest` | `mongo, proxy` | `${UNIFI_CONFIG_PATH}` |
---

## 📄 Compose Definition (`compose.yaml`)

```yaml
services:
  unifi:
    image: linuxserver/unifi-network-application:latest
    container_name: unifi
    environment:
      - PUID=${PUID_UNIFI}
      - PGID=${PGID_UNIFI}
      - TZ=${TIME_ZONE}
      - MONGO_USER=${UNIFI_MONGO_USER}
      - MONGO_PASS: <REDACTED>}
      - MONGO_HOST=${UNIFI_MONGO_HOST}
      - MONGO_PORT=${UNIFI_MONGO_PORT}
      - MONGO_DBNAME=${UNIFI_MONGO_DBNAME}
      - MONGO_AUTHSOURCE=${UNIFI_MONGO_AUTHSOURCE}
    volumes:
      - ${UNIFI_CONFIG_PATH}:/config
    ports:
      - "${UNIFI_PORT_HTTPS}"
      - "${UNIFI_PORT_INFORM}"
      - "${UNIFI_PORT_STUN}"
      - "${UNIFI_PORT_DISCOVERY}"
    networks:
      - mongo-net
      - proxy-net
    restart: unless-stopped

networks:
  mongo-net:
    external: true
  proxy-net:
    external: true
```