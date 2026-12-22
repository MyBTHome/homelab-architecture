# Page 1: Replacing unattended-upgrades

## Overview
Prior to centralizing patching in Semaphore UI, individual hosts ran local `unattended-upgrades` and `apt-daily` systemd timers. Those background timers were permanently disabled across the entire fleet so:
1. Background package locks (`/var/lib/dpkg/lock-frontend`) never collide with Semaphore's 11:00 PM maintenance waves.
2. Unexpected automatic reboots never occur outside the designated day-by-day schedule.
3. All upgrade logs and reboot statuses are reported centrally via email.

---

## Decommissioning Playbook (`playbooks/disable-unattended-upgrades.yml`)
Run this playbook against any newly provisioned Debian/Ubuntu VM or LXC (as well as `dns-primary` / `dns-secondary` if ever powered back on):

```yaml
---
- name: Permanently disable unattended-upgrades across all Debian/Ubuntu systems
  hosts: all
  become: true
  tasks:
    - name: Stop and disable unattended-upgrades systemd service
      ansible.builtin.systemd:
        name: unattended-upgrades
        state: stopped
        enabled: false
      ignore_errors: true

    - name: Stop and disable apt-daily and apt-daily-upgrade systemd timers
      ansible.builtin.systemd:
        name: "{{ item }}"
        state: stopped
        enabled: false
      loop:
        - apt-daily.timer
        - apt-daily-upgrade.timer
      ignore_errors: true

    - name: Disable APT periodic auto-upgrades in /etc/apt/apt.conf.d/20auto-upgrades
      ansible.builtin.copy:
        dest: /etc/apt/apt.conf.d/20auto-upgrades
        content: |
          APT::Periodic::Update-Package-Lists "0";
          APT::Periodic::Unattended-Upgrade "0";
        owner: root
        group: root
        mode: '0644'
```

---

## Verification Command
To confirm timers are inactive on any host:
systemctl status unattended-upgrades apt-daily.timer apt-daily-upgrade.timer
```