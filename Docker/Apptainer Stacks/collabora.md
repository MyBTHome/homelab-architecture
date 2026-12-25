# collabora

> 🔄 **Last Synced:** 2026-12-25 03:16:26 CST via <a href="https://ansible.example.com" target="_blank" rel="noopener noreferrer">Ansible Semaphore</a> (**Sync Docs - Docker Compose**)

## 🐳 Stack Overview

| 📊 Status | 🖥️ Host Node | 🎛️ Orchestration | 📦 Services | 🌐 Networks |
| :---: | :---: | :---: | :---: | :---: |
| 📦 **Archived** | `117-apptainer` | <a href="https://arcane.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> / <a href="https://github.com/Homelab/Apptainer-Main-Apps/tree/main/collabora" target="_blank" rel="noopener noreferrer">GitHub</a> | **1** | `proxy` |

> 🔐 **Environment Variables (`.env`):** Managed securely inside the <a href="https://arcane.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> management portal and backed up nightly via **Proxmox Backup Server (PBS)**.

---

## 🧩 Services & Containers

| 🏷️ Service Name | 📦 Container Name | 🖼️ Docker Image | 🌐 Networks | 💾 Host Volumes |
| :--- | :---: | :--- | :---: | :--- |
| **collabora** | `collabora` | `collabora/code:latest` | `proxy` | — |
---

## 📄 Compose Definition (`compose.yaml`)

```yaml
services:
  collabora:
    image: collabora/code:latest
    container_name: collabora
    networks:
      - proxy
    cap_add:
      - MKNOD
      - SYS_CHROOT
      - FOWNER
#    ports:
#      - 9980:9980
    environment:
      - domain=${DOMAIN}
      - username=${USERNAME}
      - password: <REDACTED>}
      # Assumed variable name for password from file path
      #- password_file=/run/secrets/collab_password 
      - extra_params=--o:ssl.enable=true
#    volumes:
#      - ${COLLABORA_DIR}/coolwsd-config:/etc/collwsd
#      - ${COLLABORA_DIR}/coolwsd-logs:/var/log/coolwsd
#      - ${COLLABORA_DIR}/coolwsd-share:/usr/share/coolwsd
#      - ${COLLABORA_DIR}/cool-systemplate:/opt/cool/systemplate
    restart: unless-stopped
    #secrets:
     # - collab_password

#secrets:
 # collab_password:
  #  file: /srv/docker_secrets/collabora.txt

networks:
  proxy:
    external: true
```