# Advent of Cyber 2 — Day 1: A Christmas Crisis

```
+----------------------------------------------------------+
|            THE BEST FESTIVAL COMPANY NETWORK             |
|                                                            |
|   [Attacker] --> [New VPN] --> [Control Panel Web App]    |
|                                      |                     |
|                                      v                     |
|                         Auth Cookie (hex-encoded JSON)     |
|                         { company, username }              |
|                                      |                     |
|                     Forged "username": "santa"              |
|                                      |                     |
|                                      v                     |
|                 Full Admin Access to Christmas Services    |
+----------------------------------------------------------+
```

| Field | Details |
| :--- | :--- |
| **Platform** | TryHackMe |
| **Event** | Advent of Cyber 2 |
| **Room / Day** | Day 1 — A Christmas Crisis |
| **Category** | Web Exploitation |
| **Tags** | HTTP, Cookies, Authentication Bypass |
| **Difficulty** | Beginner |
| **Target Role** | Elf McEager (The Best Festival Company) |
| **Author** | ZIAD Z. ([Z1AD-Z](https://github.com/Z1AD-Z)) |

---

## Table of Contents

- [Storyline & Objective](#storyline--objective)
- [Key Concepts](#key-concepts)
- [Recon](#recon)
- [Walkthrough](#walkthrough)
  - [Task 1 — Register & Log In](#task-1--register--log-in)
  - [Task 2 — Inspect the Cookie](#task-2--inspect-the-cookie)
  - [Task 3 — Decode the Cookie](#task-3--decode-the-cookie)
  - [Task 4 — Forge Santa's Cookie](#task-4--forge-santas-cookie)
  - [Task 5 — Restore Santa's Services](#task-5--restore-santas-services)
- [Root Cause Analysis](#root-cause-analysis)
- [Remediation / Defensive Takeaways](#remediation--defensive-takeaways)
- [Quick Reference Summary](#quick-reference-summary)
- [Lessons Learned](#lessons-learned)

---

## Storyline & Objective

The Best Festival Company recently deployed a new VPN to lock down its infrastructure. Despite this, an attacker bypassed authentication on the company's internal **Control Panel** web application and disabled Santa's schedule dashboard, putting Christmas itself at risk.

As **Elf McEager**, the objective is to:

1. Investigate the Control Panel web application.
2. Understand how session cookies are generated and stored.
3. Identify the weakness in the cookie's design.
4. Forge a valid session cookie for the `santa` account.
5. Use the forged session to restore the disabled services.

This room is a practical introduction to **broken authentication** caused by storing trust decisions (like a username) directly inside client-controlled data, instead of relying on a server-side, opaque session identifier.

---

## Key Concepts

### 1. HTTP Cookies
Cookies are small pieces of data a server asks the browser to store and resend with every subsequent request to that domain. Applications commonly use them to track:

- **Sessions** — whether a user is currently logged in.
- **Authentication state** — which account a request belongs to.
- **Preferences** — UI settings, language, theme, etc.

Because cookies live in the browser, they are fully visible and editable by the end user via Developer Tools — they should never be trusted as a source of truth for privileged data.

### 2. Weak Session Encoding (Hex)
A well-designed session cookie should be an **opaque, high-entropy, random token** (e.g., `a3f9c1e7b2d84f0a...`) that the server maps to a session record in its own database. It should reveal nothing about the user by itself.

In this room, the `auth` cookie instead stores a **predictable, human-readable structure** (JSON containing the company name and username), encoded only in hexadecimal — not encrypted, not signed, and not random. Hex encoding is reversible with trivial, publicly available tools, so this provides **zero real protection**: it only obscures the data from a casual glance.

Because the server trusts whatever username is embedded in the decoded cookie, anyone who can edit the cookie can **become any user**, including an administrator — without ever knowing a password.

---

## Recon

Basic reconnaissance on the target machine confirms the exposed web service before interacting with it in the browser.

```bash
nmap -sV -sC <MACHINE_IP>
```

Expected relevant result: an HTTP service (typically port 80) hosting the Control Panel login/registration page.

---

## Walkthrough

### Task 1 — Register & Log In

1. Navigate to the target machine's IP address in the browser:

   ```text
   http://<MACHINE_IP>
   ```

2. Click **Register**, create a new account (e.g., `test` / `password`), and log in.
3. On success, you're redirected to the **Control Panel**, showing the current status of Santa's services (some disabled).

### Task 2 — Inspect the Cookie

1. Open Developer Tools: `F12` or `Ctrl + Shift + I`.
2. Go to:
   - **Firefox:** Storage tab → Cookies
   - **Chrome:** Application tab → Cookies
3. Locate the cookie named `auth`.

| Property | Value |
| :--- | :--- |
| Cookie name | `auth` |
| Format | Hexadecimal-encoded string |

### Task 3 — Decode the Cookie

The cookie's value can be decoded locally using `xxd` or an online tool like CyberChef (From Hex).

```bash
echo -n "<AUTH_COOKIE_VALUE>" | xxd -r -p
```

Decoded output reveals a JSON-like structure containing the company name and the logged-in username:

```json
{"company":"The Best Festival Company", "username":"<your_username>"}
```

This confirms the server is trusting a value that originates entirely from the client.

### Task 4 — Forge Santa's Cookie (Authentication Bypass)

1. Replace the username field with `santa`:

   ```json
   {"company":"The Best Festival Company", "username":"santa"}
   ```

2. Re-encode the modified string back into hexadecimal:

   ```bash
   echo -n '{"company":"The Best Festival Company", "username":"santa"}' | xxd -p | tr -d '\n'
   ```

3. In Developer Tools, overwrite the `auth` cookie's value with this new hex string.
4. Refresh the page (`F5`).

> Note: only the bytes corresponding to the username portion need to change inside the original cookie string if you prefer a surgical edit rather than re-encoding the whole payload.

### Task 5 — Restore Santa's Services

Once authenticated as `santa`, the Control Panel grants administrative access. From here:

1. Review the dashboard — several of Santa's services are shown as disabled.
2. Activate each disabled service.
3. Confirm all services report as active/running to complete the day's objective and save Christmas.

---

## Root Cause Analysis

| Weakness | Why It Matters |
| :--- | :--- |
| Username stored client-side in the cookie | The server never independently verifies *who* is making the request — it just reads what the cookie claims |
| Hex encoding instead of encryption/signing | Hex is a reversible encoding, not a security control; it provides no confidentiality or integrity |
| No server-side session store | There is no way to invalidate, expire, or tie a session to a specific authenticated login event |
| No integrity check on cookie contents | The server cannot detect that the cookie was tampered with, since there is no signature (e.g., HMAC) to validate |

---

## Remediation / Defensive Takeaways

- **Never rely on client-side data for authentication.** Do not trust usernames, roles, or permissions stored directly inside cookies — the client can always modify them.
- **Use opaque session tokens.** Generate long, cryptographically random session IDs and map them server-side to the corresponding user account in a session store or database.
- **Sign or encrypt cookies if stateless.** If session state must live in the cookie itself, use a proven standard like JWT with a strong HMAC/RSA signature, or an encrypted session store, so tampering is detectable or impossible.
- **Set cookie security flags.** Enable `HttpOnly` (blocks JavaScript access, mitigating XSS-based theft), `Secure` (cookie only sent over HTTPS), and `SameSite` (reduces CSRF exposure).
- **Enforce server-side authorization checks.** Even with a valid session, every privileged action should re-verify the account's role/permissions server-side rather than trusting a client-asserted identity.

---

## Quick Reference Summary

| Question | Concept / Answer |
| :--- | :--- |
| Cookie name | `auth` |
| Encoding type | Hexadecimal |
| Target account | `santa` |
| Vulnerability class | Broken Authentication / Predictable Session Cookie |
| Underlying flaw | Client-controlled trust data with no server-side verification |
| Primary fix | Opaque, random, server-mapped session tokens + signed/encrypted cookies |

---

## Lessons Learned

This room is a clean, beginner-level demonstration of why **encoding is not encryption**. Hex, Base64, and similar encodings only change the representation of data — they add no confidentiality or tamper resistance. Any authentication or authorization decision that can be influenced by editing a cookie, header, or other client-supplied value is fundamentally broken, regardless of how "obfuscated" that value looks.

The fix is architectural, not cosmetic: identity and privilege must be resolved **server-side**, against a trusted session store, every time a request is made.
