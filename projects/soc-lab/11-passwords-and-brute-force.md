# 11. Passwords and Brute Force

**Date:** 30 December 2026
**Goal:** Understand password attacks and practise them safely in the lab.

## Juice Shop: Password Strength (2 stars)

Logged in as the administrator using the account's own weak password (not SQL injection). The password was a short, predictable word-plus-digits combination that appears in common password lists.

**Lesson:** a predictable password gives no real protection, however secure the rest of the site is.

## Types of password attack

| Attack | How it works |
|---|---|
| Brute force | Try every possible combination |
| Dictionary | Try a list of common or leaked passwords |
| Credential stuffing | Reuse passwords leaked from other sites |
| Password spraying | Try one common password against many accounts |

**Online** attacks hit a live login and are slow and easy to block. **Offline** attacks run against a stolen file of password hashes and are fast, with nothing to stop them.

## Tools in Kali

| Tool | Use |
|---|---|
| Hydra | Online guessing against a live service (SSH, FTP, HTTP) |
| John the Ripper | Offline cracking of stolen hashes |
| Hashcat | Offline cracking, GPU-accelerated |
| rockyou.txt | 14 million leaked passwords, at `/usr/share/wordlists/` |

Example commands are kept for lab use only, against Metasploitable and local targets.

```bash
# Online, against the lab target only
hydra -l msfadmin -P /usr/share/wordlists/rockyou.txt ftp://10.10.10.101 -t 4

# Offline, cracking a sample hash
john --format=raw-md5 --wordlist=/usr/share/wordlists/rockyou.txt hash.txt
hashcat -m 0 -a 0 hash.txt /usr/share/wordlists/rockyou.txt
```

## How to defend

- Long, unique passwords, checked against known-leaked lists.
- Multi-factor authentication, so a password alone is not enough.
- Rate limiting and account lockout to stop online guessing.
- Strong, salted hashing (bcrypt) to slow offline cracking.

## Important

These tools are only ever used against systems I own or am authorised to test. Using them elsewhere is a crime.
