# tugtainer

> 🔄 **Last Synced:** 2026-12-24 03:16:21 CST via <a href="https://ansible.example.com" target="_blank" rel="noopener noreferrer">Ansible Semaphore</a> (**Sync Docs - Docker Compose**)

## 🐳 Stack Overview

| 📊 Status | 🖥️ Host Node | 🎛️ Orchestration | 📦 Services | 🌐 Networks |
| :---: | :---: | :---: | :---: | :---: |
| 📦 **Archived** | `117-apptainer` | <a href="https://arcane.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> / <a href="https://github.com/Homelab/Apptainer-Main-Apps/tree/main/tugtainer" target="_blank" rel="noopener noreferrer">GitHub</a> | **2** | `tugtainer`, `proxy` |

> 🔐 **Environment Variables (`.env`):** Managed securely inside the <a href="https://arcane.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> management portal and backed up nightly via **Proxmox Backup Server (PBS)**.

---

## 🧩 Services & Containers

| 🏷️ Service Name | 📦 Container Name | 🖼️ Docker Image | 🌐 Networks | 💾 Host Volumes |
| :--- | :---: | :--- | :---: | :--- |
| **socket-proxy** | `socket-proxy` | `linuxserver/socket-proxy:latest` | `tugtainer` | `/var/run/docker.sock` |
| **Tugtainer** | `tugtainer` | `quenary/tugtainer:1` | `tugtainer, proxy` | `tugtainer_data` |
---

## 📄 Compose Definition (`compose.yaml`)

```yaml
networks:
  tugtainer:
    driver: bridge
  proxy:
    external: true
volumes:
  tugtainer_data:
services:
  # Socket proxy is used by default,
  # but you can mount docker socket directly
  # and remove this service and DOCKER_HOST variable
  socket-proxy:
    image: linuxserver/socket-proxy:latest
    container_name: socket-proxy
    environment:
      CONTAINERS: 1
      EVENTS: 1
      IMAGES: 1
      INFO: 1
      LOG_LEVEL: warning
      PING: 1
      NETWORKS: 1
      POST: 1
      TZ: America/Chicago
      VERSION: 1
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
    restart: unless-stopped
    read_only: true
    tmpfs:
      - /run
    networks:
      - tugtainer
    labels:
      dev.quenary.tugtainer.protected: True
  Tugtainer:
    depends_on:
      - socket-proxy
    container_name: tugtainer
    image: quenary/tugtainer:1
    volumes:
      - tugtainer_data:/tugtainer
      # You can uncomment this to mount socket directly,
      # and remove socket-proxy service and DOCKER_HOST variable
      # - /var/run/docker.sock:/var/run/docker.sock:ro
    restart: unless-stopped
    environment:
      # The list of available variables is in env.example
      DOCKER_HOST: tcp://socket-proxy:2375
      AGENT_SECRET: <REDACTED>}
      OIDC_ENABLED: True
      OIDC_WELL_KNOWN_URL: ${OIDC_WELL_KNOWN_URL}
      OIDC_CLIENT_ID: <REDACTED>}
      OIDC_CLIENT_SECRET: <REDACTED>}
      OIDC_REDIRECT_URI: ${OIDC_REDIRECT_URI}
      OIDC_SCOPES: "openid profile email"
    networks:
      - tugtainer
      - proxy
    ports:
      - '9412:80'
    labels:
      dev.quenary.tugtainer.protected: True
```