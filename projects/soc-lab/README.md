# Red Team / Blue Team Home Lab

A practice lab in Oracle VirtualBox on a Windows 11 laptop. I attack vulnerable machines from Kali Linux and learn to detect those attacks from a defender machine.

## How to follow along

These notes are written for beginners. Work through the pages under **Notes** in order.

- You need a computer with virtualization support, VirtualBox and enough free memory. This lab uses a laptop with 32 GB of RAM.
- Take a snapshot after each working stage, so you can go back if something breaks.
- Choose your own usernames and strong passwords, and never publish them.
- Keep vulnerable machines on the isolated network, and only test systems you own or have permission to test.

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
5. [Juice Shop: find the Score Board](05-juice-shop-score-board.md)
6. [Juice Shop: confidential document](06-juice-shop-confidential-document.md)
7. [Juice Shop: zero stars](07-juice-shop-zero-stars.md)
8. [Juice Shop: DOM XSS](08-juice-shop-dom-xss.md)
9. [Juice Shop: login admin (SQL injection)](09-juice-shop-sql-injection.md)
10. [Juice Shop: view basket (broken access control)](10-juice-shop-view-basket.md)
11. [Passwords and brute force](11-passwords-and-brute-force.md)
12. [Detecting a brute-force attack in logs](12-detecting-brute-force.md)
13. [Offline password cracking: online vs offline speed](13-offline-cracking.md)
14. [Burp Suite basics](14-burp-suite-basics.md)
15. [Full pentest: exploiting Metasploitable with Metasploit](15-pentest-metasploit.md)
16. [The pentest explained simply](15b-pentest-explained-simply.md)
