# mongodb

> 🔄 **Last Synced:** 2026-12-23 03:16:23 CST via <a href="https://ansible.example.com" target="_blank" rel="noopener noreferrer">Ansible Semaphore</a> (**Sync Docs - Docker Compose**)

## 🐳 Stack Overview

| 📊 Status | 🖥️ Host Node | 🎛️ Orchestration | 📦 Services | 🌐 Networks |
| :---: | :---: | :---: | :---: | :---: |
| 🟢 **Running** | `117-apptainer` | <a href="https://arcane.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> / <a href="https://github.com/Homelab/Apptainer-Main-Apps/tree/main/mongodb" target="_blank" rel="noopener noreferrer">GitHub</a> | **1** | `mongo` |

> 🔐 **Environment Variables (`.env`):** Managed securely inside the <a href="https://arcane.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> management portal and backed up nightly via **Proxmox Backup Server (PBS)**.

---

## 🧩 Services & Containers

| 🏷️ Service Name | 📦 Container Name | 🖼️ Docker Image | 🌐 Networks | 💾 Host Volumes |
| :--- | :---: | :--- | :---: | :--- |
| **mongodb** | `db-mongo` | `mongo:8.0` | `mongo` | `mongo_data`, `${MONGO_INIT_SCRIPT_PATH}`, `mongo_config`, `${MONGO_KEYFILE_PATH}` |
---

## 📄 Compose Definition (`compose.yaml`)

```yaml
services:
  mongodb:
    image: mongo:8.0
    container_name: db-mongo
    command: [ mongod , --replSet , rs01 , --bind_ip_all , --keyFile , /etc/mongo-keyfile ]
    # ports:
    #   - 27017:27017
    volumes:
      - mongo_data:/data/db
      - ${MONGO_INIT_SCRIPT_PATH}:/docker-entrypoint-initdb.d/init-mongo.js:ro
      - mongo_config:/data/configdb
      - ${MONGO_KEYFILE_PATH}:/etc/mongo-keyfile:ro
    labels:
      - com.centurylinklabs.watchtower.enable=false
    environment:
      - MONGO_INITDB_ROOT_USERNAME=root
      - MONGO_INITDB_ROOT_PASSWORD_FILE=/run/secrets/mongo_root_pass
    networks:
      - mongo
    secrets:
      - mongo_root_pass
    restart: unless-stopped

networks:
  mongo:
    name: mongo
    driver: bridge

volumes:
  mongo_data:
    external: true
  mongo_config:
    external: true

secrets:
  mongo_root_pass: <REDACTED> ${MONGO_PASSWORD_FILE_PATH}
```