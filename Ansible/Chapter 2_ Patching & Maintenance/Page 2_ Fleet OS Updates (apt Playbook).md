# Page 2: Fleet OS Updates (apt Playbook)

## Overview
Homelab maintains two primary patching playbooks in `Homelab/homelab-ansible`:
* **`playbooks/apt-update.yml`:** Performs `safe` package upgrades on standard Debian/Ubuntu VMs (`monday_wave`, `wednesday_wave`, and `mail-server`).
* **`playbooks/proxmox-update.yml`:** Performs `dist-upgrade` operations on Proxmox VE hypervisors (`pve-node-01`, `pve-node-02`, `pve-node-03`) and Proxmox Backup Servers (`pbs-primary`, `pbs-secondary`) to properly handle Proxmox kernel and meta-package transitions.

Both playbooks require the **`SMTP Credentials`** Variable Group (`smtp_host`, `smtp_user`, `smtp_pass`) in Semaphore to deliver post-run HTML summary reports via Dynu SMTP (`STARTTLS` on port `587`).

---

## 1. Standard VM Playbook (`playbooks/apt-update.yml`)

```yaml
---
- name: Patch Debian/Ubuntu VMs, reboot if required, and email summary
  hosts: all
  become: true
  serial: 1
  tasks:
    - name: Update apt package cache
      ansible.builtin.apt:
        update_cache: true

    - name: Upgrade all installed packages
      ansible.builtin.apt:
        upgrade: safe
      register: apt_result

    - name: Remove unused dependency packages
      ansible.builtin.apt:
        autoremove: true
        autoclean: true

    - name: Check if a reboot is required
      ansible.builtin.stat:
        path: /var/run/reboot-required
      register: reboot_required_file

    - name: Reboot host if kernel/system update requires it
      ansible.builtin.reboot:
        msg: "Reboot initiated by Ansible after system updates"
        connect_timeout: 5
        reboot_timeout: 300
        pre_reboot_delay: 5
        post_reboot_delay: 15
      when: reboot_required_file.stat.exists

    - name: Send detailed patch summary email
      community.general.mail:
        host: "{{ smtp_host }}"
        port: 587
        username: "{{ smtp_user }}"
        password: <REDACTED> smtp_pass }}"
        secure: starttls
        from: "user@example.com"
        to: "user@example.com"
        subject: "[Ansible] {{ inventory_hostname }} Patch Report - Rebooted: {{ 'YES' if reboot_required_file.stat.exists else 'NO' }}"
        body: |
          Host: {{ inventory_hostname }}
          Rebooted: {{ 'YES' if reboot_required_file.stat.exists else 'NO' }}

          Upgraded Packages:
          {{ apt_result.stdout_lines | default(['No packages upgraded']) | join('\n') }}
      delegate_to: localhost
      become: false
```

---

## 2. Proxmox VE & PBS Playbook (`playbooks/proxmox-update.yml`)

```yaml
---
- name: Patch Proxmox VE & PBS nodes, reboot if required, and email summary
  hosts: all
  become: true
  serial: 1
  tasks:
    - name: Update apt package cache
      ansible.builtin.apt:
        update_cache: true

    - name: Run Proxmox dist-upgrade
      ansible.builtin.apt:
        upgrade: dist
      register: apt_result

    - name: Remove unused dependency packages
      ansible.builtin.apt:
        autoremove: true
        autoclean: true

    - name: Check if a reboot is required
      ansible.builtin.stat:
        path: /var/run/reboot-required
      register: reboot_required_file

    - name: Reboot node if kernel/system update requires it
      ansible.builtin.reboot:
        msg: "Reboot initiated by Ansible after Proxmox updates"
        connect_timeout: 5
        reboot_timeout: 600
        pre_reboot_delay: 10
        post_reboot_delay: 30
      when: reboot_required_file.stat.exists

    - name: Send detailed Proxmox patch summary email
      community.general.mail:
        host: "{{ smtp_host }}"
        port: 587
        username: "{{ smtp_user }}"
        password: <REDACTED> smtp_pass }}"
        secure: starttls
        from: "user@example.com"
        to: "user@example.com"
        subject: "[Proxmox Ansible] {{ inventory_hostname }} Patch Report - Rebooted: {{ 'YES' if reboot_required_file.stat.exists else 'NO' }}"
        body: |
          Proxmox Node / PBS: {{ inventory_hostname }}
          Rebooted: {{ 'YES' if reboot_required_file.stat.exists else 'NO' }}

          Upgraded Packages:
          {{ apt_result.stdout_lines | default(['No packages upgraded']) | join('\n') }}
      delegate_to: localhost
      become: false
```