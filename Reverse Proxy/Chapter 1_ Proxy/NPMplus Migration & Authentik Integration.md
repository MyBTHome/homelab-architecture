# NPMplus Migration & Authentik Integration

**Host:** `docker-host` (`<service>.example.com`)  
**Stack Location:** `/dir/appdata/arcane/compose/Proxy_Managers` *(migrated from legacy `/srv/arcane/compose/Proxy_Managers`)*  
**Data Volume:** `/dir/appdata/proxy/data` -> `/data` *(migrated from legacy `/srv/proxy/data`)*  
**Image:** <a href="https://github.com/ZoeyVid/NPMplus" target="_blank" rel="noopener">docker.io/zoeyvid/npmplus:latest</a> (migrated from `jc21/nginx-proxy-manager`)  
**Migration Date:** December 18, 2026

---

## 1. Overview of Changes

The primary reverse proxy instance (`Nginx`) was migrated from vanilla `jc21/nginx-proxy-manager` to `zoeyvid/npmplus:latest` to support native Authentik OIDC login for the admin UI, built-in `auth_request` outpost integration without custom Nginx snippets, and unified TLS storage.

### Key Architectural Differences from JC21
* **Admin UI Protocol & Port:** NPMplus serves its admin interface over **HTTPS (`https://`) on port `81`** (instead of HTTP).
* **Unified Data Directory:** The separate `/etc/letsencrypt` volume mount is deprecated. All SSL/TLS certificates are automatically migrated inside `/data/tls/certbot/live/` (mapped on host at `/dir/appdata/proxy/data/tls/certbot/live/`).
* **Native Authentik Forward Auth:** Legacy JC21 `location /` and `/outpost.goauthentik.io` custom Nginx blocks break Nginx config validation in NPMplus and are replaced by the built-in **Auth Request** dropdown (`authentik`).

---

## 2. Docker Compose & Environment Configuration

### `compose.yaml`
* See [proxy_managers](https://<service>.example.com/books/docker/page/proxy-managers) for the live Docker Compose definition.

### Required `.env` & OpenBAO Formatting Rules
* Sensitive OIDC client credentials are stored in **OpenBAO** (`secret/docker-host`) and injected via Arcane's External Secret Provider.
* `NPM_OIDC_REDIRECT_DOMAIN` must be the **bare hostname only** with no protocol or trailing slash (`<service>.example.com`).
* `NPM_OIDC_ISSUER_URL` requires the full HTTPS URL (`https://example.com<slug>/`).
* The `proxy-net` network alias (`<service>.example.com`) is required so internal OIDC token callbacks resolve cleanly inside Docker without hitting OPNsense/Unbound hairpin NAT issues.

---

## 3. Proxy Host & Authentik Configuration Standards

### Self-Proxying the NPMplus Admin Portal (<a href="https://<service>.example.com" target="_blank" rel="noopener"><service>.example.com</a>)
* **Scheme:** `https://`
* **Forward Hostname / IP:** `Nginx`
* **Forward Port:** `81` *(Routing to port `443` creates an infinite header loop and triggers `400 Request Header Or Cookie Too Large`.)*

### Protecting Apps with Authentik Forward Auth
1. Ensure the target application is assigned to the <a href="https://<service>.example.com/if/admin/outpost/outposts/8c735c68-ae10-homelab-vm" target="_blank" rel="noopener">Embedded Outpost</a> inside Authentik (**Applications -> Outposts**).
[> *[Image placeholder: image-1797659459794.png]*](https://<service>.example.com/uploads/images/gallery/homelab-vm/image-1797659459794.png)
2. In the <a href="https://<service>.example.com" target="_blank" rel="noopener">NPMplus Proxy Host settings</a>, set **Auth Request** to `authentik`.
3. Leave **Auth Request Upstream** blank to inherit `AUTH_REQUEST_AUTHENTIK_UPSTREAM` (`http://server:9000`) from Docker Compose. *(Note: Do not route internal `auth_request` subrequests through `https://<service>.example.com`, as it overwrites the `Host` header and causes a `500 Internal Server Error`.)*
[> *[Image placeholder: image-1797659802923.png]*](https://<service>.example.com/uploads/images/gallery/homelab-vm/image-1797659802923.png)
4. Keep the **Custom Nginx Configuration** tab completely empty—legacy JC21 `location /` snippets will mark the host **Offline**.

---

## 4. Database & Automation Updates

### Bulk Database Cleanup (SQLite)
When migrating from JC21, legacy `advanced_config` snippets can prevent `.conf` generation. To clear legacy snippets and force a clean config rebuild:
```bash
# Backup database
cp /dir/appdata/proxy/data/npmplus/database.sqlite /dir/appdata/proxy/data/npmplus/database.sqlite.bak

# Clear legacy custom Nginx snippets
python3 -c 'import sqlite3; conn = sqlite3.connect("/dir/appdata/proxy/data/npmplus/database.sqlite"); conn.execute("UPDATE proxy_host SET advanced_config = \"\";"); conn.commit()'

# Regenerate all active proxy host configs
rm -f /dir/appdata/proxy/data/nginx/proxy_host/*.conf
docker restart Nginx
```

### Ansible SSL Certificate Sync (Authentik LDAP)
The [Authentik LDAP Cert Sync](https://<service>.example.com/books/ansible/page/page-4-authentik-ldap-certificate-synchronization) Ansible playbook syncing `npm-7` to `/dir/appdata/authentik/certs/ldap/` was updated to reflect NPMplus's unified certificate path and standardized storage layout:
* **Legacy JC21 Path:** `/srv/proxy/letsencrypt/live/npm-7/`
* **Current Standardized Path:** `<REDACTED_KEY>-7/`