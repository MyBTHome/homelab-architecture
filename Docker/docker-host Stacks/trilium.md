# trilium

> 🔄 **Last Synced:** homelab-vm 03:16:19 CST via <a href="https://<service>.example.com" target="_blank" rel="noopener noreferrer">Ansible Semaphore</a> (**Sync Docs - Docker Compose**)

## 🐳 Stack Overview

| 📊 Status | 🖥️ Host Node | 🎛️ Orchestration | 📦 Services | 🌐 Networks |
| :---: | :---: | :---: | :---: | :---: |
| 🟢 **Running** | `docker-host` | <a href="https://<service>.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> / <a href="https://github.com" target="_blank" rel="noopener noreferrer">GitHub</a> | **1** | `proxy` |

> 🔐 **Environment Variables (`.env`):** Managed securely inside the <a href="https://<service>.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> management portal and backed up nightly via **Proxmox Backup Server (PBS)**.

---

## 🧩 Services & Containers

| 🏷️ Service Name | 📦 Container Name | 🖼️ Docker Image | 🌐 Networks | 💾 Host Volumes |
| :--- | :---: | :--- | :---: | :--- |
| **trilium** | `trilium` | `triliumnext/notes:stable` | `proxy` | `${HOST_TRILIUM_DATA}`, `${HOST_TIMEZONE}`, `${HOST_LOCALTIME}` |
---

## 📄 Compose Definition (`compose.yaml`)

```yaml
# Running `docker-compose up` will create/use the "trilium-data" directory in the user home
# Run `TRILIUM_DATA_DIR=/path/of/your/choice docker-compose up` to set a different directory
# To run in the background, use `docker-compose up -d`
services:
  trilium:
    # Optionally, replace `latest` with a version tag like `v0.90.3`
    # Using `latest` may cause unintended updates to the container
    image: triliumnext/notes:stable
    container_name: trilium
    # Restart the container unless it was stopped by the user
    restart: unless-stopped
    networks:
      - proxy-net
    environment:
      - TRILIUM_DATA_DIR=${TRILIUM_DATA_DIR}
#    ports:
#      - '8083:8080'
    volumes:
       - "${HOST_TRILIUM_DATA}:/home/node/trilium-data"
       # - "${HOST_DOMAIN_SSL}:/home/node/trilium-data/certs"
       # - "${HOST_LETSENCRYPT_PRIVKEY}:/home/node/trilium-data/certs/privkey.pem"
       - "${HOST_TIMEZONE}:/etc/timezone:ro"
       - "${HOST_LOCALTIME}:/etc/localtime:ro"


networks:
  proxy-net:
    external: true
```