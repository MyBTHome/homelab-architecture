# synapse-admin

> 🔄 **Last Synced:** 2026-12-26 03:16:22 CST via <a href="https://ansible.example.com" target="_blank" rel="noopener noreferrer">Ansible Semaphore</a> (**Sync Docs - Docker Compose**)

## 🐳 Stack Overview

| 📊 Status | 🖥️ Host Node | 🎛️ Orchestration | 📦 Services | 🌐 Networks |
| :---: | :---: | :---: | :---: | :---: |
| 📦 **Archived** | `117-apptainer` | <a href="https://arcane.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> / <a href="https://github.com/Homelab/Apptainer-Main-Apps/tree/main/synapse-admin" target="_blank" rel="noopener noreferrer">GitHub</a> | **1** | `matrix_default` |

> 🔐 **Environment Variables (`.env`):** Managed securely inside the <a href="https://arcane.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> management portal and backed up nightly via **Proxmox Backup Server (PBS)**.

---

## 🧩 Services & Containers

| 🏷️ Service Name | 📦 Container Name | 🖼️ Docker Image | 🌐 Networks | 💾 Host Volumes |
| :--- | :---: | :--- | :---: | :--- |
| **synapse-admin** | `synapse-admin` | `awesometechnologies/synapse-admin:latest` | `matrix_default` | — |
---

## 📄 Compose Definition (`compose.yaml`)

```yaml
services:
  synapse-admin:
    container_name: synapse-admin
    hostname: ${SYNAPSE_ADMIN_HOSTNAME}
    image: awesometechnologies/synapse-admin:latest
    environment:
      REACT_APP_SERVER: ${SYNAPSE_ADMIN_TARGET_SERVER}
    build:
      context: https://github.com/Awesome-Technologies/synapse-admin.git
      args:
        - BUILDKIT_CONTEXT_KEEP_GIT_DIR=1
     #   - NODE_OPTIONS="--max_old_space_size=1024"
        - BASE_PATH="${SYNAPSE_ADMIN_BASE_PATH}"
    ports:
      - "${SYNAPSE_ADMIN_PORT_MAPPING}"
    restart: unless-stopped
    networks:
      - matrix_default

networks:
  matrix_default:
    external: true
```