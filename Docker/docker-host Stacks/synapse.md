# synapse

> 🔄 **Last Synced:** homelab-vm 03:16:17 CST via <a href="https://<service>.example.com" target="_blank" rel="noopener noreferrer">Ansible Semaphore</a> (**Sync Docs - Docker Compose**)

## 🐳 Stack Overview

| 📊 Status | 🖥️ Host Node | 🎛️ Orchestration | 📦 Services | 🌐 Networks |
| :---: | :---: | :---: | :---: | :---: |
| 📦 **Archived** | `docker-host` | <a href="https://<service>.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> / <a href="https://github.com" target="_blank" rel="noopener noreferrer">GitHub</a> | **2** | `postgres`, `proxy` |

> 🔐 **Environment Variables (`.env`):** Managed securely inside the <a href="https://<service>.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> management portal and backed up nightly via **Proxmox Backup Server (PBS)**.

---

## 🧩 Services & Containers

| 🏷️ Service Name | 📦 Container Name | 🖼️ Docker Image | 🌐 Networks | 💾 Host Volumes |
| :--- | :---: | :--- | :---: | :--- |
| **synapse** | `matrix-synapse` | `matrixdotorg/synapse:latest` | `postgres, proxy` | `${SYNAPSE_DATA_PATH}` |
| **element** | `matrix-element` | `vectorim/element-web:latest` | `proxy` | `${ELEMENT_CONFIG_PATH}` |
---

## 📄 Compose Definition (`compose.yaml`)

```yaml
services:
  synapse:
    image: matrixdotorg/synapse:latest
    container_name: matrix-synapse
    restart: unless-stopped
    environment:
      SYNAPSE_SERVER_NAME: "${SYNAPSE_SERVER_NAME}"
      SYNAPSE_REPORT_STATS: "yes"
    volumes:
      - ${SYNAPSE_DATA_PATH}:/data
    networks:
      - postgres-net
      - proxy-net

  element:
    image: vectorim/element-web:latest
    container_name: matrix-element
    restart: unless-stopped
    volumes:
      - ${ELEMENT_CONFIG_PATH}:/app/config.json # Optional: For custom configuration
    networks:
      - proxy-net

networks:
  postgres-net:
    external: true
  proxy-net:
    external: true
```