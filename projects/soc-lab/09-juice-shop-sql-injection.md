# 9. Juice Shop: Login Admin (SQL Injection)

**Date:** 30 December 2026
**Difficulty:** 2 stars
**Goal:** Log in as the administrator without knowing the password.

> This page gives hints, not a walkthrough, so you can try the challenge yourself.

## Idea

To log a user in, the shop builds a database question from the email and password that were typed. If it pastes that text straight into the question, a user can change the question itself instead of answering it. This is **SQL injection**.

The login check is meant to ask: *is there a user with this email AND this password?* The attack makes the password part stop mattering.

## Hints

1. On the login page, put database syntax in the **email** field instead of an address.
2. A single quote can end the value the shop expected.
3. A condition that is always true changes the meaning of the query.
4. A SQL comment can remove the rest of the check, including the password.
5. The password field can contain anything.

## Why it matters

SQL injection can read, change or delete an entire database, including every user's details and password. It has caused some of the largest real-world breaches. OWASP lists it under **Injection**.

**How to fix it**

- Use **parameterized queries** (prepared statements) so input is always treated as data, never as part of the query.
- Validate and limit what input is accepted.
- Give the database account only the permissions it needs.
- Never build a query by joining strings of user input.

## What I learned

- Mixing user input into a command is the root cause of injection.
- The defence is to keep data and commands separate.
- Testing this on any system I do not own is a serious crime, so I only practise in my lab.
