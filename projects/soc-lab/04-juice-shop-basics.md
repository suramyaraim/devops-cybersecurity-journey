# 4. OWASP Juice Shop Basics

**Date:** 30 December 2026
**Goal:** Run a deliberately vulnerable web shop and learn how a browser and server talk during a login.

[OWASP Juice Shop](https://owasp.org/www-project-juice-shop/) is a practice app for learning web security legally.

## Setup

Run these in Kali:

```bash
sudo apt install -y docker.io
sudo docker run --rm -p 127.0.0.1:3000:3000 bkimminich/juice-shop
```

Then open `http://localhost:3000` in Firefox.

- `127.0.0.1` means only Kali itself can open the shop.
- `--rm` deletes the container when it stops, so accounts made in the shop are erased.
- Press **Ctrl + C** in the terminal to stop it.

## Exercise: watch a login

1. Register in the shop with a made-up email and password.
2. Press **F12** and open the **Network** tab.
3. Log in with the correct password, then log out and try a wrong one.
4. Click each `login` request and compare the results.

| Test | Method | Address | Status |
|---|---|---|---|
| Correct password | POST | `/rest/user/login` | `200 OK` |
| Wrong password | POST | `/rest/user/login` | `401 Unauthorized` |

## What it means for security

| Observation | Risk | Defence |
|---|---|---|
| The shop uses `http` | Logins can be read if they cross a network | Use HTTPS |
| A login token is returned after signing in | Anyone who steals it can act as the user | Protect tokens and make them expire |
| Failed logins return `401` | Many in a row can mean password guessing | Rate limits, MFA and alerts |

Login errors should not say whether the email or the password was wrong. Otherwise an attacker can find out which accounts exist. This is called **user enumeration**.

## What I learned

- **GET** asks the server for something. **POST** sends something to it.
- `200` means success, `304` means the saved copy is still valid, and `401` means the login was not accepted.
- Browser developer tools show much more than the page does.
