# NPMplus & CrowdSec Setup

**Host:** `homelab-vm` (`10.0.0.x` on `Outside` VLAN)  
**Compose Definition:** `/dir/appdata/arcane/compose/mail_npm/compose.yaml`  
**Application Data Path:** `/dir/appdata/npm/` *(migrated from legacy `/srv/npm`)*  
**Orchestration:** [Arcane (homelab-vm Projects)](https://<service>.example.com/projects/<UUID>?env=<UUID>&tab=compose)  
**Admin UI:** `https://<service>.example.com/`  
**Images:** `docker.io/zoeyvid/npmplus:latest` & `docker.io/crowdsecurity/crowdsec:latest`

---

> **Infrastructure Dependency: Plex & Jellyfin Proxy Hosting (`homelab-vm`)**
> Both **Plex** and **Jellyfin** are reverse-proxied through **NPMPlus** running on `homelab-vm` (`10.0.0.x` on the `Outside` VLAN). If external access to Plex and Jellyfin drops simultaneously alongside Mailcow, check whether **OPNsense CrowdSec** has quarantined `10.0.0.x` for a `firewallservices/pf-scan-multi_ports` false positive.
>
> * **OPNsense Recovery & Whitelist Procedure:** See [CrowdSec: Local Subnet Whitelisting & False Positive Bans](/books/opnsense/page/local-subnet-whitelisting-false-positive-bans)
> * **`homelab-vm` Host Troubleshooting & `xterm.js` Console:** See [Host & Network Troubleshooting (homelab-vm)](/books/mailcow/page/host-network-troubleshooting-homelab-vm)

## Architecture Overview

Mailproxy runs **ZoeyVid/NPMplus** paired with a headless **CrowdSec Log Processor & AppSec (WAF) Agent** connected to the central CrowdSec Local API (LAPI) on OPNsense (`http://10.0.0.x:8085`).

* **NPMplus (`nginx-proxy-manager`):** Terminates HTTPS, serves proxy hosts, enforces IP bans via its built-in Lua bouncer, and forwards HTTP payloads to the local AppSec engine on `crowdsec-agent:7422`.
* **CrowdSec Agent (`crowdsec-agent`):** Runs with `DISABLE_LOCAL_API=true`. Tails `/opt/npmplus/nginx/logs/*.log` for Layer 7 attacks, inspects WAF payloads via AppSec, and reports alerts directly to OPNsense LAPI (`10.0.0.x:8085`).
* **Authentication:** Authentik OIDC is enabled for browser SSO while `OIDC_DISABLE_PASSWORD: <REDACTED>` remains active so Ansible Semaphore can authenticate via `POST /api/tokens` (`__Host-Http-token` cookie).

---

## Directory Layout (`/dir/appdata/`)

In alignment with the standardized `/dir/appdata/` storage layout, Compose definitions are separated under Arcane while persistent application data and CrowdSec configs reside under `/dir/appdata/npm/`:

```text
/dir/appdata/
├── arcane/compose/mail_npm/
│   ├── compose.yaml             # Managed via Arcane Git Sync
│   └── .env                     # Non-sensitive stack config (secrets injected from OpenBAO)
└── npm/
    ├── data/                    # NPMplus SQLite DB, Nginx configs, TLS certs, and bouncer config
    │   ├── crowdsec/
    │   │   └── crowdsec.conf    # NPMplus Lua bouncer & AppSec connection settings
    │   ├── nginx/logs/          # Mounted read-only into crowdsec-agent
    │   └── tls/certbot/         # Let's Encrypt certificates
    └── crowdsec/
        ├── config/              # Mounted to /etc/crowdsec
        │   └── acquis.d/
        │       ├── npmplus.yaml # Log acquisition for NPMplus access/error logs
        │       └── appsec.yaml  # AppSec WAF listener on 0.0.0.0:7422
        └── data/                # Mounted to /var/lib/crowdsec/data (Hub parsers & scenarios)
```

---

## Docker Compose (`compose.yaml`) & Secrets (`OpenBAO`)

* **Compose & Stack Management:** Managed via [Arcane Projects mail_npm in BT-Mail](https://<service>.example.com/projects/<UUID>?env=<UUID>&tab=compose)
* **Secrets Backend:** Sensitive keys (`CROWDSEC_BOUNCER_API_KEY`, enrollment keys, and OIDC secrets) are stored in [OpenBAO Portal](https://example.com) under `secret/mail-server` and injected into the stack via Arcane's External Secret Provider.

---

## CrowdSec Configuration Files

### 1. NPMplus Bouncer (`/dir/appdata/npm/data/crowdsec/crowdsec.conf`)
* `API_KEY` -> *Managed in OpenBAO (`secret/mail-server`) & injected via [Arcane Projects mail_npm in BT-Mail](https://<service>.example.com/projects/<UUID>?env=<UUID>&tab=compose)*

```ini
ENABLED=true
API_URL=http://10.0.0.x:8085
APPSEC_URL=http://crowdsec-agent:7422
APPSEC_FAILURE_ACTION=passthrough
FALLBACK_REMEDIATION=ban
```

### 2. Log Acquisition (`/dir/appdata/npm/crowdsec/config/acquis.d/npmplus.yaml`)
```yaml
filenames:
  - /opt/npmplus/nginx/logs/*.log
labels:
  type: npmplus
```

### 3. AppSec WAF Listener (`/dir/appdata/npm/crowdsec/config/acquis.d/appsec.yaml`)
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
# Check container health and logs on homelab-vm
docker ps
docker logs nginx-proxy-manager --tail 30
docker logs crowdsec-agent --tail 30

# Verify agent & bouncer connectivity on OPNsense
sudo cscli machines list
sudo cscli bouncers list
```