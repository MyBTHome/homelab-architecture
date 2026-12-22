# Page 2: SSH Key Distribution & Permissions

# Authentication & SSH Key Architecture

## Overview
Homelab separates **human web/SSH authentication** (backed by Authentik) from **isolated service/VLAN keys** so automation runs cleanly without weakening SSH security across the fleet.

---

## 1. Web UI Authentication (Authentik OIDC SSO)
Semaphore UI is integrated with **Authentik** via OpenID Connect (OIDC), and local username/password authentication is disabled (`"password_login_disable": true`).

* **Authentik Provider Type:** OAuth2/OpenID Provider (`Confidential`)
* **Authentik Redirect URI:** `https://ansible.example.com/api/auth/oidc/authentik/redirect/`
* **Claims Mapping:** `preferred_username` -> Username, `email` -> Email
* **Permissions Note:** Open-source Semaphore does not auto-map OIDC groups to admin roles. New OIDC users must be promoted once by an admin under **Users** (`Admin` checkbox) and added as **Owner** under **Project -> Team**.

---

## 2. Target Host SSH Authentication Tiers

| Target Group | Auth Method | Login User | Semaphore Key Store Entry |
| :--- | :--- | :--- | :--- |
| **Standard VMs & Proxmox/PBS Nodes**<br>(`apptainer`, `unifi-controller`, `proxy`, `buntuvm`, `pbs-primary`, `pbs-secondary`, `pve-node-01`, `pve-node-02`, `pve-node-03`) | **Authentik LDAP / SSSD**<br>(`sshPublicKey` attribute stored in Authentik user profile) | `labuser` | `labuser SSH Key` |
| **Mailcow Server (`mail-server`)**<br>*(Isolated VLAN)* | **Static Dedicated SSH Key** | `root` | `mail-server Root SSH Key` |
| **Semaphore Control Node (`100-semaphore`)** | **Local Execution**<br>(`ansible_connection=local`) | `root` | *None (runs locally without SSH)* |
| **GitHub Repository (`Homelab/homelab-ansible`)** | **Repository Deploy Key**<br>(`~/.ssh/ansible_ed25519.pub`) | `git` | `Ansible SSH Key` |

---

## 3. SSH Key Creation & Storage (Vaultwarden / Bitwarden)
All dedicated automation SSH keys (such as the GitHub Deploy Key and isolated VLAN keys) are generated and backed up centrally inside **Vaultwarden (Bitwarden)**:

1. **Generate in Vaultwarden:** Open Vaultwarden -> **New Item -> SSH Key** to automatically generate a new **Ed25519** key pair (storing the private key, public key, and fingerprint securely in the vault).
2. **Distribute Public Key:**
   * Copy the **Public Key** from Vaultwarden into **GitHub -> `Homelab/homelab-ansible` -> Settings -> Deploy keys** (or into `~/.ssh/<DEPLOY_KEY>` on isolated VLAN hosts like `mail-server`).
3. **Import Private Key into Semaphore:**
   * Copy the **Private Key** from Vaultwarden into **Semaphore -> Key Store -> New Key** (`Type: SSH Key`).

### Known Hosts Fingerprint Pre-Population
To prevent interactive `Host key verification failed` prompts during automated runs, target host fingerprints are pre-populated into `~/.ssh/<DEPLOY_KEY>` on `100-semaphore`:

```bash
ssh-keyscan -H github.com apptainer.example.com unifi-controller.example.com proxy.example.com buntuvm.example.com pbs-primary.example.com pbs-secondary.example.com mail-server.example.com pve-node-01.example.com pve-node-02.example.com pve-node-03.example.com >> ~/.ssh/known_hosts
```

---

## 4. Onboarding a New VM or LXC
1. Join the new Debian/Ubuntu host to **Authentik LDAP / SSSD** (confirming `labuser` resolves via `id labuser` and has `sudo` rights).
2. Scan its SSH host fingerprint from `100-semaphore`:
   ```bash
   ssh-keyscan -H <hostname>.example.com >> ~/.ssh/known_hosts
   ```
3. Add the host under the appropriate wave group in Semaphore's **Inventory**.