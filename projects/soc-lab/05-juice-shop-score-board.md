# 5. Juice Shop: Find the Score Board

**Date:** 30 December 2026
**Difficulty:** 1 star
**Goal:** Find a page that exists in the app but is not linked from any menu.

> This page gives hints, not the final answer, so you can try the challenge yourself.

## Idea

The browser downloads the shop's JavaScript code, including the list of its pages. A page that is missing from the menu can still be found in that code.

## Hints

1. Press **F12** and open the **Debugger** tab in Firefox.
2. Press **Ctrl + Shift + F** and use the **Find in files...** box to search for a word the page's address might contain.
3. If there are too many results, make the search more specific. Words in web addresses are often joined with a dash.
4. Look for `path:` followed by a page name.
5. Open it using the same address style as the other pages: `http://localhost:3000/#/page-name`

## Problem and fix

| Problem | Cause | Fix |
|---|---|---|
| "Phrase not found" | I used the page search bar, which only searches visible text | Used the **Find in files...** box in the Debugger |
| 71 results | The search word was too general | Searched for a more specific term |

## Why it matters

Hiding a page is not protection. This mistake is called **security through obscurity**.

**How to fix it**

- Check on the server whether the user is allowed to see the data, every time.
- Treat all code sent to the browser as public.
- Never put passwords, keys or secrets in browser code.

## What I learned

- Anyone can read the code a website sends to the browser.
- Narrowing down a search is an important part of testing.
