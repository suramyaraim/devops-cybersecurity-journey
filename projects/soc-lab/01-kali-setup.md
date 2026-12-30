# 1. Kali Linux Setup

**Date:** 29 December 2026
**Goal:** Install Kali Linux as a permanent virtual machine to use as the attacker in my lab.

## Virtual machine settings

| Setting | Value | Why |
|---|---|---|
| Hypervisor | VirtualBox 7.2.24 | Runs the lab on top of Windows 11 |
| OS type | Debian (64-bit) | Kali is based on Debian |
| Memory | 8000 MB | Comfortable for the desktop and tools |
| Processors | 2 | Leaves CPU for the host and other machines |
| Disk | 80 GB, dynamically allocated | Only uses real space as it fills up |
| Video memory | 128 MB | Smoother desktop |
| Network | NAT | Internet access for updates |

## Steps

1. Downloaded the Kali 2026.4 installer ISO and checked its SHA-256 checksum against the official list.
2. Increased the virtual disk from 25 GB to 80 GB before installing.
3. Installed Kali using **Guided - use entire disk** and **All files in one partition**.
4. Kept the default software: Xfce desktop, top10 tools and default tools.
5. Installed the GRUB boot loader to `/dev/sda`, the virtual disk.
6. Set the time zone and updated the whole system:

   ```bash
   sudo timedatectl set-timezone Asia/Kolkata
   sudo apt update && sudo apt full-upgrade -y
   ```

7. Checked that no update was left half-installed. No output means everything is fine:

   ```bash
   sudo dpkg --configure -a
   ```

8. Took a VirtualBox snapshot named **Clean Kali - updated** as a restore point (30 December 2026).

## Problems and fixes

| Problem | Cause | Fix |
|---|---|---|
| A text-only list of languages appeared | The boot menu timed out and started the speech installer | Reset the machine and chose an installer from the menu |
| Only US time zones were listed | The location was set to United States | Changed the time zone after installation |

## Checks

- Kali starts from its own disk, with the installer disc removed.
- Files and settings are still there after closing and restarting the machine.

## What I learned

- A virtual machine has to be powered off before its hardware can be changed.
- "Use entire disk" inside a VM only affects the virtual disk, not the host.
- GRUB must be installed on the disk the system boots from.
- Checking a download's checksum shows that the file is complete and matches the official release.
