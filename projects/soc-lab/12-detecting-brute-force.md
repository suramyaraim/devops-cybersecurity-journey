# 12. Detecting a Brute-Force Attack in Logs

**Date:** 30 December 2026
**Goal:** See the attacker's footprint from the defender's side by reading the target's logs.

This is the Blue Team view of the Hydra attack from the previous lesson.

## Where the evidence is (on the target)

Log into the target and read its authentication logs:

```bash
sudo tail -n 40 /var/log/auth.log     # all login attempts
sudo tail -n 40 /var/log/vsftpd.log   # the FTP service
sudo tail -f  /var/log/auth.log       # watch new events live
```

## What a brute force looks like

```text
vsftpd: pam_unix(ftp:auth): authentication failure; rhost=<attacker-ip> user=user
last message repeated 285 times
```

| Field | Meaning |
|---|---|
| `authentication failure` | One failed login guess |
| `rhost=` | The attacker's address |
| `user=` | The account being targeted |
| `repeated N times` | Many identical failures grouped together |

## The detection signal

- Many failed logins from one source in a short time.
- All targeting the same account or service.
- Often followed by one success, which means the account may be compromised.

## How a defender responds

- Block or rate-limit the attacker's address (firewall, fail2ban).
- Lock the account after repeated failures.
- Alert the security team.
- Check whether any attempt succeeded and, if so, treat the account as compromised.

## Link to tooling

A SIEM such as **Wazuh** reads these same logs automatically, counts the failures, and raises a brute-force alert without anyone watching by hand. This lesson is that process done manually, to understand what the tool is doing.

## What I learned

- Attacks leave evidence in logs.
- Reading `/var/log/auth.log` is a core defensive skill.
- The source address, target account and failure rate together identify a brute-force attempt.
