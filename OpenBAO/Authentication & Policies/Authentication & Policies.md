# Authentication & Policies

## Overview
OpenBao separates human administrative access from automated application access:
* **Human UI Login:** Authenticated via **Authentik OIDC** (`admin` policy).
* **Service / Application Access:** Authenticated via scoped **Service Tokens** (`arcane-read` policy) with least-privilege permissions.

---

## Authentik OIDC Single Sign-On

### Authentik Provider Settings
* **Provider Name:** `OpenBao` (`OAuth2/OpenID Provider`, `Confidential`)
* **Application Slug:** `open-bao`
* **Discovery URL:** `https://<service>.example.com/application/o/open-bao/`
* **Allowed Redirect URIs:**
  * `https://<service>.example.com/ui/vault/auth/oidc/oidc/callback`

### OpenBao OIDC Configuration & Role
* **Auth Mount Path:** `oidc`
* **Default Role:** `admin`
* **Role Settings (`auth/oidc/role/admin`):**
  * `bound_audiences`: `<Authentik Client ID>` (found here: [OpenBAO_OAuth](https://<service>.example.com/if/admin/core/providers/137))
  * `user_claim`: `email`
  * `oidc_scopes`: `openid,profile,email`
  * `token_policies`: `admin`

To update or inspect the OIDC role via CLI:
```bash
docker exec openbao bao read auth/oidc/role/admin
```

---

## Access Policies (HCL)

### 1. `admin` Policy
Grants full administrative control over OpenBao for Authentik OIDC logins:
```hcl
path "*" {
  capabilities = ["create", "read", "update", "delete", "list", "sudo"]
}
```

### 2. `arcane-read` Policy
Grants read-only access to secret values and metadata under the `Homelab` KV v2 mount:
```hcl
path "<org>/<repo>/*" {
  capabilities = ["read"]
}
path "<org>/<repo>/*" {
  capabilities = ["read", "list"]
}
```

To apply or update a policy via CLI:
```bash
docker exec -i openbao bao policy write arcane-read - << 'EOF'
path "<org>/<repo>/*" {
  capabilities = ["read"]
}
path "<org>/<repo>/*" {
  capabilities = ["read", "list"]
}
EOF
```

---

## Service Tokens
Service tokens and their accessors are stored in **Vaultwarden** (`OpenBao - Arcane Tokens` Note entry).

### Generate a New Arcane Read-Only Token
Periodic tokens renew automatically as long as Arcane continues polling OpenBao:
```bash
docker exec openbao bao token create \
  -policy="arcane-read" \
  -period="768h" \
  -display-name="arcane-secrets"
```

### Revoke a Compromised or Unused Token
Using the token's accessor ID (stored in Vaultwarden):
```bash
docker exec openbao bao token revoke -accessor <token-accessor>
```