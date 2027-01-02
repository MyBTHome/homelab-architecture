# npm_truenas

> 🔄 **Last Synced:** homelab-vm 03:16:17 CST via <a href="https://<service>.example.com" target="_blank" rel="noopener noreferrer">Ansible Semaphore</a> (**Sync Docs - Docker Compose**)

## 🐳 Stack Overview

| 📊 Status | 🖥️ Host Node | 🎛️ Orchestration | 📦 Services | 🌐 Networks |
| :---: | :---: | :---: | :---: | :---: |
| 📦 **Archived** | `truenas-vm` | <a href="https://<service>.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> / <a href="https://github.com" target="_blank" rel="noopener noreferrer">GitHub</a> | **3** | `npm_network` |

> 🔐 **Environment Variables (`.env`):** Managed securely inside the <a href="https://<service>.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> management portal and backed up nightly via **Proxmox Backup Server (PBS)**.

---

## 🧩 Services & Containers

| 🏷️ Service Name | 📦 Container Name | 🖼️ Docker Image | 🌐 Networks | 💾 Host Volumes |
| :--- | :---: | :--- | :---: | :--- |
| **NAS_NPM** | `nginx-proxy-manager` | `docker.io/zoeyvid/npmplus:latest` | `npm_network` | `${NPM_DATA_DIR}` |
| **authentik-proxy** | `authentik-proxy` | `ghcr.io/goauthentik/proxy:2026.11.1` | `npm_network` | — |
| **cloudflare-tunnel** | `nginx-Cloudflared` | `cloudflare/cloudflared:latest` | `npm_network` | — |
---

## 📄 Compose Definition (`compose.yaml`)

```yaml
services:
  NAS_NPM:
    image: docker.io/zoeyvid/npmplus:latest
    container_name: nginx-proxy-manager
    restart: unless-stopped
    ports:
      - '443:443/tcp'
      - '443:443/udp' # Enables HTTP/3 (QUIC)
#      - '81:81'       # Keep open temporarily for initial HTTPS admin login, then comment out
    environment:
      - TZ=America/Chicago
      - DISABLE_IPV6=${NPM_DISABLE_IPV6}
      # --- Authentik OIDC Login for NPMplus UI ---
      - AUTH_REQUEST_AUTHENTIK_UPSTREAM=${AUTHENTIK_UPSTREAM}
      - OIDC_REDIRECT_DOMAIN=${NPM_OIDC_REDIRECT_DOMAIN}
      - OIDC_ISSUER_URL=${NPM_OIDC_ISSUER_URL}
      - OIDC_CLIENT_ID: <REDACTED>}
      - OIDC_CLIENT_SECRET: <REDACTED>}
      - OIDC_REQUIRE_VERIFIED_EMAIL=false
      - OIDC_DISABLE_PASSWORD: <REDACTED>
      - LOGROTATE=true
      - ACME_PROFILE=tlsserver
    volumes:
      - ${NPM_DATA_DIR}:/data
#      - ${NPM_LETSENCRYPT_DIR}:/etc/letsencrypt # Keep for 1st boot so NPMplus migrates certs to /data, then remove
    networks:
      - npm_network
      
  authentik-proxy:
    image: ghcr.io/goauthentik/proxy:2026.11.1
    container_name: authentik-proxy
    restart: unless-stopped
    environment:
      AUTHENTIK_HOST: ${AUTHENTIK_HOST}
      AUTHENTIK_TOKEN: <REDACTED>}
    networks:
      - npm_network

  cloudflare-tunnel:
    image: cloudflare/cloudflared:latest
    container_name: nginx-Cloudflared
    restart: unless-stopped
    environment:
      - TUNNEL_TRANSPORT_PROTOCOL=http2
    command: tunnel --no-autoupdate run --token ${NPM_CLOUDFLARE_TUNNEL_TOKEN}
    networks:
      - npm_network

networks:
  npm_network:
    name: npm
    driver: bridge
```