# Nasproxy NPMplus Migration & Authentik Integration

**Host:** `truenas-vm` (`<service>.example.com`)  
**Stack Location:** `/dir/fast-pool/appdata/npm`  
**Data Volume:** `/dir/fast-pool/appdata/npm/data` -> `/data`  
**Image:** <a href="https://github.com/ZoeyVid/NPMPlus" target="_blank" rel="noopener">docker.io/zoeyvid/npmplus:latest</a> (migrated from `jc21/nginx-proxy-manager`)  
**Migration Date:** December 19, 2026

---

## 1. Overview of Changes

The storage and media reverse proxy instance (`NAS_NPM` / `nginx-proxy-manager`) on TrueNAS was migrated from vanilla `jc21/nginx-proxy-manager` to `zoeyvid/npmplus:latest` to standardize OIDC admin authentication across all three NPM instances, enable native Authentik Forward Auth via a dedicated proxy outpost, support HTTP/3 (QUIC), and unify TLS certificate storage.

### Key Architectural Differences & Design Decisions
* **Admin UI Protocol & Port:** NPMplus serves its admin interface over **HTTPS (`https://`) on port `81`** (instead of HTTP). Port `81` is commented out in Docker Compose after initial setup and accessed via reverse proxy.
* **Unified Data Directory:** The separate `/etc/letsencrypt` volume mount is deprecated. All SSL/TLS certificates were automatically migrated inside `/data/tls/certbot/live/`, and the legacy `/etc/letsencrypt` mount was removed after first boot.
* **Dedicated `authentik-proxy` Outpost:** Rather than punching inter-VLAN firewall holes to the main Authentik host or routing `auth_request` subrequests out through Cloudflare (which triggers a `Host` header `404`/`500` mismatch), a standalone `authentik-proxy` outpost container runs alongside `NAS_NPM` inside the `npm` bridge network (`http://authentik-proxy:9000`).
* **No CrowdSec Agent:** Unlike `homelab-vm` (Mailproxy), `truenas-vm` has zero WAN ports open on OPNsense. External traffic enters exclusively through `nginx-Cloudflared` (Cloudflare Zero Trust Tunnel, protected by Cloudflare's edge WAF) or internal Split DNS LAN/VPN clients.
* **DNS-01 Challenges Only:** Port `80` is intentionally omitted; all SSL/TLS certificates are provisioned and renewed via DNS-01 challenges.
* **Proxy Host Security Defaults:** Disabled the legacy `Disable URI Sanitisation` toggle on migrated proxy hosts (unless required by a specific upstream app) to enforce NPMplus path traversal protections.

---

## 2. Docker Compose & Environment Configuration

### `docker-compose.yml`
* See [NPM_TrueNAS](https://<service>.example.com/projects/<UUID>?env=<UUID>&tab=compose) for docker compose snippet.

### Required `.env` Formatting Rules
* `NPM_OIDC_REDIRECT_DOMAIN` must be the **bare hostname only** with no protocol or trailing slash (`<service>.example.com`).
* `NPM_OIDC_ISSUER_URL` requires the full HTTPS URL (`https://example.com<slug>/`).
* `OIDC_DISABLE_PASSWORD: <REDACTED>` must remain set so the scheduled Ansible Semaphore playbook (`sync_npm_users.yml`) can authenticate via `/api/tokens` and provision `ldapadmins`.
* `AUTHENTIK_UPSTREAM` (mapped to `AUTH_REQUEST_AUTHENTIK_UPSTREAM`) **must include scheme, host, and explicit port with no trailing slash**:
  ```env
  AUTHENTIK_UPSTREAM=http://authentik-proxy:9000
  AUTHENTIK_HOST=https://example.com
  NAS_OUTPOST_TOKEN: <REDACTED>
  ```
* **Outpost Version Pinning:** Authentik froze the `:latest` tag after `2025.2`. Always pin `ghcr.io/goauthentik/proxy:<version>` in `docker-compose.yml` to match the exact release running on the main Authentik server during Arcane upgrades.

---

## 3. Proxy Host & Networking Standards

### Self-Proxying the NPMplus Admin Portal (<a href="https://<service>.example.com" target="_blank" rel="noopener">NasProxy</a>)
* **Scheme:** `https://`
* **Forward Hostname / IP:** `nginx-proxy-manager` (or `NAS_NPM`)
* **Forward Port:** `81` *(Routing to port `443` creates an infinite header loop and triggers `400 Request Header Or Cookie Too Large`.)*

### Upstream Container Resolution
* Containers proxied by hostname (such as `lidarr`, `sonarr`, `radarr`, `bazarr`, `prowlarr`, `sabnzbd`, `tautulli`, and `dispatcharr`) must be attached to the external `npm` Docker bridge network (`10.0.0.x/12`).
* Containers sharing a Gluetun VPN network namespace (`network_mode: "service:vpn"`) are proxied via the Gluetun container name (`gluetun:10095` for qBittorrent, `gluetun:5010` for Mousehole, `gluetun_slskd:5030` for slskd).
* **WebSockets:** Enabled automatically on all proxy hosts in NPMplus (the legacy UI toggle was removed).

---

## 4. Database & Automation Updates

### Pre-Migration Backup & Knex Migration History Fix (SQLite)
1. **Pre-Migration Archive:** Backed up legacy JC21 `data/` and `letsencrypt/` folders to `/dir/fast-pool/appdata/npm-jc21-backup-homelab-vm.tar.gz`.
2. **Database Path Change:** On first boot, NPMplus relocated `database.sqlite` to `/dir/fast-pool/appdata/npm/data/npmplus/database.sqlite`.
3. **Removed Missing Upstream JC21 Migration:** Startup initially halted because the SQLite `migrations` table contained a newer upstream JC21 migration entry (`20260906220000_user_permission_meta.js`) not present in NPMplus. Resolved by removing that row before restarting:
```bash
# Backup migrated database
cp /dir/fast-pool/appdata/npm/data/npmplus/database.sqlite /dir/fast-pool/appdata/npm/data/npmplus/database.sqlite.bak

# Remove newer JC21 migration record
python3 -c "import sqlite3; conn = sqlite3.connect('/dir/fast-pool/appdata/npm/data/npmplus/database.sqlite'); conn.execute(\"DELETE FROM migrations WHERE name = '20260906220000_user_permission_meta.js'\"); conn.commit()"

# Restart NPMplus
docker start nginx-proxy-manager
```

### Ansible Semaphore User Provisioning (`sync_npm_users.yml`)
* With `nasproxy` migrated to NPMplus, all three reverse proxy instances (`proxy`, `nasproxy`, and `mailproxy`) now authenticate via NPMplus's `httpOnly` session cookie (`__Host-Http-token`) paired with matching `Origin` and `Referer` headers.
* The service account (`user@example.com`) must hold the **Administrator** role (without 2FA enabled) on each instance to query and provision users via `/api/users`.

---

## 5. Authentik Forward Auth & Media Portal SSO

### Authentik Provider & Outpost Standards
* **Outpost Assignment:** All NAS media and download portals attach to **`NAS Proxy Outpost`** (`Type: Proxy`, `Integration: ---------`, managed via Arcane on `truenas-vm`). Never assign these applications to `authentik Embedded Outpost`.
* **Provider Mode:** Use **Forward auth (single application)** with **External host** set to `https://<subdomain>.example.com`, and bind the `ldapadmins` group under **Policy / Group / User Bindings**.
* **NPMplus Host Configuration:**
  * Leave **Auth Request Upstream** blank so the host inherits `http://authentik-proxy:9000` from `.env`.
  * Do **not** add manual `/outpost.goauthentik.io` blocks to **Custom Locations** or **Advanced** (causes duplicate location `Offline` errors).
  * Set **Auth Request** to `authentik` (or `authentik-send-basic-auth` for Tautulli).

### Per-Application API Bypass & Native Login Removal Reference

| Application | NPMplus Auth Request | Authentik `Unauthenticated Paths` | Native Login Disable / Host Whitelist Config |
| :--- | :--- | :--- | :--- |
| **Lidarr / Sonarr / Radarr** | `authentik` | `^/api([/?].*)?$` | Set `<APP>__AUTH__METHOD=External` and `<APP>__SERVER__ALLOWEDHOSTS=<app>,<app>.${MY_DOMAIN}` in Compose. |
| **Prowlarr** | `authentik` | `^/api([/?].*)?$`<br>`^/[0-9]+/(api\|download).*$` | Set `PROWLARR__AUTH__METHOD=External` and `PROWLARR__SERVER__ALLOWEDHOSTS=prowlarr,prowlarr.${MY_DOMAIN}` in Compose. |
| **Bazarr** | `authentik` | `^/api([/?].*)?$` | Set **Authentication** to `None`, leave **Base URL** blank, and add `bazarr, <service>.example.com` to **Allowed hosts** in Web UI. |
| **SABnzbd** | `authentik` | `^/api.*$` | Clear Username/Password in Web UI; set `host_whitelist = sabnzbd, <service>.example.com`, `verify_xff_header = 1`, and `xff_trusted_hosts = 10.0.0.x/12` in `sabnzbd.ini`. |
| **qBittorrent** | `authentik` | *(Blank, or `^/api/v2/.*$`)* | Keep credentials populated; check **Bypass authentication** for `localhost` and `10.0.0.x/12` in Web UI Options. |
| **slskd** | `authentik` | *(Blank)* | Set `SLSKD_NO_AUTH=true` in Compose (or `web: authentication: disabled: true` in `slskd.yml`). |
| **Mousehole** | `authentik` | *(Blank)* | Omit `MOUSEHOLE_AUTH_PASSWORD` and set `MOUSEHOLE_INSECURE_ALLOW_NO_AUTH=true` in Compose. |
| **Tautulli** | `authentik-send-basic-auth` | `^/api.*$` | Keep Admin Username/Password set, set `http_basic_auth = 1` in `config.ini`, and enable **Send HTTP-Basic Authentication** on `Tautulli_Proxy` in Authentik. |