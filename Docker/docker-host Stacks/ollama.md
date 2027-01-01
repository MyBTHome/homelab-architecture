# ollama

> 🔄 **Last Synced:** homelab-vm 03:16:19 CST via <a href="https://<service>.example.com" target="_blank" rel="noopener noreferrer">Ansible Semaphore</a> (**Sync Docs - Docker Compose**)

## 🐳 Stack Overview

| 📊 Status | 🖥️ Host Node | 🎛️ Orchestration | 📦 Services | 🌐 Networks |
| :---: | :---: | :---: | :---: | :---: |
| 🟢 **Running** | `docker-host` | <a href="https://<service>.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> / <a href="https://github.com" target="_blank" rel="noopener noreferrer">GitHub</a> | **5** | `ollama`, `proxy` |

> 🔐 **Environment Variables (`.env`):** Managed securely inside the <a href="https://<service>.example.com" target="_blank" rel="noopener noreferrer">Arcane</a> management portal and backed up nightly via **Proxmox Backup Server (PBS)**.

---

## 🧩 Services & Containers

| 🏷️ Service Name | 📦 Container Name | 🖼️ Docker Image | 🌐 Networks | 💾 Host Volumes |
| :--- | :---: | :--- | :---: | :--- |
| **ollama** | `${OLLAMA_CONTAINER_NAME}` | `docker.io/ollama/ollama:latest` | `ollama, proxy` | `${HOST_OLLAMA_DATA}` |
| **ollama-webui** | `${WEBUI_CONTAINER_NAME}` | `ghcr.io/open-webui/open-webui:main` | `ollama, proxy` | `${HOST_WEBUI_DATA}`, `${CODE_CONFIG_WORKSPACE_DIR}` |
| **redis** | `${REDIS_CONTAINER_NAME}` | `docker.io/valkey/valkey:8-alpine` | `ollama` | `${HOST_REDIS_DATA}` |
| **searxng** | `${SEARXNG_CONTAINER_NAME}` | `docker.io/searxng/searxng:latest` | `ollama, proxy` | `${HOST_SEARXNG_CONFIG}`, `${HOST_SEARXNG_CACHE}` |
| **code-server** | `ollama-code` | `lscr.io/linuxserver/code-server:latest` | `ollama, proxy` | `${CODE_CONFIG_DIR}`, `${CODE_CONFIG_WORKSPACE_DIR}` |
---

## 📄 Compose Definition (`compose.yaml`)

```yaml
services:
  ollama:
    volumes:
      - ${HOST_OLLAMA_DATA}:/home/automation/.ollama
    container_name: ${OLLAMA_CONTAINER_NAME}
    pull_policy: always
    tty: true
    restart: unless-stopped
    image: docker.io/ollama/ollama:latest
    shm_size: ${OLLAMA_SHM_SIZE}
    ports:
      - ${OLLAMA_PORT}:11434
    environment:
      - OLLAMA_KEEP_ALIVE=24h
      - OLLAMA_HOST=0.0.0.0
      - OLLAMA_CONTEXT_LENGTH=16384
      - OLLAMA_FLASH_ATTENTION=1
      - OLLAMA_KV_CACHE_TYPE=q8_0
    networks:
      - ollama
      - proxy-net
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: all
              capabilities: [gpu, compute, utility]

  ollama-webui:
    image: ghcr.io/open-webui/open-webui:main
    container_name: ${WEBUI_CONTAINER_NAME}
    volumes:
      - ${HOST_WEBUI_DATA}:/app/backend/data
      - ${CODE_CONFIG_WORKSPACE_DIR}:/config/workspace:ro
    depends_on:
      - ollama
#    ports:
#      - ${WEBUI_EXTERNAL_PORT}:8080
    environment:
      - OLLAMA_BASE_URL=http://ollama:11434
      - USE_CUDA_DOCKER=false
      - ENV=prod
      - WEBUI_AUTH=True
      - WEBUI_NAME=BT AI
      - JWT_EXPIRES_IN=24h
      - WEBUI_URL=${WEBUI_URL}
      - WEBUI_SECRET_KEY=${OLLAMA_WEBUI_SECRET_KEY}
      - CORS_ALLOW_ORIGIN=${WEBUI_URL}
#      - WEBSOCKET_PATH=/ws/socket.io
      - RAG_EMBEDDING_ENGINE=ollama
      - AUDIO_STT_ENGINE=openai
      - ENABLE_OAUTH_SIGNUP=true
      - ENABLE_SIGNUP=false
      - ENABLE_LOGIN_FORM=false
      - OAUTH_MERGE_ACCOUNTS_BY_EMAIL=true
      - OAUTH_PROVIDER_NAME=Authentik
      - OPENID_PROVIDER_URL=${OPENID_PROVIDER_URL}
      - OPENID_END_SESSION_ENDPOINT=${OPENID_END_SESSION_ENDPOINT}
      - OAUTH_CLIENT_ID: <REDACTED>}
      - OAUTH_CLIENT_SECRET: <REDACTED>}
      - OAUTH_SCOPES=openid email profile
      - OPENID_REDIRECT_URI=${OPENID_REDIRECT_URI}
      - OAUTH_AUTO_REDIRECT=true
      - OAUTH_AUTO_LOGIN=true
      - USER_AGENT=Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/131.0.0.0 Safari/537.36
      - ENABLE_RAG_WEB_SEARCH=true
      - RAG_WEB_SEARCH_ENGINE=searxng
      - RAG_WEB_SEARCH_RESULT_COUNT=2
      - RAG_WEB_SEARCH_CONCURRENT_REQUESTS=3
      - SEARXNG_QUERY_URL=${SEARXNG_QUERY_URL}
    extra_hosts:
      - host.docker.internal:host-gateway
    restart: unless-stopped
    networks:
      - ollama
      - proxy-net

  redis:
    container_name: ${REDIS_CONTAINER_NAME}
    image: docker.io/valkey/valkey:8-alpine
    command: valkey-server --save 30 1 --loglevel warning
    restart: unless-stopped
    networks:
      - ollama
    volumes:
      - ${HOST_REDIS_DATA}:/data
    logging:
      driver: "json-file"
      options:
        max-size: "1m"
        max-file: "1"

  searxng:
    container_name: ${SEARXNG_CONTAINER_NAME}
    image: docker.io/searxng/searxng:latest
    restart: unless-stopped
    networks:
      - ollama
      - proxy-net
 #   ports:
 #     - "${SEARXNG_EXTERNAL_PORT}:8080"
    volumes:
      - ${HOST_SEARXNG_CONFIG}:/etc/searxng:rw
      - ${HOST_SEARXNG_CACHE}:/var/cache/searxng:rw
    logging:
      driver: "json-file"
      options:
        max-size: "1m"
        max-file: "1"

  code-server:
    image: lscr.io/linuxserver/code-server:latest
    container_name: ollama-code
    environment:
      - PUID=${PUID:-1000}
      - PGID=${PGID:-1000}
      - TZ=America/Chicago
      - DEFAULT_WORKSPACE=/config/workspace
    volumes:
      - ${CODE_CONFIG_DIR}:/config
      - ${CODE_CONFIG_WORKSPACE_DIR}:/config/workspace
    networks:
      - ollama
      - proxy-net
    restart: unless-stopped

networks:
  ollama:
    name: ollama
    driver: bridge
  proxy-net:
    external: true
```