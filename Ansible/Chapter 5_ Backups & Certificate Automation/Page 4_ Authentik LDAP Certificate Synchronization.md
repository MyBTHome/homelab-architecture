# Page 4: Authentik LDAP Certificate Synchronization

## Overview
Because Authentik's LDAP outpost requires direct access to valid TLS certificates issued by NPMplus (`npm-7`), Homelab runs a weekly idempotent playbook to copy renewed Let's Encrypt certificates and hot-reload them into the Authentik worker container.

## Repository & Runtime Details
* **Playbook:** `playbooks/authentik_sync_certs.yml` *(native Ansible tasks; no external bash script required)*
* **Target Host:** `<service>.example.com` (`docker-host` / `docker-host` inventory)
* **Source Path:** `<REDACTED_KEY>-7/` (`fullchain.pem`, `privkey.pem`) *(migrated from legacy `/srv/proxy/`)*
* **Destination Path:** `/dir/appdata/authentik/certs/ldap/` *(migrated from legacy `/srv/authentik/`)*

## Execution Workflow
1. **Idempotent File Sync:** Uses `ansible.builtin.copy` (`remote_src: true`) to synchronize `fullchain.pem` and `privkey.pem` into `/dir/appdata/authentik/certs/ldap/`, enforcing ownership `1000:1000` and mode `0644`.
2. **Container Certificate Import:** Executes the following command so the LDAP outpost picks up renewed certificates without requiring manual container recreation:

```bash
docker exec auth_worker ak import_certificate \
  --certificate /certs/ldap/fullchain.pem \
  --private-key /certs/ldap/privkey.pem \
  --name ldap
```