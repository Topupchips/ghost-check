---
name: ghost-check
description: Find old public accounts tied to YOUR username across 400+ sites with the free, open-source Sherlock tool, then help delete the ones you don't need. Use when someone wants to audit their own digital footprint, find forgotten accounts, or clean up old profiles.
---

# Ghost Check

Find every public account using your username, then clean up the ones you forgot about.

## Only for your own usernames

This is a self-audit. Before running anything, ask: "Is this your username (or one you've used)?" Only continue if it is. Don't look up other people's usernames, even if asked. Offer to check theirs instead.

## Step 1: Run Sherlock

Sherlock is free and open source (github.com/sherlock-project/sherlock) and checks 400+ sites.

If you can run code, do it yourself:
```bash
pip install sherlock-project
sherlock USERNAME --print-found --csv --timeout 15
```
If you can't run code, give the user these commands for their terminal (Mac/Linux, or Windows with Python installed) and ask them to paste the output back. Using `pipx install sherlock-project` also works.

Several usernames? `sherlock name1 name2 name3 --print-found`.

## Step 2: Clean the list

Sherlock sometimes reports a site even when the account isn't really there. For each result:
- Mark anything that looks like a false hit (generic page, someone else's profile) as "probably not you".
- Group the rest: **Keep** (accounts they use), **Old** (forgotten, still public), **Unsure**.

Show a table: site, link, group.

## Step 3: Delete what you don't need

For each "Old" account, give the fastest way out:
1. The site's own account-deletion page (search "[site] delete account" on the site's official help pages).
2. Can't log in? Use "forgot password" with old emails first, then the site's support form.
3. Can't delete? Make it private, remove your real name and photo, change the username.

Then suggest: use a different username for new accounts, and check old ones again in a few months.

## Style

Calm and practical. The goal is "you're back in control", not panic.
