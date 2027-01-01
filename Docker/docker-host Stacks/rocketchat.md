# rocketchat

> 🔄 **Last Synced:** homelab-vm 03:16:19 CST via <a href="https://<service>.example.com" target="_blank" rel="noopener noreferrer">Ansible Semaphore</a> (**Sync Docs - Docker Compose**)

## 🐳 Stack Overview

| 📊 Status | 🖥️ Host Node | 🎛️ Orchestration | 📦 Services | 🌐 Networks |
| :---: | :---: | :---: | :---: | :---: |
| 🟢 **Running** | `docker-host` | <a href="https://<service>.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> / <a href="https://github.com" target="_blank" rel="noopener noreferrer">GitHub</a> | **1** | `proxy`, `mongo` |

> 🔐 **Environment Variables (`.env`):** Managed securely inside the <a href="https://<service>.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> management portal and backed up nightly via **Proxmox Backup Server (PBS)**.

---

## 🧩 Services & Containers

| 🏷️ Service Name | 📦 Container Name | 🖼️ Docker Image | 🌐 Networks | 💾 Host Volumes |
| :--- | :---: | :--- | :---: | :--- |
| **rocketchat** | `rocket` | `${IMAGE:-registry.rocket.chat/rocketchat/rocket.chat}:${ROCKETCHAT_RELEASE}` | `proxy, mongo` | `${UPLOADS_DIRECTORY}` |
---

## 📄 Compose Definition (`compose.yaml`)

```yaml
services:
  rocketchat:
    container_name: rocket
    image: ${IMAGE:-registry.rocket.chat/rocketchat/rocket.chat}:${ROCKETCHAT_RELEASE}
    restart: always
    environment:
      MONGO_URL: ${ROCKETCHAT_MONGO_URL}
      ROOT_URL: ${ROOT_URL:-http://localhost:3000}
      PORT: ${PORT:-3000}
      DEPLOY_METHOD: docker
      DEPLOY_PLATFORM: ${DEPLOY_PLATFORM:-}
      INITIAL_USER: "y"
      ADMIN_USERNAME: ${ROCKETCHAT_ADMIN_USERNAME}
      ADMIN_NAME: ${ROCKETCHAT_ADMIN_NAME}
      ADMIN_EMAIL: ${ROCKETCHAT_ADMIN_EMAIL}
      ADMIN_PASS: <REDACTED>}
      MAIL_URL: "smtp://${GLOBAL_EMAIL_USERNAME}:${GLOBAL_EMAIL_PASSWORD}@${GLOBAL_EMAIL_HOST}:${GLOBAL_EMAIL_PORT}"
    networks:
      - proxy-net
      - mongo-net
    volumes:
      - ${UPLOADS_DIRECTORY}:/app/uploads

networks:
  proxy-net:
    external: true
  mongo-net:
    external: true
```