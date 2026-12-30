# 7. Juice Shop: Zero Stars

**Date:** 30 December 2026
**Difficulty:** 1 star
**Goal:** Send a rating of zero, even though the feedback form does not allow it.

> This page gives hints, not the final answer, so you can try the challenge yourself.

## Idea

The form keeps its **Submit** button switched off until a rating is chosen. But the form runs in the user's own browser, where the user can change it. The important question is whether the server checks the rating too.

## Hints

1. Open **Customer Feedback**, write a comment and solve the CAPTCHA. Leave the rating alone.
2. Right-click the grey **Submit** button and choose **Inspect**.
3. Look for the parts of the button's code that mean "switched off".
4. Think about what happens if they are removed.

## Problem and fix

| Problem | Cause | Fix |
|---|---|---|
| The CAPTCHA answer was wrong | I did the sum in the wrong order | Multiply before adding |

## Why it matters

The shop trusted the browser to block a bad value. This is **improper input validation**. In a real shop, the same mistake could allow a negative quantity or a changed price.

**How to fix it**

- Check every value on the server. Here, only accept whole numbers from 1 to 5.
- Reject anything outside the allowed values and return a clear error.
- Use checks in the browser only to help users, never as the security control.

## What I learned

- **Client-side** checks run in the browser and can be changed by the user.
- **Server-side** checks are the ones that protect the application.
