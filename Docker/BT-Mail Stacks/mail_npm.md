# mail_npm

> 🔄 **Last Synced:** 2026-12-22 03:16:22 CST via <a href="https://ansible.example.com" target="_blank" rel="noopener noreferrer">Ansible Semaphore</a> (**Sync Docs - Docker Compose**)

## 🐳 Stack Overview

| 📊 Status | 🖥️ Host Node | 🎛️ Orchestration | 📦 Services | 🌐 Networks |
| :---: | :---: | :---: | :---: | :---: |
| 🟢 **Running** | `108-mail-server` | <a href="https://arcane.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> / <a href="https://github.com/Homelab/BT-Mail/tree/main/mail_npm" target="_blank" rel="noopener noreferrer">GitHub</a> | **2** | `npm_network` |

> 🔐 **Environment Variables (`.env`):** Managed securely inside the <a href="https://arcane.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> management portal and backed up nightly via **Proxmox Backup Server (PBS)**.

---

## 🧩 Services & Containers

| 🏷️ Service Name | 📦 Container Name | 🖼️ Docker Image | 🌐 Networks | 💾 Host Volumes |
| :--- | :---: | :--- | :---: | :--- |
| **MailNPM** | `nginx-proxy-manager` | `docker.io/zoeyvid/npmplus:latest` | `npm_network` | `${NPM_DATA_DIR}` |
| **crowdsec-agent** | `crowdsec-agent` | `docker.io/crowdsecurity/crowdsec:latest` | `npm_network` | `${CROWDSEC_CONF_DIR}`, `${CROWDSEC_DATA_DIR}`, `${NPM_DATA_DIR}/nginx/logs` |
---

## 📄 Compose Definition (`compose.yaml`)

```yaml
services:
  MailNPM:
    image: docker.io/zoeyvid/npmplus:latest
    container_name: nginx-proxy-manager
    restart: unless-stopped
    ports:
#      - '80:80'
      - '443:443/tcp'
      - '443:443/udp' # Enables HTTP/3 (QUIC)
#      - '81:81'       # Required for initial HTTPS admin login; comment back out later if preferred
    environment:
      - TZ=America/Chicago
      - DISABLE_IPV6=${NPM_DISABLE_IPV6}
      # --- Authentik OIDC Login for NPMplus UI ---
#      - AUTH_REQUEST_AUTHENTIK_UPSTREAM=${AUTHENTIK_UPSTREAM}
      - OIDC_REDIRECT_DOMAIN=${NPM_OIDC_REDIRECT_DOMAIN}
      - OIDC_ISSUER_URL=${NPM_OIDC_ISSUER_URL}
      - OIDC_CLIENT_ID: <REDACTED>}
      - OIDC_CLIENT_SECRET: <REDACTED>}
      - OIDC_REQUIRE_VERIFIED_EMAIL=false
      - OIDC_DISABLE_PASSWORD: <REDACTED> # Keep false so your Ansible/Semaphore playbook continues working
      - LOGROTATE=true
    volumes:
      - ${NPM_DATA_DIR}:/data
    networks:
      - npm_network

  crowdsec-agent:
    image: docker.io/crowdsecurity/crowdsec:latest
    container_name: crowdsec-agent
    restart: unless-stopped
    environment:
      - TZ=America/Chicago
      - DISABLE_LOCAL_API=true
      - AGENT_USERNAME=${CROWDSEC_AGENT_USER}
      - AGENT_PASSWORD: <REDACTED>}
      - LOCAL_API_URL=http://${OPNSENSE_IP}:8085
      - COLLECTIONS=ZoeyVid/npmplus crowdsecurity/http-dos crowdsecurity/appsec-virtual-patching
    volumes:
      - ${CROWDSEC_CONF_DIR}:/etc/crowdsec
      - ${CROWDSEC_DATA_DIR}:/var/lib/crowdsec/data
      - ${NPM_DATA_DIR}/nginx/logs:/opt/npmplus/nginx/logs:ro
    networks:
      - npm_network

networks:
  npm_network:
    name: npm
    driver: bridge
```