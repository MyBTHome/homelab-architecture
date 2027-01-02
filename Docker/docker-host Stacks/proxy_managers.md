# proxy_managers

> 🔄 **Last Synced:** homelab-vm 03:16:17 CST via <a href="https://<service>.example.com" target="_blank" rel="noopener noreferrer">Ansible Semaphore</a> (**Sync Docs - Docker Compose**)

## 🐳 Stack Overview

| 📊 Status | 🖥️ Host Node | 🎛️ Orchestration | 📦 Services | 🌐 Networks |
| :---: | :---: | :---: | :---: | :---: |
| 📦 **Archived** | `docker-host` | <a href="https://<service>.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> / <a href="https://github.com" target="_blank" rel="noopener noreferrer">GitHub</a> | **2** | `proxy` |

> 🔐 **Environment Variables (`.env`):** Managed securely inside the <a href="https://<service>.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> management portal and backed up nightly via **Proxmox Backup Server (PBS)**.

---

## 🧩 Services & Containers

| 🏷️ Service Name | 📦 Container Name | 🖼️ Docker Image | 🌐 Networks | 💾 Host Volumes |
| :--- | :---: | :--- | :---: | :--- |
| **npmplus** | `Nginx` | `docker.io/zoeyvid/npmplus:latest` | `proxy` | `${NPM_DATA_PATH}` |
| **cloudflare-tunnel** | `Nginx-Cloudflared` | `cloudflare/cloudflared:latest` | `proxy` | — |
---

## 📄 Compose Definition (`compose.yaml`)

```yaml
services:
  npmplus:
    image: 'docker.io/zoeyvid/npmplus:latest'
    restart: unless-stopped
    container_name: Nginx
    ports:
      - '${NPM_HTTPS_PORT}'
#      - '${NPM_ADMIN_PORT}'
    environment:
      TZ: 'America/Chicago'
      DISABLE_IPV6: '${NPM_DISABLE_IPV6}'
      # --- Authentik OIDC Login for NPMplus UI ---
      AUTH_REQUEST_AUTHENTIK_UPSTREAM: 'http://server:9000'
      OIDC_REDIRECT_DOMAIN: '${NPM_OIDC_REDIRECT_DOMAIN}'
      OIDC_ISSUER_URL: '${NPM_OIDC_ISSUER_URL}'
      OIDC_CLIENT_ID: <REDACTED>}'
      OIDC_CLIENT_SECRET: <REDACTED>}'
      OIDC_REQUIRE_VERIFIED_EMAIL: 'false'
      OIDC_DISABLE_PASSWORD: <REDACTED> # Set to 'true' after confirming Authentik login works
      ACME_PROFILE: tlsserver
    volumes:
      - ${NPM_DATA_PATH}:/data
    networks:
      proxy-net:
        aliases:
          - <service>.example.com

  cloudflare-tunnel:
    image: cloudflare/cloudflared:latest
    container_name: Nginx-Cloudflared
    restart: unless-stopped
    command: tunnel --no-autoupdate run --token ${PROXY_MANAGERS_TUNNEL_TOKEN}
    networks:
      - proxy-net

networks:
  proxy-net:
    external: true
```