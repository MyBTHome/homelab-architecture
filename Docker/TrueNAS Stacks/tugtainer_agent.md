# tugtainer_agent

> 🔄 **Last Synced:** 2026-12-26 03:16:22 CST via <a href="https://ansible.example.com" target="_blank" rel="noopener noreferrer">Ansible Semaphore</a> (**Sync Docs - Docker Compose**)

## 🐳 Stack Overview

| 📊 Status | 🖥️ Host Node | 🎛️ Orchestration | 📦 Services | 🌐 Networks |
| :---: | :---: | :---: | :---: | :---: |
| 📦 **Archived** | `119-truenas` | <a href="https://arcane.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> / <a href="https://github.com/Homelab/TrueNAS-Media/tree/main/tugtainer_agent" target="_blank" rel="noopener noreferrer">GitHub</a> | **2** | `tugtainer_agent` |

> 🔐 **Environment Variables (`.env`):** Managed securely inside the <a href="https://arcane.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> management portal and backed up nightly via **Proxmox Backup Server (PBS)**.

---

## 🧩 Services & Containers

| 🏷️ Service Name | 📦 Container Name | 🖼️ Docker Image | 🌐 Networks | 💾 Host Volumes |
| :--- | :---: | :--- | :---: | :--- |
| **socket-proxy** | `socket-proxy` | `linuxserver/socket-proxy:latest` | `tugtainer_agent` | `${HOST_DOCKER_SOCK_PATH}` |
| **agent** | `tugtainer-agent` | `quenary/tugtainer-agent:1` | `tugtainer_agent` | — |
---

## 📄 Compose Definition (`compose.yaml`)

```yaml
networks:
  tugtainer_agent:
    driver: bridge
    name: ${TUGTAINER_NETWORK_NAME}

services:
  socket-proxy:
    image: linuxserver/socket-proxy:latest
    container_name: socket-proxy
    environment:
      CONTAINERS: 1
      EVENTS: 1
      IMAGES: 1
      INFO: 1
      LOG_LEVEL: ${PROXY_LOG_LEVEL}
      PING: 1
      NETWORKS: 1
      POST: 1
      TZ: ${MY_TZ}
      VERSION: 1
    volumes:
      - ${HOST_DOCKER_SOCK_PATH}:/var/run/docker.sock:ro
    restart: unless-stopped
    read_only: true
    tmpfs:
      - /run
    networks:
      - tugtainer_agent
    labels:
      dev.quenary.tugtainer.protected: "true"

  agent:
    depends_on:
      - socket-proxy
    container_name: tugtainer-agent
    image: quenary/tugtainer-agent:1
    # volumes:
      # - ${HOST_DOCKER_SOCK_PATH}:/var/run/docker.sock:ro
    restart: unless-stopped
    environment:
      AGENT_SECRET: <REDACTED>}
      DOCKER_HOST: ${CONTAINER_DOCKER_HOST_PROXY}
    read_only: true
    tmpfs:
      - /run
    networks:
      - tugtainer_agent
    ports:
      - "${TUGTAINER_AGENT_PORT}"
    labels:
      dev.quenary.tugtainer.protected: "true"
```