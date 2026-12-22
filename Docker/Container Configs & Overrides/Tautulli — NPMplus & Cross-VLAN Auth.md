# Tautulli — NPMplus & Cross-VLAN Auth

> **Host:** `119-truenas` | **Runtime:** Docker | **Reverse Proxy:** NPMplus (Internal / Cross-VLAN)

## Overview & Symptoms
Accessing Tautulli across local VLANs behind **NPMplus** fails with one of two errors:
1. `{"status": "401 Unauthorized", "message": "You are not authorized to access that resource", "error": true}`
2. `"Tautulli refused this connection because no password is set and you are not on the local network."`

### Root Cause
* **Auth Mode Conflict:** `http_basic_auth = 1` forces browser/proxy HTTP Basic Auth instead of Tautulli's web login UI.
* **Proxy Header Blindness:** `http_proxy = 0` causes Tautulli to ignore `X-Forwarded-For` / `X-Real-IP` headers from NPMplus.
* **Password Hash Mismatch:** Setting a plaintext password in `config.ini` while `http_hashed_password: <REDACTED>` prevents Tautulli from validating credentials.
* **Subnet Validation:** Tautulli blocks unauthenticated access (`http_username = ""`) if it detects a public WAN IP (via hairpin NAT) or a non-local subnet in forwarded headers.

---

## 1. Tautulli `config.ini` Overrides
> **Warning:** Stop the Tautulli container completely before editing `config.ini`, or Tautulli will overwrite your changes on shutdown.

Edit `/config/config.ini` inside the Tautulli persistent volume (`[General]` section):

### Option A: Standard Web Login + Plex SSO (Recommended for Cross-VLAN)
Use this if Tautulli still rejects empty credentials across VLANs. Setting `http_hash_password: <REDACTED>` and `http_hashed_password: <REDACTED>` forces Tautulli to hash the plaintext password on next boot.

```ini
http_basic_auth = 0
http_hash_password: <REDACTED>
http_hashed_password: <REDACTED>
http_proxy = 1
http_username = labuser
http_password: <REDACTED>
http_plex_admin = 1
```

### Option B: Disable Tautulli Login Completely (LAN / Trusted VLAN Only)
Requires Split DNS and clean `X-Forwarded-For` headers so Tautulli sees a valid private RFC1918 VLAN IP.

```ini
http_basic_auth = 0
http_hash_password: <REDACTED>
http_hashed_password: <REDACTED>
http_proxy = 1
http_username = ""
http_password = ""
http_plex_admin = 1
```

---

## 2. NPMplus Proxy Host Configuration
In **NPMplus**, edit the Tautulli Proxy Host and add the following under the **Advanced** tab (**Custom Nginx Configuration**) to ensure NPMplus passes the direct local client IP rather than appending upstream WAN headers:

```nginx
proxy_set_header Host \$host;
proxy_set_header X-Real-IP \$remote_addr;
proxy_set_header X-Forwarded-For \$remote_addr;
proxy_set_header X-Forwarded-Proto \$scheme;
proxy_set_header X-Forwarded-Host \$host;
```

---

## 3. Local DNS (Split DNS)
* Ensure the internal Tautulli FQDN resolves directly to **NPMplus's internal LAN IP** on your local DNS server (OPNsense / AdGuard / Pi-hole) so traffic does not hairpin through the public WAN IP.