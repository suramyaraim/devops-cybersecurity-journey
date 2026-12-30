# 2. Isolated Lab Network

**Date:** 30 December 2026
**Goal:** Connect the lab machines to each other without exposing vulnerable targets to the internet or the home network.

## Design

```text
Internet -- Adapter 1 (NAT) -- Kali -- Adapter 2 (labnet) -- Targets
```

| Kali interface | VirtualBox network | Address | Purpose |
|---|---|---|---|
| `eth0` | NAT | `10.0.2.15` | Internet access for updates |
| `eth1` | Internal Network `labnet` | `10.10.10.100` | Private lab traffic |

Targets connect only to `labnet`, so they have no route to the internet or the home network.

## Steps

1. Powered off Kali and set **Adapter 2** to **Internal Network** with the name `labnet`.
2. Added a DHCP server for `labnet` from PowerShell on the host:

   ```powershell
   & "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" dhcpserver add --network=labnet --server-ip=10.10.10.1 --netmask=255.255.255.0 --lower-ip=10.10.10.100 --upper-ip=10.10.10.200 --enable
   ```

3. Created one network profile for each interface in Kali:

   ```bash
   sudo nmcli con add type ethernet ifname eth0 con-name internet connection.autoconnect-priority 10
   sudo nmcli con add type ethernet ifname eth1 con-name labnet connection.autoconnect-priority 10 ipv4.never-default yes
   sudo nmcli con up internet
   sudo nmcli con up labnet
   ```

## Problems and fixes

| Problem | Likely cause | Fix |
|---|---|---|
| `eth0` had no IPv4 address after adding the second adapter | Kali's existing network profile was used for `eth1`, leaving `eth0` without one | Created a separate profile for each interface |

## Checks

- `ip -br a` shows an address on both `eth0` and `eth1`.
- `ping -c 4 kali.org` returns 0% packet loss.

## What I learned

- **NAT** lets a machine reach the internet. An **Internal Network** only connects machines inside VirtualBox.
- **DHCP** gives each machine an IP address automatically.
- `ipv4.never-default` stops Kali from using the lab network as its route to the internet.
