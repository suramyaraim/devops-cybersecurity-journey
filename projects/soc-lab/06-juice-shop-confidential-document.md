# 6. Juice Shop: Confidential Document

**Date:** 30 December 2026
**Difficulty:** 1 star
**Goal:** Find a private document that the shop exposes by mistake.

> This page gives hints, not the final answer, so you can try the challenge yourself.

## Idea

A link to one public file also reveals the folder it is stored in. If the server allows it, opening only the folder shows every file inside. This is called a **directory listing**.

## Hints

1. Look for a page that describes the company, and find a link to a document in its text.
2. Hold the mouse over the link and read the full address at the bottom of the browser.
3. Remove the file name and open only the folder.
4. Read the file names. Which one sounds like private business plans?

## Why it matters

Private files in a public folder can be read by anyone who finds the address. In a real company, this could expose business plans, backups or customer data. OWASP Juice Shop groups this under **Sensitive Data Exposure**.

**How to fix it**

- Turn off directory listing on the web server.
- Keep private files outside public folders.
- Check on the server that the user is allowed to open each file.
- Review public folders regularly for files that should not be there.

## What I learned

- An address can reveal how a site's files are organised.
- One public link can lead to files that were never meant to be shared.
- Opening private files on a real site without permission can be illegal, so I only practise this in my lab.
