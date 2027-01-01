# Page 2: Proxmox Host Post-Install Tweaks

# Proxmox Host Post-Install Tweaks

## Overview
Standardizes APT repositories, removes the enterprise subscription nag banner, and ensures essential management utilities are installed across all three Proxmox VE cluster nodes (`pve-node-01`, `pve-node-02`, `pve-node-03`).

---

## Playbook (`playbooks/proxmox-post-install.yml`)

```yaml
---
- name: Apply standard Proxmox VE post-install configuration
  hosts: proxmox_nodes
  become: true
  tasks:
    - name: Disable enterprise Proxmox VE repository
      ansible.builtin.file:
        path: /etc/apt/sources.list.d/pve-enterprise.list
        state: absent

    - name: Disable enterprise Ceph repository
      ansible.builtin.file:
        path: /etc/apt/sources.list.d/ceph.list
        state: absent

    - name: Enable Proxmox VE no-subscription repository
      ansible.builtin.apt_repository:
        repo: "deb http://proxmox.com {{ ansible_distribution_release }} pve-no-subscription"
        filename: pve-no-subscription
        state: present

    - name: Disable legacy unattended-upgrades service and timers
      ansible.builtin.systemd:
        name: "{{ item }}"
        state: stopped
        enabled: false
      loop:
        - unattended-upgrades
        - apt-daily.timer
        - apt-daily-upgrade.timer
      ignore_errors: true

    - name: Install baseline host diagnostic utilities
      ansible.builtin.apt:
        name:
          - htop
          - curl
          - net-tools
          - vim
        state: present
        update_cache: true
```