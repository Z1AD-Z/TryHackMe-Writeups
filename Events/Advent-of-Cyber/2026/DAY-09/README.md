# Day 09 — Next Door Neighbour: IDOR (Insecure Direct Object Reference)

<p align="center">
  <img src="screenshots/pc4.png" alt="TryHackMe Advent of Cyber 2026 — Day 09 Completion" width="500"/>
</p>

<p align="center">
  <b>TryHackMe Advent of Cyber 2026</b><br/>
  Understanding and Exploiting Insecure Direct Object References
</p>

---

## Overview

**Day 09** focuses on **IDOR (Insecure Direct Object Reference)**, a common web application vulnerability that occurs when an application allows users to access resources without properly verifying their authorization.

In this challenge, McSkidy investigates the subscriber portal of **The Wareville Gazette**. The portal stores sensitive information belonging to thousands of subscribers, including their names, addresses, and private account notes.

By logging in with her own subscriber account, McSkidy discovers that the application uses a numerical identifier in the URL to retrieve account information.

By modifying this identifier, it becomes possible to access another subscriber's account without authorization.

The challenge demonstrates how improper access control can expose sensitive information, how account enumeration can increase the impact of the vulnerability, and why hiding or encoding identifiers does not resolve the underlying security problem.

### Challenge Information

| Category | Details |
|---|---|
| Platform | TryHackMe |
| Event | Advent of Cyber 2026 |
| Day | 09 |
| Challenge | Next Door Neighbour / IDOR — Insecure Direct Object Reference |
| Target | Wareville Gazette Subscriber Portal (`10.64.134.109`) |
| Main Topic | Broken Access Control |
| Vulnerability | Insecure Direct Object Reference |
| Main Techniques | Parameter Manipulation, Account Enumeration |
| Status | Completed |

---

## Learning Objectives

By completing this room, I learned how to:

- Understand what an IDOR vulnerability is.
- Identify object references exposed in URLs.
- Recognize vulnerable URL parameters.
- Modify identifiers to access other users' resources.
- Understand how account enumeration increases the impact of IDOR.
- Differentiate between authentication and authorization.
- Understand why Base64 encoding does not provide security.
- Recognize the limitations of replacing predictable IDs with random identifiers.
- Understand how proper server-side authorization checks prevent IDOR vulnerabilities.

---

## Lab Environment

The challenge requires a target machine and an AttackBox to access and investigate the subscriber portal.

| Component | Purpose |
|---|---|
| Target Machine | Hosts the Wareville Gazette subscriber portal (`10.64.134.109`) |
| AttackBox | Provides the browser environment |
| Web Browser | Used to authenticate and inspect URL parameters |
| Subscriber Account | Provides authenticated access to the portal (`mcskidy`) |

### Application Information

The subscriber portal uses a URL containing a parameter that identifies the requested account.

Example:

```text
[http://10.64.134.109/account.php?user_id=54](http://10.64.134.109/account.php?user_id=54)
```

The actual IP address is assigned by TryHackMe when the machine starts.

### Initial Account

The room provides a subscriber account for McSkidy.

For security and documentation purposes, the password is not reproduced in this public write-up.

---

# Task 1 — Introduction

The first task introduces the scenario and explains the objective of the investigation.

McSkidy has identified the GET Bandits as the group responsible for the suspicious activity targeting Wareville.

The next concern is the Gazette's subscriber portal, which stores personal information belonging to thousands of residents.

Rather than waiting for the attackers to exploit the portal, McSkidy decides to investigate it using her own subscriber account.

### Lab Setup

Before starting the investigation:

1. Started the target Lab Machine.
2. Started the TryHackMe AttackBox.
3. Waited for the target machine to become available.
4. Opened the subscriber portal using the assigned machine IP (`http://10.64.134.109/index.php`).

**Status:** Completed.

---

# Task 2 — One Number Away

## 1. Understanding IDOR

**IDOR** stands for **Insecure Direct Object Reference**.

It is a type of access control vulnerability that occurs when an application exposes a reference to an internal resource but does not properly verify whether the requesting user is authorized to access that specific resource.

A direct object reference can be:

- A numerical user ID.
- An account number.
- A document identifier.
- An order reference.
- A filename.
- Another identifier used to retrieve a resource.

For example, an application might use the following URL:

```text
[http://10.64.134.109/account.php?user_id=54](http://10.64.134.109/account.php?user_id=54)
```

The `user_id` parameter tells the application which subscriber account to retrieve.

If the application trusts the supplied identifier without checking the user's permissions, an attacker may be able to modify the parameter and access another user's information.

### How IDOR Works

A vulnerable application may follow this process:

1. A user authenticates successfully.
2. The user requests a resource using an identifier.
3. The application receives the requested identifier.
4. The application retrieves the corresponding resource.
5. The application returns the resource without verifying whether the user is authorized to access it.

The missing authorization check is the underlying vulnerability.

**Important:** IDOR is not caused simply by exposing an identifier. It occurs when the application fails to enforce appropriate access controls for the requested resource.

## 2. Logging In to the Subscriber Portal

The first practical step was to authenticate using McSkidy's subscriber account (`mcskidy`).

<p align="center">
  <img src="screenshots/pc1.png" alt="The Wareville Gazette Subscriber Portal Login Page" width="750"/>
</p>

After logging in, the portal displayed her personal account information, including:

- **Subscriber Name:** McSkidy (`Subscriber reference 54`)
- **Subscription:** Print and online
- **Email:** `mcskidy@tbfc.thm`
- **Delivery Address:** 14 Frostmill Road, Wareville
- **Member Since:** November 2019
- **Private Account Notes:** Delivery paused over the holidays. Subscriber asked to be contacted by email only.

This information was expected because McSkidy was accessing her own account.

However, the URL contained an important detail.

### Account URL

```http
[http://10.64.134.109/account.php?user_id=54](http://10.64.134.109/account.php?user_id=54)
```

<p align="center">
  <img src="screenshots/pc2.png" alt="McSkidy Subscriber Account Page with user_id=54" width="750"/>
</p>

The parameter `user_id` identifies the account displayed by the application.

### Understanding URL Parameters

A URL can contain query parameters after the `?` character.

For example:

```text
[http://10.64.134.109/account.php?user_id=54](http://10.64.134.109/account.php?user_id=54)
```

| Component | Value | Description |
|---|---|---|
| Page | `account.php` | Requested application resource |
| Parameter | `user_id` | Parameter identifying the account |
| Value | `54` | Account identifier |

The parameter name and its value are separated by the `=` character.

In this example:

```text
user_id=54
```

The application uses the value `54` to identify the subscriber account to retrieve.

## 3. Exploiting the IDOR Vulnerability

After identifying the `user_id` parameter, I investigated whether changing its value would affect which account was displayed.

The original URL contained:

```text
user_id=54
```

I modified the number to another value and submitted the request.

```text
[http://10.64.134.109/account.php?user_id=55](http://10.64.134.109/account.php?user_id=55)
```

Instead of restricting access to McSkidy's account, the application returned another subscriber's account information.

This demonstrated that the application trusted the identifier supplied in the URL without properly verifying the requesting user's authorization.

### What Information Was Exposed?

The accessed account displayed information such as:

- Another subscriber's name.
- Their address.
- Subscription details.
- Private account notes.

This information should only have been accessible to the account owner or another appropriately authorized user.

### Vulnerability Demonstrated

```text
Authenticated User
       |
       v
Requests account.php?user_id=54
       |
       v
Changes the identifier to user_id=55
       |
       v
Application retrieves account 55
       |
       v
Unauthorized account information is returned
```

**Finding:** The application allowed an authenticated user to access another subscriber's account by modifying the `user_id` parameter.

## 4. Account Enumeration

After confirming the vulnerability, the investigation continued by testing additional account identifiers.

This technique is known as **enumeration**.

Account enumeration involves systematically testing identifiers to discover valid resources or accounts.

In this challenge, subscriber accounts are associated with numerical identifiers.

For example:

```text
user_id=1
user_id=2
user_id=3
user_id=4
...
user_id=54
```

Because the identifiers are predictable, it becomes possible to test different values and identify additional subscriber accounts.

### Why Is This Dangerous?

An attacker could automate requests to retrieve a large number of accounts.

Depending on the information exposed and the application's security controls, this could lead to:

- Unauthorized access to personal information.
- Exposure of subscriber addresses.
- Disclosure of private account notes.
- Large-scale data breaches.
- Privacy violations.

The challenge specifically directs the investigation toward:

```text
user_id=1
```

This account belongs to **Wendell Barlowe**, the Gazette's Head of Security (`wendell.barlowe@gazette.thm`, `2 Quay Cottages, Wareville`).

His private account notes contain crucial investigative findings regarding the Wareville phishing pattern as well as the challenge flag.

### Head of Security Account

```text
[http://10.64.134.109/account.php?user_id=1](http://10.64.134.109/account.php?user_id=1)
```

<p align="center">
  <img src="screenshots/pc3.png" alt="Head of Security Account Exposed via user_id=1" width="750"/>
</p>

**Objective:** Inspect the account notes and retrieve the flag.

### Security Finding

The problem was not that the account identifiers were numerical.

The actual vulnerability was the absence of proper server-side authorization checks when retrieving subscriber records.

## 5. Authentication vs Authorization

One of the most important lessons from this challenge is the difference between authentication and authorization.

These two security concepts perform different functions.

### Authentication

Authentication answers the question:

**Who are you?**

It verifies a user's identity, usually through credentials such as:

- Username and password.
- Multi-factor authentication.
- Authentication tokens.
- Other identity verification mechanisms.

In this challenge, McSkidy successfully authenticated using her subscriber account.

### Authorization

Authorization answers the question:

**Are you allowed to access this specific resource?**

It determines whether an authenticated user has permission to perform a particular action or access a particular resource.

The Gazette portal authenticated McSkidy but failed to properly verify whether she was authorized to view the other subscriber accounts.

### Comparison

| Authentication | Authorization |
|---|---|
| Verifies identity | Verifies permissions |
| Determines who the user is | Determines what the user can access |
| Occurs during the authentication process | Must be enforced whenever protected resources are accessed |
| Example: Logging in | Example: Accessing another subscriber's account |

**Key Point:** Being authenticated does not automatically grant permission to access every resource within an application.

### Task 2 — Challenge Questions

| # | Question | Answer |
|---|---|---|
| 1 | What is the name of the parameter in the address bar that decides which account is displayed? | `user_id` |
| 2 | What flag is stored in the head of security's account notes? | **[INSERT THE VERIFIED FLAG]** |

---

# Task 3 — Hiding a Number Is Not a Fix

The final task explains why disguising or replacing account identifiers does not solve the underlying IDOR vulnerability.

The room presents two approaches that developers might incorrectly treat as security fixes.

## 1. Attempt One — Encoding the Identifier with Base64

A common but ineffective approach is to encode the numerical identifier rather than exposing it directly.

For example, the original URL contains:

```text
user_id=54
```

The developer changes it to:

```text
user_id=NTQ=
```

At first, the encoded value may look difficult to understand.

However, `NTQ=` is simply the Base64 representation of the text `54`.

### Understanding Base64

**Base64** is an encoding mechanism that converts data into a textual representation using a specific set of characters.

It is commonly used to represent binary data in text-based formats.

Base64 is not:

- Encryption.
- Password protection.
- Access control.
- A mechanism for preventing unauthorized access.

### Decoding Base64

On a Linux terminal, the following command can decode a Base64 value:

```bash
echo "NTQ=" | base64 -d
```

Output:

```text
54
```

The original identifier can therefore be recovered easily.

An attacker can decode the value, modify it, and encode another identifier.

For example:

```text
Original value: 54
Base64 value:   NTQ=

Modified value: 55
Base64 value:   NTU=
```

The application remains vulnerable if it still trusts the supplied identifier without performing an authorization check.

**Finding:** Base64 encoding only disguises the identifier. It does not prevent an attacker from manipulating it.

## 2. Attempt Two — Using Random Identifiers

Another approach is to replace predictable numerical identifiers with long, randomly generated identifiers.

For example:

```text
user_id=54
```

Could become:

```text
user_id=a8f4c92e7b1d...
```

This makes identifiers more difficult to predict and can reduce the likelihood of successful enumeration.

However, this still does not eliminate IDOR.

### Why Random Identifiers Are Not Enough

Imagine that a user receives a valid link containing another subscriber's identifier.

If the application does not verify authorization, the user may still be able to access that subscriber's information.

The identifier may be difficult to guess, but the underlying access control problem remains.

Random identifiers can be a useful additional security measure, but they must not replace authorization checks.

**Finding:** Making identifiers unpredictable can reduce enumeration risks, but it does not resolve missing authorization controls.

## 3. The Correct Solution — Server-Side Authorization

The proper way to prevent IDOR is to verify authorization on the server whenever a protected resource is requested.

The application must check whether the currently authenticated user is allowed to access the requested account.

For example:

```text
Authenticated User
       |
       v
Requests a specific account
       |
       v
Server identifies the authenticated user
       |
       v
Server checks access permissions
       |
       +---- Authorized ----> Return the requested resource
       |
       +---- Not Authorized -> Deny the request
```

This verification must happen on the server rather than relying on the browser or client-side code.

### Example of Proper Authorization Logic

The following pseudocode illustrates the required security check:

```python
def get_account(requested_user_id, current_user):

    if not current_user.is_authenticated:
        return "401 Unauthorized"

    if not current_user.can_access(requested_user_id):
        return "403 Forbidden"

    return get_account_data(requested_user_id)
```

The important operation is the authorization check:

```python
if not current_user.can_access(requested_user_id):
    return "403 Forbidden"
```

The application must verify permissions before returning the requested account information.

### Recommended Security Measures

| Security Measure | Purpose |
|---|---|
| Server-side authorization | Ensures users can access only permitted resources |
| Object-level access checks | Verifies permissions for every requested object |
| Least Privilege | Limits users to the resources they need |
| Random identifiers | Makes enumeration more difficult as an additional measure |
| Access logging | Helps detect suspicious access patterns |
| Security testing | Identifies authorization weaknesses before deployment |

---

## Investigation Summary

The investigation demonstrated how an authenticated user could access other subscribers' records by manipulating a URL parameter.

The vulnerability was caused by missing authorization checks in the Gazette subscriber portal.

### Attack Flow

1. Authenticate using McSkidy's subscriber account (`mcskidy`).
2. Access the subscriber account page (`user_id=54`).
3. Identify the `user_id` parameter in the URL.
4. Modify the identifier to access another subscriber's account.
5. Confirm that the application returns information belonging to another user.
6. Test additional identifiers through enumeration.
7. Access `user_id=1`, belonging to Wendell Barlowe (Head of Security).
8. Inspect the account notes and retrieve the challenge flag.

### Main Findings

| Finding | Description | Security Impact |
|---|---|---|
| Exposed Object Reference | Account identifier (`user_id`) visible in the URL | Allows direct manipulation of the requested object |
| Missing Authorization | Server does not verify account ownership | Unauthorized access to subscriber records |
| Predictable Identifiers | Sequential numerical account IDs (`1`, `54`, `55`) | Makes account enumeration easier |
| Base64 Encoding | Identifier (`NTQ=`) can be easily decoded | Does not provide access control |
| Random Identifiers | Make identifiers harder to guess | Do not resolve missing authorization checks |

---

## Challenge Questions and Answers

### Task 2 — One Number Away

| # | Question | Answer |
|---|---|---|
| 1 | What is the name of the parameter in the address bar that decides which account is displayed? | `user_id` |
| 2 | What flag is stored in the head of security's account notes? | **[INSERT THE VERIFIED FLAG]** |

### Task 3 — Hiding a Number Is Not a Fix

This task focuses on understanding why encoding identifiers or replacing them with random values does not resolve an IDOR vulnerability.

**Main concept:** The application must enforce authorization on the server for every requested resource.

---

## Key Takeaways

Day 09 provided practical experience with a common web application access control vulnerability.

The main lessons learned include:

1. **IDOR:** Understanding how insecure object references can expose resources belonging to other users.
2. **URL Parameter Manipulation:** Identifying and modifying parameters that control which resources an application retrieves.
3. **Account Enumeration:** Understanding how predictable identifiers can be tested systematically to discover additional accounts.
4. **Authentication vs Authorization:** Recognizing that verifying a user's identity is different from checking whether they can access a particular resource.
5. **Base64 Encoding:** Learning why encoding is not encryption and cannot be used as an access control mechanism.
6. **Random Identifiers:** Understanding that unpredictable identifiers can reduce enumeration but do not replace proper authorization.
7. **Server-Side Security:** Learning why access permissions must be checked on the server for every protected resource request.

---

## Conclusion

Day 09 demonstrated how a seemingly simple URL parameter can expose sensitive information when an application fails to implement proper authorization controls.

By manipulating the `user_id` parameter, it was possible to access subscriber accounts that should have remained private.

The challenge also demonstrated that Base64 encoding and random identifiers are not sufficient solutions because they do not address the underlying authorization weakness.

The investigation reinforced an essential web security principle:

**Authentication establishes who you are. Authorization determines what you are allowed to access. Every protected resource must be checked on the server before it is returned.**

---

## References

- [TryHackMe — Advent of Cyber 2026](https://tryhackme.com/adventofcyber26)
- [TryHackMe — IDOR Room](https://tryhackme.com/room/idor-aoc2026-n8fbmwsa5v)
- [OWASP — Insecure Direct Object Reference](https://cheatsheetseries.owasp.org/cheatsheets/Insecure_Direct_Object_Reference_Prevention_Cheat_Sheet.html)
- [OWASP — Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)
- [CyberChef](https://gchq.github.io/CyberChef/)

---

<p align="center">
  <b>Learn. Practice. Document.</b><br/>
  TryHackMe Advent of Cyber 2026 — Day 09
</p>