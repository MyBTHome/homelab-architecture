# NPMplus Migration & Authentik Integration

**Host:** `117-apptainer` (`apptainer.example.com`)  
**Stack Location:** `/srv/arcane/compose/Proxy_Managers`  
**Data Volume:** `/srv/proxy/data` -> `/data`  
**Image:** <a href="https://github.com/ZoeyVid/NPMPlus" target="_blank" rel="noopener">docker.io/zoeyvid/npmplus:latest</a> (migrated from `jc21/nginx-proxy-manager`)  
**Migration Date:** December 18, 2026

---

## 1. Overview of Changes

The primary reverse proxy instance (`Nginx`) was migrated from vanilla `jc21/nginx-proxy-manager` to `zoeyvid/npmplus:latest` to support native Authentik OIDC login for the admin UI, built-in `auth_request` outpost integration without custom Nginx snippets, and unified TLS storage.

### Key Architectural Differences from JC21
* **Admin UI Protocol & Port:** NPMplus serves its admin interface over **HTTPS (`https://`) on port `81`** (instead of HTTP).
* **Unified Data Directory:** The separate `/etc/letsencrypt` volume mount is deprecated. All SSL/TLS certificates are automatically migrated inside `/data/tls/certbot/live/`.
* **Native Authentik Forward Auth:** Legacy JC21 `location /` and `/outpost.goauthentik.io` custom Nginx blocks break Nginx config validation in NPMplus and are replaced by the built-in **Auth Request** dropdown (`authentik`).

---

## 2. Docker Compose & Environment Configuration

### `docker-compose.yml`
* See [proxy_managers](https://bookstack.example.com/books/docker/page/proxy-managers) for docker compose snippet

### Required `.env` Formatting Rules
* `NPM_OIDC_REDIRECT_DOMAIN` must be the **bare hostname only** with no protocol or trailing slash (`proxy.example.com`).
* `NPM_OIDC_ISSUER_URL` requires the full HTTPS URL (`https://example.com<slug>/`).
* The `proxy` network alias (`authentik.example.com`) is required so internal OIDC token callbacks resolve cleanly inside Docker without hitting OPNsense/Unbound hairpin NAT issues.

---

## 3. Proxy Host & Authentik Configuration Standards

### Self-Proxying the NPMplus Admin Portal (<a href="https://proxy.example.com" target="_blank" rel="noopener">proxy.example.com</a>)
* **Scheme:** `https://`
* **Forward Hostname / IP:** `Nginx`
* **Forward Port:** `81` *(Routing to port `443` creates an infinite header loop and triggers `400 Request Header Or Cookie Too Large`.)*

### Protecting Apps with Authentik Forward Auth
1. Ensure the target application is assigned to the <a href="https://authentik.example.com/if/admin/outpost/outposts/<UUID>" target="_blank" rel="noopener">Embedded Outpost</a> inside Authentik (**Applications -> Outposts**).
[> *[Image placeholder: image-1797659459794.png]*](https://bookstack.example.com/uploads/images/gallery/2026-12/image-1797659459794.png)
2. In the <a href="https://proxy.example.com" target="_blank" rel="noopener">NPMplus Proxy Host settings</a>, set **Auth Request** to `authentik`.
3. Leave **Auth Request Upstream** blank to inherit `AUTH_REQUEST_AUTHENTIK_UPSTREAM` (`http://server:9000`) from Docker Compose. *(Note: Do not route internal `auth_request` subrequests through `https://authentik.example.com`, as it overwrites the `Host` header and causes a `500 Internal Server Error`.)*
[> *[Image placeholder: image-1797659802923.png]*](https://bookstack.example.com/uploads/images/gallery/2026-12/image-1797659802923.png)
4. Keep the **Custom Nginx Configuration** tab completely empty—legacy JC21 `location /` snippets will mark the host **Offline**.

---

## 4. Database & Automation Updates

### Bulk Database Cleanup (SQLite)
When migrating from JC21, legacy `advanced_config` snippets can prevent `.conf` generation. To clear legacy snippets and force a clean config rebuild:
```bash
# Backup database
cp /srv/proxy/data/npmplus/database.sqlite /srv/proxy/data/npmplus/database.sqlite.bak

# Clear legacy custom Nginx snippets
python3 -c 'import sqlite3; conn = sqlite3.connect("/srv/proxy/data/npmplus/database.sqlite"); conn.execute("UPDATE proxy_host SET advanced_config = \"\";"); conn.commit()'

# Regenerate all active proxy host configs
rm -f /srv/proxy/data/nginx/proxy_host/*.conf
docker restart Nginx
```

### Ansible SSL Certificate Sync (Authentik LDAP)
The [Authentik LDAP Cert Sync](https://bookstack.example.com/books/ansible/page/page-4-authentik-ldap-certificate-synchronization) Ansible playbook syncing `npm-7` to `/srv/authentik/certs/ldap/` was updated to reflect NPMplus's new certificate path:
* **Old Path:** `/srv/proxy/letsencrypt/live/npm-7/`
* **New Path:** `/srv/proxy/data/tls/certbot/live/npm-7/`