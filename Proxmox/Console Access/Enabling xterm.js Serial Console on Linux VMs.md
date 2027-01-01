# Enabling xterm.js Serial Console on Linux VMs

## Overview
Proxmox's default **NoVNC** graphical console does not support clipboard copy/paste or scrollback buffers. Adding a virtual serial port (`serial0`) enables **`xterm.js`**, providing full copy/paste, scrolling, and browser-based terminal access even when a VM's network interface or SSH is down.  It's the equivelant of being locally connected with a keyboard, mouse and monitor to the machine.

---

## Step 1: Add a Serial Port in Proxmox VE
> **Cold Boot Required**
> Adding virtual hardware requires a full **Shutdown -> Start** cycle. A guest OS `reboot` does not attach pending hardware changes (shown in orange text).

1. Shut down the target VM cleanly (`sudo shutdown -h now` or click **Shutdown** in [Proxmox Admin Portal](https://<service>.example.com)).
2. In the Proxmox Web UI, select the VM and go to **Hardware**.
3. Click **Add -> Serial Port**.
4. Leave the port set to **`0`** (`serial0`) and click **Add**.
5. Click **Start** to power the VM back on.

---

## Step 2: Configure Linux Guest OS (Ubuntu / Debian)
1. Open the VM console via SSH or **Console -> NoVNC** (`just this one time to enable the serial port`) and enable the serial getty service:
   ```bash
   sudo systemctl enable --now user@example.com
   ```

2. *(Optional — Recommended for Boot Logs & Login Prompt)* Configure GRUB to output to both VGA (`tty0`) and the serial console (`ttyS0`):
   ```bash
   sudo nano /etc/default/grub
   ```
   Update `GRUB_CMDLINE_LINUX_DEFAULT`:
   ```text
   GRUB_CMDLINE_LINUX_DEFAULT="quiet console=tty0 console=ttyS0,115200"
   ```
   Apply the GRUB change and reboot:
   ```bash
   sudo update-grub && sudo reboot
   ```

---

## Step 3: Connect via `xterm.js`
1. In the Proxmox Web UI, click the dropdown arrow next to **`>_ Console`** in the top-right corner of the VM view.
2. Select **`xterm.js`**.
3. If the terminal appears blank on initial connection, press **`Enter`** once or twice to display the login prompt.
4. [> *[Image placeholder: image-1798822942728.png]*](https://<service>.example.com/uploads/images/gallery/homelab-vm/image-1798822942728.png)