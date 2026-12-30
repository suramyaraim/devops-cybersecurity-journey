# 14. Burp Suite Basics

**Date:** 30 December 2026
**Goal:** Set up Burp Suite as an intercepting proxy and inspect real web traffic.

## What Burp Suite does

```text
Browser  -->  Burp (can pause and change the request)  -->  website
```

Burp sits between the browser and the site, so every request can be read, held, edited and resent. It is the standard tool for web application testing.

## Setup

1. Open **Burp Suite Community Edition** from the Kali menu.
2. Choose **Temporary project** and **Use Burp defaults**.
3. Go to **Proxy > Intercept** and make sure intercept is on.
4. Click **Open Browser** to use Burp's built-in browser (no manual proxy setup needed).
5. Browse to the target, for example `http://localhost:3000`.

## Key areas

| Tab | Use |
|---|---|
| Proxy > Intercept | Pause a request to read or change it before it is sent |
| Proxy > HTTP history | A record of every request and response |
| Repeater | Edit and resend a single request many times |
| Intruder | Automate many requests, such as password guessing |

## Reading a request

```text
GET /rest/products/search?q= HTTP/1.1
Host: localhost:3000
User-Agent: ...
```

- First line: the **method** (GET, POST), the **path**, and the protocol.
- The lines below are **headers**: extra information sent with the request.
- A **response** has a status code (200, 401, 404), its own headers, and the body.

## Why it matters

Every action in a web app is really an HTTP request. Buttons and forms only limit what a normal user can send. Burp lets a tester send anything, which is how flaws like injection and broken access control are found and confirmed.

**Defensive takeaway:** never trust that the browser will limit what reaches the server. Validate and authorise every request on the server side.

## What I learned

- An intercepting proxy shows the real traffic behind a web page.
- HTTP history gives a full, searchable record of a session.
- Repeater and Intruder turn a single captured request into a testing tool.
