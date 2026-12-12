# Offensive Security Intro

Beginner notes from practicing ethical hacking in a safe, legal lab environment on TryHackMe.

## What I Practiced

- **Task 1 — Think like a Hacker:** Simulating attacker actions to find weaknesses before malicious hackers do.
- **Task 2 — Starting the Lab:** Opened the simulated desktop and `FakeBank` web app, noting bank account number `8881`.
- **Task 3 — Find Hidden Pages:** Ran `dirb http://fakebank.thm` in the terminal (`+` lines show discovered URLs alongside `/images`).
- **Task 4 — Attack the Admin Page:** Found the hidden admin page, deposited `$2000` or more into account `8881`, and checked for the green pop-up message on the account page.

## Notes & Checks

- **Account number used:** `8881`
- **Scan command:** `dirb http://fakebank.thm`