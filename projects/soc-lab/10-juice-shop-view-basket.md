# 10. Juice Shop: View Basket (Broken Access Control)

**Date:** 30 December 2026
**Difficulty:** 2 stars
**Goal:** View another customer's shopping basket.

> This page gives hints, not a walkthrough, so you can try the challenge yourself.

## Idea

After login, the shop uses a basket ID number to decide which basket to show. If the server does not check that the basket belongs to the logged-in user, changing that number reveals someone else's basket. This is **Insecure Direct Object Reference (IDOR)**, a form of **broken access control**.

## Hints

1. Log in and add a product to your basket.
2. Open the browser's **Storage** tools and look in **Session Storage** for the basket ID.
3. Change the ID to a different number and reload the basket.

## Why it matters

When the server trusts a number from the browser without checking ownership, any user can reach other users' data by changing it. In a real app this could expose orders, messages or account details. OWASP ranks **Broken Access Control** as the number one web risk.

**How to fix it**

- On every request, check that the logged-in user owns or may access the object.
- Do this check on the server, not in the browser.
- Prefer identifiers that are hard to guess, but never rely on that alone.
- Deny by default, and allow only what each role needs.

## What I learned

- A hidden or guessable ID is not a security control.
- Access must be checked on the server for every request.
- IDOR is simple to perform but can expose large amounts of data.
