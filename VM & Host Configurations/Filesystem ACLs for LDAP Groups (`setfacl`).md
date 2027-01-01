# Filesystem ACLs for LDAP Groups (`setfacl`)

## Overview
This guide documents how to use **POSIX Access Control Lists (`acl`)** on Debian/Ubuntu VMs (`docker-host`, etc.) to grant centralized Authentik/SSSD groups (`ldapadmins`) read/write access to container-owned directories without altering primary `UID:GID` ownership or triggering `sudo` prompts over SFTP.

---

## Why Use POSIX ACLs Instead of `chown` / `chgrp`?
* **Preserves Container Ownership:** Docker applications like Nextcloud enforce strict primary ownership (`1000:1000`) and `0770` permissions on their data directories. Changing group ownership directly via `chgrp` often gets overwritten when the container creates new files or updates.
* **Seamless SFTP Administration:** Applying a recursive and default POSIX ACL grants `ldapadmins` full access via [Termix Web UI](https://<service>.example.com) SFTP while keeping the container's native `UID:GID` intact.
* **Automatic Inheritance:** Setting a default ACL (`-d`) on directories ensures any new files or folders created by the container in the future automatically inherit `ldapadmins` permissions.

---

## Step 1: Install the `acl` Package
Install the `acl` utilities (`getfacl` / `setfacl`) on the target host:

```bash
sudo apt update && sudo apt install -y acl
```

---

## Step 2: Verify SSSD Group Resolution
Confirm the host resolves the `ldapadmins` group from [Authentik](https://<service>.example.com) via SSSD before applying rules:

```bash
getent group ldapadmins
```

---

## Step 3: Apply Recursive & Default ACLs
Use `setfacl` to grant read/write/execute (`rwX`, where capital `X` sets execute only on directories) to both existing files and newly created directories:

```bash
# 1. Grant recursive rwX access to existing files and directories
sudo setfacl -R -m g:ldapadmins:rwX <target-directory>

# 2. Set default inheritance ACL on all directories for future files/folders
sudo find <target-directory> -type d -exec setfacl -d -m g:ldapadmins:rwX {} +
```

---

## Step 4: Verify Effective Permissions
Inspect the directory ACLs to verify both active and default entries are present:

```bash
getfacl <target-directory>
```
*(Look for `group:ldapadmins:rwx` and `default:group:ldapadmins:rwx` alongside the standard `user::` and `group::` entries.)*

---

## Active Host Implementations

| Host | Directory | Purpose | Container Owner |
| :--- | :--- | :--- | :--- |
| `docker-host` (`VM 117`) | `/dir/cloud-storage/data` | Enables `ldapadmins` file-level SFTP restores via [Termix Web UI](https://<service>.example.com) without `sudo` prompts. *See ([Nextcloud → File-Level Restore](https://<service>.example.com/books/nextcloud/page/restore-procedures-file-level))* | `1000:1000` (`tester` / `abc`) |