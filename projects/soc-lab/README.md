# Red Team / Blue Team Home Lab

A practice lab in Oracle VirtualBox on a Windows 11 laptop. I attack vulnerable machines from Kali Linux and learn to detect those attacks from a defender machine.

## Planned design

| Machine | Role | Status |
|---|---|---|
| Kali Linux | Attacker | Installed |
| Metasploitable 2 | Vulnerable target | Installed |
| OWASP Juice Shop | Vulnerable web app (runs inside Kali) | Installed |
| DVWA | Vulnerable web app | Planned |
| Ubuntu Server (Wazuh, Suricata) | Defender | Planned |
| Windows VM | Target / endpoint | Planned |

**Network rules**

- Vulnerable machines stay on an isolated VirtualBox network, away from the internet and the home network.
- NAT is used only when a machine needs internet access for updates.
- Only 2 or 3 machines run at the same time, because the laptop has a 4-core CPU.

## Progress

- [x] Check VirtualBox and virtualization on the host
- [x] Install Kali Linux
- [x] Finish Kali updates and take a clean snapshot
- [x] Build the isolated lab network
- [x] Add Metasploitable and run a first scan
- [x] Add Juice Shop
- [ ] Add DVWA
- [ ] Add the Ubuntu defender with Wazuh and Suricata
- [ ] Add the Windows VM
- [ ] Run attack and detection exercises, then write up the findings

## Notes

1. [Kali Linux setup](01-kali-setup.md)
2. [Isolated lab network](02-lab-network.md)
3. [Metasploitable and first scan](03-first-scan.md)
4. [OWASP Juice Shop basics](04-juice-shop-basics.md)
