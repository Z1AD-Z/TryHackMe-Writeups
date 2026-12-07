# TryHackMe Advent of Cyber 2026 — Days 1–3

![TryHackMe Advent of Cyber 2026](./assets/alone127.0.0.1.png)

> Three completed Advent of Cyber challenges covering user account access, password security, OSINT, and phishing. This repository documents the objectives, concepts explored, and lessons learned while catching up with the event.

| Field | Value |
|---|---|
| Platform | [TryHackMe](https://tryhackme.com/) |
| Event | Advent of Cyber 2026 |
| Event start | December 1, 2026, at 4:00 PM GMT |
| Challenges documented | Days 1–3 |
| Progress | 3 challenges completed |
| Categories | Account Security / OSINT / Phishing / Social Engineering |
| Author | [Z1AD-Z](https://github.com/Z1AD-Z) |

---

## Table of Contents

1. [Overview](#1-overview)
2. [Progress](#2-progress)
3. [Day 1 — Who's Home?](#3-day-1--whos-home)
4. [Day 2 — Key Under the Mat](#4-day-2--key-under-the-mat)
5. [Day 3 — Gone Phishing](#5-day-3--gone-phishing)
6. [Key Lessons Across the First Three Days](#6-key-lessons-across-the-first-three-days)
7. [Documentation Scope](#7-documentation-scope)
8. [References](#8-references)

---

## 1. Overview

Advent of Cyber is TryHackMe's annual cybersecurity learning event, with a series of daily hands-on challenges. I joined the 2026 edition after it had already started, so I am working through the earlier rooms while catching up with the event schedule.

This README records my progress through the first three challenges. The focus is on the purpose of each room, the security concepts covered, and the main lessons taken from the exercises.

The first three days build across three important areas of security:

- **Identity and access:** understanding which users have access to a system.
- **Password security:** recognizing password-related risks and the value of MFA.
- **Email security:** identifying phishing attempts and the social engineering techniques behind them.

---

## 2. Progress

| Day | Challenge | Main topic | Status |
|---|---|---|---|
| 1 | [Who's Home?](#3-day-1--whos-home) | User accounts and system access | Completed |
| 2 | [Key Under the Mat](#4-day-2--key-under-the-mat) | Password attacks, OSINT, and MFA | Completed |
| 3 | [Gone Phishing – One Email. One Empty Town](#5-day-3--gone-phishing) | Phishing and social engineering | Completed |

---

## 3. Day 1 — Who's Home?

### Challenge Overview

| Field | Value |
|---|---|
| Day | 1 |
| Room | Who's Home? |
| Main area | User account security / access review |
| Status | Completed |
| LinkedIn post | [View Day 1 post](https://www.linkedin.com/feed/update/urn:li:activity:7535179367157530624/) |

### Objective

Investigate the user accounts associated with the workshop environment in Wareville and identify who — or what — has access to it.

### Focus Areas

- User account enumeration.
- Understanding which accounts have access to a system.
- Reviewing account access to identify an unexpected user.
- Recognizing the importance of regular access reviews.

### Investigation Summary

The challenge introduced the importance of knowing which accounts exist in an environment and understanding why those accounts have access. The investigation centered on reviewing user accounts and identifying an unexpected presence in the workshop environment.

### Key Takeaway

User accounts should be reviewed regularly. Removing or correcting unnecessary and unauthorized access helps reduce the risk of misuse and limits who can interact with a system.

---

## 4. Day 2 — Key Under the Mat

### Challenge Overview

| Field | Value |
|---|---|
| Day | 2 |
| Room | Key Under the Mat |
| Main areas | Password attacks / OSINT / authentication security |
| Status | Completed |
| LinkedIn post | [View Day 2 post](https://www.linkedin.com/feed/update/urn:li:activity:7535348512197111808/) |

### Objective

Understand how attackers can exploit weak passwords and publicly available information, and learn how stronger password practices and multi-factor authentication can improve account security.

### Focus Areas

- Password attacks and weak-password risks.
- Open Source Intelligence (OSINT).
- Password security practices.
- Multi-Factor Authentication (MFA).

### Challenge Summary

The room explored the relationship between information exposed publicly and the security of online accounts. It also highlighted why relying on a password alone may not provide sufficient protection and how MFA adds another layer to the authentication process.

### Key Takeaway

Use strong, unique passwords and enable MFA wherever it is available. Additional authentication factors can make unauthorized account access more difficult, even when a password has been exposed.

---

## 5. Day 3 — Gone Phishing

### Challenge Overview

| Field | Value |
|---|---|
| Day | 3 |
| Room | Gone Phishing – One Email. One Empty Town |
| Main areas | Phishing / social engineering / email security |
| Status | Completed |
| LinkedIn post | [View Day 3 post](https://www.linkedin.com/feed/update/urn:li:activity:7535414009940979712/) |

### Objective

Understand how phishing attacks use deceptive emails to manipulate users and potentially compromise their accounts or systems.

### Focus Areas

- Phishing techniques.
- Social engineering.
- Email analysis.
- Identifying suspicious or malicious links.
- Detecting deceptive domains.

### Challenge Summary

The challenge focused on recognizing suspicious email content and understanding how attackers use deception to encourage unsafe actions. It reinforced the need to inspect links and domains rather than trusting an email based only on its appearance or wording.

### Key Takeaway

Treat unexpected emails and links with caution. Check the sender, inspect URLs and domain names carefully, and avoid interacting with suspicious content. Awareness of social engineering is an important part of defending against phishing.

### Walkthrough

A detailed walkthrough covering the challenge, practical steps, and key takeaways has also been prepared separately.

---

## 6. Key Lessons Across the First Three Days

The first three challenges covered different stages of protecting an environment and its users:

1. **Know who has access.** Account reviews help identify unexpected or unnecessary access.
2. **Protect account credentials.** Strong password practices and MFA reduce the risk of account compromise.
3. **Question suspicious communication.** Email inspection and URL verification help identify phishing attempts before users interact with them.
4. **Security depends on both technology and people.** Technical controls matter, but user awareness and consistent security practices are also essential.

---

## 7. Documentation Scope

This README is a progress record and learning summary for Days 1–3. It documents the challenge objectives and topics based on the work completed so far.

It is **not yet a command-by-command technical walkthrough**. Exact commands, submitted answers, tool output, screenshots, and detailed investigation steps have not been added where they were not part of the notes used to prepare this document. They should be included only after recording them during the corresponding room, so the write-up remains accurate and reproducible.

---
## Repository Resources

- [Daily Documentation Index](./DAILY-FOLDERS.md) — Overview of all challenge folders and documentation progress.
- [Daily Write-up Template](./DAY-WRITEUP-TEMPLATE.md) — Reusable structure for technical challenge walkthroughs.

---

## 8. References

- [TryHackMe — Advent of Cyber 2026](https://tryhackme.com/adventofcyber26)
- [TryHackMe](https://tryhackme.com/)

---

> This repository is a personal learning record for educational purposes. Challenge names and materials belong to TryHackMe.