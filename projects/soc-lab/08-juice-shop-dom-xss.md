# 8. Juice Shop: DOM XSS

**Date:** 30 December 2026
**Difficulty:** 1 star
**Goal:** Make the search box treat typed text as part of the page instead of plain text.

> This page gives hints, not the final answer, so you can try the challenge yourself.

## Idea

The search page shows the searched word back to the user. If the page builds itself from that word without making it safe, typed markup becomes part of the page. This is **cross-site scripting (XSS)**.

## Hints

1. Search for a normal word and notice the shop repeats it in the results title.
2. Try searching for simple markup, such as a heading tag, and watch whether it shows as text or takes effect.
3. The Score Board's **DOM XSS** entry gives the exact payload to use.

## Why it matters

If a site runs text that a user supplied, an attacker can craft a link that runs code in the victim's browser. Because the input here is part of the address, the attack can be delivered as a link.

What that code could do:

- Read the victim's session token and send it away.
- Perform actions as the victim.
- Change what the page shows.

**How to fix it**

- Show user input as text, never as markup (**output encoding**).
- Clean input that is allowed to contain formatting (**sanitization**).
- Add a **Content Security Policy** to limit what scripts a page may run.

## What I learned

- The **DOM** is the browser's live version of the page.
- Data and code must be kept separate.
- A link that carries input can trigger this, which is why unknown links are risky even to trusted sites.
