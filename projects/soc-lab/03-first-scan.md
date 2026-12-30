# 3. Metasploitable and First Scan

**Date:** 30 December 2026
**Goal:** Add a deliberately vulnerable machine to the isolated lab and list the services it exposes.

## Target setup

| Setting | Value |
|---|---|
| Machine | Metasploitable 2 |
| Memory / processors | 1024 MB / 1 |
| Network | Internal Network `labnet` only |
| Address | `10.10.10.101` |
| Restore point | Snapshot named **Clean target** |

The download's SHA-1 checksum matched the one published by SourceForge.

## Commands

```bash
# Find live machines on the lab network
nmap -sn 10.10.10.0/24

# Identify open ports and service versions, and save the result
nmap -sV 10.10.10.101 -oN metasploitable-scan.txt
```

## Result

23 of the 1000 TCP ports scanned were open.

| Finding | Ports | Risk | Fix |
|---|---|---|---|
| Unencrypted remote access | 23, 512, 513, 514 | Passwords and commands can be read on the network | Disable them and use SSH |
| Root shell open to the network | 1524 | Full control of the machine without a proper login | Remove it and rebuild the machine |
| Databases reachable from the network | 3306, 5432 | Exposes data and allows password guessing | Allow local or trusted addresses only |
| File sharing exposed | 21, 139, 445, 2049, 2121 | Files may be read or changed | Disable unused shares and restrict access |
| Remote desktop services exposed | 5900, 6000 | Remote control of the screen | Disable them or allow access only through a VPN |
| Very old software versions | 21, 22, 53, 80, 3306, 5432 and others | Known flaws that no longer receive fixes | Upgrade to supported versions |

These risks are based on the scan results. I have not tested each one.

## What I learned

- An open port means a program is listening for connections.
- Service versions show whether software is outdated.
- Every unnecessary service increases the **attack surface**.
- The main defences are to remove unused services, update software, encrypt remote access and use a firewall.
