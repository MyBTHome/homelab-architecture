# glances

> 🔄 **Last Synced:** 2026-12-22 03:16:22 CST via <a href="https://ansible.example.com" target="_blank" rel="noopener noreferrer">Ansible Semaphore</a> (**Sync Docs - Docker Compose**)

## 🐳 Stack Overview

| 📊 Status | 🖥️ Host Node | 🎛️ Orchestration | 📦 Services | 🌐 Networks |
| :---: | :---: | :---: | :---: | :---: |
| 📦 **Archived** | `117-apptainer` | <a href="https://arcane.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> / <a href="https://github.com/Homelab/Apptainer-Main-Apps/tree/main/glances" target="_blank" rel="noopener noreferrer">GitHub</a> | **1** | `default` |

> 🔐 **Environment Variables (`.env`):** Managed securely inside the <a href="https://arcane.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> management portal and backed up nightly via **Proxmox Backup Server (PBS)**.

---

## 🧩 Services & Containers

| 🏷️ Service Name | 📦 Container Name | 🖼️ Docker Image | 🌐 Networks | 💾 Host Volumes |
| :--- | :---: | :--- | :---: | :--- |
| **glances** | `glances` | `nicolargo/glances:3.4.0.3-full` | `default` | `/var/run/docker.sock`, `${MONITOR_DIR}` |
---

## 📄 Compose Definition (`compose.yaml`)

```yaml
services:
  # Service name: glances
  glances:
    # Name of the container
    container_name: glances

    # Docker image to use
    image: nicolargo/glances:3.4.0.3-full

    # Port mapping between host and container
#    ports:
#      - 7300:61208

    # Environment variables
    environment:
      - TZ=${TIME_ZONE} # Timezone
      - GLANCES_OPT=-w # Glances option to run as a web server

    # Use the host's PID namespace
    pid: host

    # Container restart policy
    restart: unless-stopped

    # Volumes to mount into the container
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro # Docker socket for monitoring
      - ${MONITOR_DIR}:/srv:ro
```