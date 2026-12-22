# WAF Custom Firewall Rules

> 🔄 **Last Synced:** 2026-12-22 03:17:50 CST via <a href="https://ansible.example.com" target="_blank" rel="noopener noreferrer">Ansible Semaphore</a> (**Sync Docs - Cloudflare**)

## 🛡️ WAF & Traffic Overview (`example.com`)

| 📋 Custom Rules | 🟢 Enabled | 🌐 HTTP Requests (24h) | 🚨 Threats (24h) | 📊 Threat Portal |
| :---: | :---: | :---: | :---: | :---: |
| **3** | **2** | **14925** | **1938** | <a href="https://dash.cloudflare.com/<APP_ID>/example.com/security/events" target="_blank" rel="noopener noreferrer">Security Events ↗</a> |

> ℹ️ **Note:** Cloudflare Free plans expose zone-wide request and threat counts via GraphQL (`httpRequests1dGroups`), while individual custom WAF rule logs are viewed in <a href="https://dash.cloudflare.com/<APP_ID>/example.com/security/security-rules" target="_blank" rel="noopener noreferrer">WAF Rules ↗</a>.

---

## 🔥 <a href="https://dash.cloudflare.com/<APP_ID>/example.com/security/security-rules" target="_blank" rel="noopener noreferrer">WAF Rules ↗</a>

| 🏷️ Rule Description | ⚡ Action | 🔍 Filter Expression |
| :--- | :---: | :--- |
| 🔴 **Bypass Security for Matrix & Auth APIs** | `SKIP` | <code>(http.request.uri.path contains &#34;/.well-known/matrix/&#34;) or (starts_with(http.request.uri.path, &#34;/_matrix/&#34;)) or (starts_with(http.request.uri.path, &#34;/_synapse/&#34;)) or (http.request.uri wildcard r&#34;/application/o/guac/jwks/&#34;) or (http.request.uri.path contains &#34;/application/o/userinfo/&#34;)</code> |
| 🟢 **Authentik Auth Flow Challenge** | `MANAGED_CHALLENGE` | <code>starts_with(http.request.uri.path, &#34;/if/flow/&#34;) and not cf.client.bot and not lower(http.user_agent) contains &#34;ascdesktopeditor&#34; and not lower(http.user_agent) contains &#34;onlyoffice&#34;</code> |
| 🟢 **Block Outside US & Known Bots** | `BLOCK` | <code>(not ip.geoip.country in {&#34;US&#34;}) or cf.client.bot</code> |