# 13. Offline Password Cracking: Online vs Offline Speed

**Date:** 30 December 2026
**Goal:** Compare guessing passwords against a live service with cracking stolen hashes offline.

## The experiment

The same 14-million-password list (rockyou) was used two ways against the lab.

| Attack | Tool | Target | Speed | Time for full list |
|---|---|---|---|---|
| Online | Hydra | live FTP login | ~320 tries/min | about 31 days |
| Offline | John the Ripper | a stolen hash | thousands+/sec | under 1 second |

Online guessing is slow because every attempt needs a network round-trip, and the server can block it. Offline cracking runs locally on the attacker's machine with nothing to stop it.

## Offline crack, step by step

```bash
# Pretend this hash was stolen from a database
echo -n 'superman' | md5sum | awk '{print $1}' > h.txt

# Crack it with the full wordlist
john --format=raw-md5 --wordlist=/usr/share/wordlists/rockyou.txt h.txt

# Show the result
john --show --format=raw-md5 h.txt
```

Hashcat does the same, using the GPU:

```bash
hashcat -m 0 -a 0 h.txt /usr/share/wordlists/rockyou.txt
hashcat -m 0 h.txt --show
```

## Why it matters

Once an attacker steals a password database, weak passwords fall almost instantly. The defence is to make each guess expensive.

**How to defend**

- Store passwords with a slow, salted algorithm such as **bcrypt**, **scrypt** or **Argon2**, never plain MD5 or SHA-1.
- A **salt** (random value per password) stops attackers reusing precomputed results.
- Encourage long, unique passwords and MFA so a cracked hash is less useful.
- Protect the database so it cannot be stolen in the first place.

## What I learned

- Online brute force is usually too slow to succeed, which is why rate limiting works.
- Offline cracking is extremely fast, which is why how passwords are stored matters so much.
- The storage choice (fast MD5 vs slow bcrypt) decides how long stolen hashes resist cracking.
