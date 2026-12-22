# Page 4: Disk & Package Cleanup

# Disk & Package Cleanup

## Overview
Smaller LXC boot disks (such as `100-semaphore` at 30 GiB) and long-lived Linux VMs can gradually run out of storage due to cached `.deb` archives and superseded Linux kernel headers. Cleanup is automated inside every weekly patching run.

---

## 1. Automated `apt` Cleanup Tasks
Both `apt-update.yml` and `proxmox-update.yml` execute two built-in cleanup flags immediately after upgrading packages:

* **`autoremove: true`:** Removes orphaned library dependencies and old Linux kernel images/headers that are no longer needed by the active kernel.
* **`autoclean: true`:** Purges outdated `.deb` package files from `/var/cache/apt/archives/` that can no longer be downloaded or are superseded by newer versions.

```yaml
    - name: Remove unused dependency packages
      ansible.builtin.apt:
        autoremove: true
        autoclean: true
```

---

## 2. Control Node Maintenance (`100-semaphore`)
Because `100-semaphore` is provisioned with a compact 30 GiB root volume, periodically verify disk usage from the Proxmox shell or LXC console:

```bash
df -h /
du -sh /opt/semaphore/tmp /var/cache/apt/archives
```

* **Semaphore Temporary Clones (`/opt/semaphore/tmp`):** Semaphore clones `Homelab/homelab-ansible` into `/opt/semaphore/tmp` during task runs. If old temporary repositories accumulate over time, clean them safely while no tasks are running:
  ```bash
  rm -rf /opt/semaphore/tmp/*
  ```
* **Expanding Root Disk (If Needed):** In Proxmox VE, select **CT `100` (`semaphore`) -> Resources -> Root Disk -> Volume Action -> Resize** to add storage online without downtime.