# mongodb

> 🔄 **Last Synced:** homelab-vm 03:16:17 CST via <a href="https://<service>.example.com" target="_blank" rel="noopener noreferrer">Ansible Semaphore</a> (**Sync Docs - Docker Compose**)

## 🐳 Stack Overview

| 📊 Status | 🖥️ Host Node | 🎛️ Orchestration | 📦 Services | 🌐 Networks |
| :---: | :---: | :---: | :---: | :---: |
| 🟢 **Running** | `docker-host` | <a href="https://<service>.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> / <a href="https://github.com" target="_blank" rel="noopener noreferrer">GitHub</a> | **1** | `mongo` |

> 🔐 **Environment Variables (`.env`):** Managed securely inside the <a href="https://<service>.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> management portal and backed up nightly via **Proxmox Backup Server (PBS)**.

---

## 🧩 Services & Containers

| 🏷️ Service Name | 📦 Container Name | 🖼️ Docker Image | 🌐 Networks | 💾 Host Volumes |
| :--- | :---: | :--- | :---: | :--- |
| **mongodb** | `mongo-host` | `mongo:8.0` | `mongo` | `${MONGO_DATA_DIR}`, `${MONGO_CONFIG_DIR}`, `${MONGO_INIT_SCRIPT_PATH}`, `${MONGO_KEYFILE_PATH}` |
---

## 📄 Compose Definition (`compose.yaml`)

```yaml
services:
  mongodb:
    image: mongo:8.0
    container_name: mongo-host
    command: [ mongod , --replSet , rs01 , --bind_ip_all , --keyFile , /etc/mongo-keyfile ]
    # ports:
    #   - 27017:27017
    volumes:
      - ${MONGO_DATA_DIR}:/data/db
      - ${MONGO_CONFIG_DIR}:/data/configdb
      - ${MONGO_INIT_SCRIPT_PATH}:/docker-entrypoint-initdb.d/init-mongo.js:ro
      - ${MONGO_KEYFILE_PATH}:/etc/mongo-keyfile:ro
    labels:
      - com.centurylinklabs.watchtower.enable=false
    environment:
      - MONGO_INITDB_ROOT_USERNAME=root
      - MONGO_INITDB_ROOT_PASSWORD: <REDACTED>}
    networks:
      - mongo-net
    restart: unless-stopped

networks:
  mongo-net:
    name: mongo
    driver: bridge
```