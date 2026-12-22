# Page 2: Ansible Ad-Hoc Command Cheat Sheet

## Overview
Ad-hoc commands allow quick one-line checks across the fleet directly from the `100-semaphore` console without writing a full playbook.

> **Note:** Because Semaphore stores inventories in SQLite rather than `/etc/ansible/hosts`, pass `-i <host1>,<host2>,` (with a trailing comma) and `-u <your_ldap_username>` when running ad-hoc CLI commands from `100-semaphore`.

---

## 1. Connectivity & Uptime Checks
* **Test SSH & Python reachability (`ping` module):**
  ```bash
  ansible all -i apptainer.example.com,unifi-controller.example.com, -u <your_ldap_username> -m ping
  ```
* **Check system uptime and load across Proxmox nodes:**
  ```bash
  ansible all -i pve-node-01.example.com,pve-node-02.example.com,pve-node-03.example.com, -u <your_ldap_username> -a "uptime"
  ```

---

## 2. Package, Kernel & Reboot Status
* **Check if any host has `/var/run/reboot-required` pending:**
  ```bash
  ansible all -i apptainer.example.com,unifi-controller.example.com,buntuvm.example.com, -u <your_ldap_username> -m stat -a "path=/var/run/reboot-required"
  ```
* **Check active running kernel version across Proxmox & PBS nodes:**
  ```bash
  ansible all -i pve-node-01.example.com,pve-node-02.example.com,pve-node-03.example.com,pbs-primary.example.com,pbs-secondary.example.com, -u <your_ldap_username> -a "uname -r"
  ```
* **Check root filesystem disk usage (`df -h /`):**
  ```bash
  ansible all -i apptainer.example.com,unifi-controller.example.com,buntuvm.example.com, -u <your_ldap_username> -a "df -h /"
  ```

---

## 3. Service & Timer Verification
* **Verify `unattended-upgrades` and `apt-daily` timers remain disabled:**
  ```bash
  ansible all -i apptainer.example.com,unifi-controller.example.com,buntuvm.example.com, -u <your_ldap_username> -b -a "systemctl is-active unattended-upgrades apt-daily.timer apt-daily-upgrade.timer"
  ```
* **Verify `qemu-guest-agent` is active on VMs:**
  ```bash
  ansible all -i apptainer.example.com,unifi-controller.example.com,buntuvm.example.com, -u <your_ldap_username> -b -a "systemctl is-active qemu-guest-agent"
  ```