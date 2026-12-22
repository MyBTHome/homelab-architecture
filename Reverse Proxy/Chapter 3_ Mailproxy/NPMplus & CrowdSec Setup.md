# NPMplus & CrowdSec Setup

**Host:** `108-mail-server` (`10.0.0.x` on `Outside` VLAN)  
**Stack Path:** `/srv/npm`  
**Orchestration:** [Arcane (108-mail-server Projects)](https://arcane.example.com/projects/<UUID>?env=<UUID>&tab=compose)  
**Admin UI:** `https://mailproxy.example.com`
**Images:** `docker.io/zoeyvid/npmplus:latest` & `docker.io/crowdsecurity/crowdsec:latest`

---

## Architecture Overview

Mailproxy runs **ZoeyVid/NPMplus** paired with a headless **CrowdSec Log Processor & AppSec (WAF) Agent** connected to the central CrowdSec Local API (LAPI) on OPNsense (`http://10.0.0.x:8085`).

* **NPMplus (`nginx-proxy-manager`):** Terminates HTTPS, serves proxy hosts, enforces IP bans via its built-in Lua bouncer, and forwards HTTP payloads to the local AppSec engine on `crowdsec-agent:7422`.
* **CrowdSec Agent (`crowdsec-agent`):** Runs with `DISABLE_LOCAL_API=true`. Tails `/opt/npmplus/nginx/logs/*.log` for Layer 7 attacks, inspects WAF payloads via AppSec, and reports alerts directly to OPNsense LAPI (`10.0.0.x:8085`).
* **Authentication:** Authentik OIDC is enabled for browser SSO while `OIDC_DISABLE_PASSWORD: <REDACTED>` remains active so Ansible Semaphore can authenticate via `POST /api/tokens` (`__Host-Http-token` cookie).

---

## Directory Layout (`/srv/npm`)

```text
/srv/npm/
├── docker-compose.yml
├── .env
├── data/                        # NPMplus SQLite DB, Nginx configs, TLS certs, and bouncer config
│   ├── crowdsec/
│   │   └── crowdsec.conf        # NPMplus Lua bouncer & AppSec connection settings
│   ├── nginx/logs/              # Mounted read-only into crowdsec-agent
│   └── tls/certbot/             # Migrated Let's Encrypt certificates
└── crowdsec/
    ├── config/                  # Mounted to /etc/crowdsec
    │   └── acquis.d/
    │       ├── npmplus.yaml     # Log acquisition for NPMplus access/error logs
    │       └── appsec.yaml      # AppSec WAF listener on 0.0.0.0:7422
    └── data/                    # Mounted to /var/lib/crowdsec/data (Hub parsers & scenarios)
```

---

## Docker Compose (`docker-compose.yml`) & Environment Variables (`.env`)

Managed via [Arcane Projects mail_npm in BT-Mail](https://arcane.example.com/projects/<UUID>?env=<UUID>&tab=compose)

---

## CrowdSec Configuration Files

### 1. NPMplus Bouncer (`/srv/npm/data/crowdsec/crowdsec.conf`)
* `API_KEY` -> *Managed in [Arcane Projects mail_npm in BT-Mail](https://arcane.example.com/projects/<UUID>?env=<UUID>&tab=compose) / `crowdsec.conf` on `108-mail-server`*

```ini
ENABLED=true
API_URL=http://10.0.0.x:8085
APPSEC_URL=http://crowdsec-agent:7422
APPSEC_FAILURE_ACTION=passthrough
FALLBACK_REMEDIATION=ban
```

### 2. Log Acquisition (`/srv/npm/crowdsec/config/acquis.d/npmplus.yaml`)
```yaml
filenames:
  - /opt/npmplus/nginx/logs/*.log
labels:
  type: npmplus
```

### 3. AppSec WAF Listener (`/srv/npm/crowdsec/config/acquis.d/appsec.yaml`)
```yaml
appsec_configs:
  - crowdsecurity/appsec-default
labels:
  type: appsec
listen_addr: 0.0.0.0:7422
source: appsec
```

---

## Proxy Host Customizations

### Plex Streaming Proxy Host (`Advanced` Tab)
WebSockets and `client_max_body_size 0` are enabled automatically by NPMplus. Only buffering and timeout overrides are added in **Custom Nginx Configuration**:

```nginx
# Prevent Nginx from buffering large video data to disk
proxy_buffering off;

# Extend timeouts so long movies or paused streams don't get disconnected
proxy_connect_timeout 1d;
proxy_send_timeout 1d;
proxy_read_timeout 1d;
```

---

## Verification & Maintenance Commands

```bash
# Check container health and logs on 108-mail-server
docker ps
docker logs nginx-proxy-manager --tail 30
docker logs crowdsec-agent --tail 30

# Verify agent & bouncer connectivity on OPNsense
sudo cscli machines list
sudo cscli bouncers list
```