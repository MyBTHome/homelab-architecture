# Page 3: Baseline Linux Hardening & Users

## Overview
Applies consistent baseline configuration to newly deployed Debian/Ubuntu VMs and LXCs so they integrate immediately into the Homelab environment:
* Sets local timezone to `America/Chicago`
* Installs `qemu-guest-agent` (for clean Proxmox IP reporting and graceful shutdowns)
* Disables `unattended-upgrades` timers in favor of Semaphore's 11:00 PM maintenance waves
* Enforces SSH key-only authentication (`PasswordAuthentication no`, `PermitRootLogin prohibit-password`) while preserving **Authentik LDAP / SSSD** (`<your_ldap_username>`) and SSH key access

---

## Playbook (`playbooks/baseline-hardening.yml`)

```yaml
---
- name: Apply baseline Linux configuration and SSH hardening
  hosts: all
  become: true
  tasks:
    - name: Set system timezone to America/Chicago
      community.general.timezone:
        name: America/Chicago

    - name: Install baseline utilities and QEMU guest agent
      ansible.builtin.apt:
        name:
          - qemu-guest-agent
          - curl
          - git
          - htop
          - ufw
        state: present
        update_cache: true

    - name: Enable and start qemu-guest-agent (VMs only)
      ansible.builtin.systemd:
        name: qemu-guest-agent
        state: started
        enabled: true
      when: ansible_virtualization_type != "lxc"
      ignore_errors: true

    - name: Disable unattended-upgrades and apt-daily timers
      ansible.builtin.systemd:
        name: "{{ item }}"
        state: stopped
        enabled: false
      loop:
        - unattended-upgrades
        - apt-daily.timer
        - apt-daily-upgrade.timer
      ignore_errors: true

    - name: Enforce SSH key-only authentication
      ansible.builtin.lineinfile:
        path: /etc/ssh/sshd_config
        regexp: "{{ item.regexp }}"
        line: "{{ item.line }}"
        validate: "/usr/sbin/sshd -t -f %s"
      loop:
        - { regexp: '^#?PasswordAuthentication', line: 'PasswordAuthentication no' }
        - { regexp: '^#?PermitRootLogin', line: 'PermitRootLogin prohibit-password' }
        - { regexp: '^#?PubkeyAuthentication', line: 'PubkeyAuthentication yes' }
      notify: Restart SSH

  handlers:
    - name: Restart SSH
      ansible.builtin.systemd:
        name: ssh
        state: restarted
```

> **Note:** Always verify **Authentik LDAP / SSSD** (`id <your_ldap_username>` and `AuthorizedKeysCommand` in `sshd_config`) or an authorized SSH key is active on a new host *before* running `baseline-hardening.yml` so `PasswordAuthentication no` does not lock out administrative access.