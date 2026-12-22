# rocketchat

> 🔄 **Last Synced:** 2026-12-21 03:16:21 CST via <a href="https://ansible.example.com" target="_blank" rel="noopener noreferrer">Ansible Semaphore</a> (**Sync Docs - Docker Compose**)

## 🐳 Stack Overview

| 📊 Status | 🖥️ Host Node | 🎛️ Orchestration | 📦 Services | 🌐 Networks |
| :---: | :---: | :---: | :---: | :---: |
| 🟢 **Running** | `117-apptainer` | <a href="https://arcane.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> / <a href="https://github.com/Homelab/Apptainer-Main-Apps/tree/main/rocketchat" target="_blank" rel="noopener noreferrer">GitHub</a> | **1** | `proxy`, `mongo` |

> 🔐 **Environment Variables (`.env`):** Managed securely inside the <a href="https://arcane.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> management portal and backed up nightly via **Proxmox Backup Server (PBS)**.

---

## 🧩 Services & Containers

| 🏷️ Service Name | 📦 Container Name | 🖼️ Docker Image | 🌐 Networks | 💾 Host Volumes |
| :--- | :---: | :--- | :---: | :--- |
| **rocketchat** | `rocket` | `${IMAGE:-registry.rocket.chat/rocketchat/rocket.chat}:${RELEASE:-latest}` | `proxy, mongo` | `${UPLOADS_DIRECTORY}` |
---

## 📄 Compose Definition (`compose.yaml`)

```yaml
services:
  rocketchat:
    container_name: rocket
    image: ${IMAGE:-registry.rocket.chat/rocketchat/rocket.chat}:${RELEASE:-latest}
    restart: always
    labels:
      traefik.enable: "true"
      traefik.http.routers.rocketchat.rule: Host(`${DOMAIN:-}`)
      traefik.http.routers.rocketchat.tls: "true"
      traefik.http.routers.rocketchat.entrypoints: https
      traefik.http.routers.rocketchat.tls.certresolver: le
    environment:
      MONGO_URL: ${MONGO_URL}
      ROOT_URL: ${ROOT_URL:-http://localhost:3000}
      PORT: ${PORT:-3000}
      DEPLOY_METHOD: docker
      DEPLOY_PLATFORM: ${DEPLOY_PLATFORM:-}
      REG_TOKEN: <REDACTED>}
      INITIAL_USER: "y"
      ADMIN_USERNAME: admin
      ADMIN_NAME: ${ADMIN_NAME}
      ADMIN_EMAIL: ${ADMIN_EMAIL}
      ADMIN_PASS: <REDACTED>}
#      MAIL_URL: ${MAIL_URL}
 #   depends_on:
 #     - mongodb
#    expose:
#      - ${PORT:-3000}
#    ports:
#      - "${BIND_IP:-0.0.0.0}:${HOST_PORT:-3000}:${PORT:-3000}"
    networks:
      - proxy
      - mongo
    volumes:
      - ${UPLOADS_DIRECTORY}:/app/uploads
      
networks:
  proxy:
    external: true
  mongo:
    external: true
```