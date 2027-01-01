# LDAP & SSSD Setup (SSH & Sudo)

## Overview
This guide configures Debian/Ubuntu VMs and unprivileged LXC containers to authenticate SSH sessions against **Authentik LDAP** via **SSSD**, enforces key/certificate-only SSH access, and integrates with **Apache Guacamole** and **Cloudflare Access** browser-rendered SSH. When an authorized Authentik user logs in:
* **PAM (`mkhomedir`)** automatically creates their local `/home/<username>` directory on first login.
* **Sudoers** restores a clean `/etc/sudoers` baseline and grants passwordless `sudo` privileges to any member of the Authentik **`ldapadmins`** group via `/etc/sudoers.d/authentik-ldapadmins`.
* **SSHD** restores a clean `/etc/ssh/sshd_config` baseline, pulls user SSH public keys from Authentik via `sss_ssh_authorizedkeys`, accepts Guacamole's shared key (`/etc/ssh/guac_auth_keys`), and trusts Cloudflare Access short-lived SSH certificates if `/etc/ssh/ca.pub` is present.

---

## 1. Automated Deployment (Semaphore / Ansible)
1. **Prerequisite (`/etc/ssh/ca.pub`):** Generate a per-application SSH Service Credential in Cloudflare Zero Trust (**Access controls -> Service credentials -> SSH**) and paste its public key into `/etc/ssh/ca.pub` on the target host. *(The playbook includes a pre-flight check and will safely abort if `/etc/ssh/ca.pub` is missing.)*
2. In Semaphore, create a **Variable Group** named **`Authentik LDAP`** with the following **Extra Variables**:
   * **VARIABLES Tab (Extra Variables):**
     * `ldap_uri` (e.g., `ldaps://<service>.example.com:636`)
     * `ldap_search_base` (e.g., `dc=Homelab,dc=net`)
     * `ldap_user_search_base` (e.g., `ou=users,dc=Homelab,dc=net`)
     * `ldap_group_search_base` (e.g., `ou=groups,dc=Homelab,dc=net`)
     * `ldap_sudo_search_base` (e.g., `ou=sudoers,dc=ldap,dc=Homelab,dc=net`)
     * `ldap_access_filter` (e.g., `memberOf=cn=ldapadmins,ou=groups,dc=Homelab,dc=net`)
     * `ldap_bind_dn` (Service account DN, e.g., `cn=ldap,ou=users,dc=ldap,dc=Homelab,dc=net`)
     * `guac_ssh_pub_key` *(Optional — Guacamole SSH public key written to `/etc/ssh/guac_auth_keys`)*
     * `ldap_filter_groups` *(Optional — defaults to `root, nas`; override to `root` on any VM requiring local `nas` group ACLs)*
   * **SECRETS Tab (Extra Variables):**
     * `ldap_bind_password` (Service account token/password found under the `ldap` user in the Authentik Admin portal)
3. Create a Task Template pointing to `playbooks/configure-sssd.yml` against your target inventory (`Homelab Fleet`), attach the **`Authentik LDAP`** Variable Group, and run it *(use the **Limit** field to target a single host)*.
   * **Bootstrapping Brand-New Hosts:** Run the initial onboarding pass as `root` before `labuser` exists on the machine; all subsequent runs can execute as `labuser` with passwordless `sudo`.

---

## 2. Manual Setup & Standardization Reference (This is what the playbook does)

### Step 1: Install SSSD & Supporting Modules
```bash
sudo apt update && sudo apt install -y sssd sssd-ldap sssd-tools libpam-sss libnss-sss
```

### Step 2: Configure `/etc/sssd/sssd.conf`
Create the configuration file and populate it with your Authentik LDAP outpost details:

```bash
sudo nano /etc/sssd/sssd.conf
```

```ini
[nss]
filter_groups = root, nas
filter_users = root
reconnection_retries = 3

[sssd]
config_file_version = 2
reconnection_retries = 3
domains = authentik_ldap
services = nss, pam, ssh, sudo

[pam]
reconnection_retries = 3

[domain/authentik_ldap]
cache_credentials = True
id_provider = ldap
chpass_provider = ldap
auth_provider = ldap
access_provider = ldap
ldap_uri = <YOUR_LDAP_URI>

ldap_schema = rfc2307bis
ldap_search_base = <ldap variable group in Semaphore>
ldap_user_search_base = <ldap variable group in Semaphore>
ldap_group_search_base = <ldap variable group in Semaphore>

ldap_user_object_class = user
ldap_user_name = cn
ldap_group_object_class = group
ldap_group_name = cn

sudo_provider = ldap
ldap_sudo_search_base = <ldap variable group in Semaphore>

ldap_user_extra_attrs = sshPublicKey
ldap_user_ssh_public_key = sshPublicKey
ldap_user_gecos = name

# Filter logins to a specific group
ldap_access_order = filter
ldap_access_filter = <ldap variable group in Semaphore>

ldap_default_bind_dn = <ldap variable group in Semaphore>
ldap_default_authtok = <ldap variable group in Semaphore>

# Authentik does not define loginShell by default
default_shell = /bin/bash
```

> **Note on Unprivileged LXC Containers (`filter_groups = root, nas`):**
> Unprivileged Proxmox LXC containers map UIDs/GIDs `0–65535` by default. If a user belongs to any Authentik group with a GID above `65535` (such as `95559(nas)`), the Linux kernel rejects the `setgroups()` syscall during SSH login (`EINVAL`) and silently drops supplementary groups like `ldapadmins`. Filtering `nas` out in `[nss]` prevents this while keeping `ldapadmins` active.

Lock down file permissions (SSSD will refuse to start if permissions are too open), purge any stale LDB cache, and enable the service:

```bash
sudo chmod 0600 /etc/sssd/sssd.conf
sudo systemctl stop sssd && sudo rm -rf /var/lib/sss/db/* && sudo systemctl enable --now sssd
```

### Step 3: Enable Auto-Creation of Home Directories
Run `pam-auth-update` and check **Create home directory on login** (or run non-interactively):

```bash
sudo pam-auth-update --enable mkhomedir
```
[> *[Image placeholder: image-1797817464764.png]*](https://<service>.example.com/uploads/images/gallery/homelab-vm/image-1797817464764.png)

### Step 4: Configure Passwordless Sudo & Restore `/etc/sudoers`
Add the drop-in rule **first** via `visudo` so members of the Authentik `ldapadmins` group receive passwordless `sudo` before resetting `/etc/sudoers`:

```bash
sudo visudo -f /etc/sudoers.d/authentik-ldapadmins
```

Add the following line:
```text
# Allow members of Authentik group ldapadmins to execute any command
%ldapadmins ALL=(ALL) NOPASSWD: <REDACTED>
```

Ensure `/etc/sudoers` matches the clean Debian/Ubuntu default with `@includedir /etc/sudoers.d` at the very bottom (so nothing overrides `NOPASSWD`):
```text
Defaults        env_reset
Defaults        mail_badpass
Defaults        secure_path="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/snap/bin"
Defaults        use_pty

# User privilege specification
root    ALL=(ALL:ALL) ALL

# Members of the admin group may gain root privileges
%admin ALL=(ALL) ALL

# Allow members of group sudo to execute any command
%sudo   ALL=(ALL:ALL) ALL

# See sudoers(5) for more information on "@include" directives:
@includedir /etc/sudoers.d
```

### Step 5: Standardize `sshd_config` & Deploy Drop-In (`/etc/ssh/sshd_config.d/00-authentik-guac.conf`)
Deploy `/etc/ssh/guac_auth_keys` (`0644`), set `/etc/ssh/sshd_config` to a clean baseline with `Include /etc/ssh/sshd_config.d/*.conf` at the top, and add a high-priority drop-in configuration (`00-` ensures it wins over cloud-init drop-ins like `50-cloud-init.conf`):

1. **`/etc/ssh/sshd_config`:**
```text
Include /etc/ssh/sshd_config.d/*.conf

KbdInteractiveAuthentication no
UsePAM yes
X11Forwarding yes
PrintMotd no
AcceptEnv LANG LC_*
Subsystem sftp /usr/lib/openssh/sftp-server
```

2. **`/etc/ssh/sshd_config.d/00-authentik-guac.conf`:**
```bash
sudo nano /etc/ssh/sshd_config.d/00-authentik-guac.conf
```

```text
PermitRootLogin prohibit-password
TrustedUserCAKeys /etc/ssh/ca.pub
PubkeyAuthentication yes
AuthorizedKeysFile .ssh/authorized_keys /etc/ssh/guac_auth_keys
AuthorizedKeysCommand /usr/bin/sss_ssh_authorizedkeys
AuthorizedKeysCommandUser nobody
PasswordAuthentication no
KbdInteractiveAuthentication no
UsePAM yes
```

*(Note: Omit `TrustedUserCAKeys /etc/ssh/ca.pub` if `/etc/ssh/ca.pub` does not exist on the host yet.)*

Validate and reload SSH:
```bash
sudo sshd -t && sudo systemctl reload ssh
```

---

## 3. Verification & First Login
1. Confirm SSSD can resolve an Authentik user in the `ldapadmins` group:
   ```bash
   getent passwd <username>
   ```
   [> *[Image placeholder: image-1797817515044.png]*](https://<service>.example.com/uploads/images/gallery/homelab-vm/image-1797817515044.png)
2. Open a fresh SSH session as `<username>` (so PAM initializes the supplementary group token and `mkhomedir` creates `/home/<username>`) and verify `sudo` access:
   ```bash
   id && sudo -n true && echo "SUDO_OK"
   ```
   [> *[Image placeholder: image-1797817538043.png]*](https://<service>.example.com/uploads/images/gallery/homelab-vm/image-1797817538043.png)