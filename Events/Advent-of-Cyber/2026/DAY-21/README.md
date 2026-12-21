<div align="center">

# Day 21 — The Final Stand Begins
## Linux Privilege Escalation

<p align="center">
  <img src="screenshot/pic1.png" alt="Day 21 — Top of the Stairs Completion Screen" width="700"/>
</p>

| Information | Details |
|:---:|:---:|
| **Platform** | TryHackMe |
| **Event** | Advent of Cyber 2026 |
| **Day** | 21 |
| **Topic** | Linux Privilege Escalation |
| **Category** | Offensive Security / Linux Security |
| **Focus** | Linux Permissions, SUID, sudo, and CVE-2025-32463 |

</div>

---

## 1. Introduction

Day 21 focuses on **Linux Privilege Escalation**, a security concept involving the transition from a lower-privileged account to an account with greater permissions.

In this challenge, McSkidy and Echo investigate `techo-relay`, a Linux server previously compromised by Techo.

Although they have an initial foothold on the machine, they do not yet have administrative privileges.

The investigation introduces the difference between ordinary user access and root-level control, explores vulnerabilities in trusted Linux components, and highlights the importance of securing privileged applications.

## 2. Learning Objectives

- Understand Linux privilege escalation.
- Differentiate between vertical and horizontal privilege escalation.
- Understand the role of the root account and UID 0.
- Learn how Linux file permissions and SUID work.
- Understand the security implications of privileged system utilities.
- Explore CVE-2025-32463 and its relevance to sudo security.
- Recognize the importance of system enumeration and vulnerability verification.
- Understand patch management and the principle of least privilege.

---

## 3. Key Concepts

### 3.1 What Is Privilege Escalation?

Privilege escalation occurs when a user obtains permissions beyond those originally assigned to their account.

It can happen when a system contains a vulnerability, insecure configuration, or incorrectly assigned permissions.

An initial login does not automatically provide full control over a machine.

### 3.2 Vertical Privilege Escalation

Vertical privilege escalation occurs when a user moves from a lower permission level to a higher one.

Example:

```text
Ordinary User
     |
     v
Administrator / Root
```

This is the type of privilege escalation investigated in Day 21.

### 3.3 Horizontal Privilege Escalation

Horizontal privilege escalation occurs when a user gains access to another account with similar privilege levels.

Example:

```text
User A
  |
  v
User B
```

Unlike vertical escalation, horizontal escalation does not necessarily involve gaining administrator privileges.

### 3.4 The Root Account

In Linux, `root` is the superuser account.

It has extensive privileges over the operating system, including the ability to manage users, modify system files, and administer services.

The root account is identified by:

**UID 0**

Obtaining root-level access represents a serious security compromise.

---

## 4. Understanding SUID Permissions

**SUID (Set User ID)** is a Linux permission feature that allows an executable to run with the privileges of its file owner.

For example, some legitimate system utilities require elevated permissions to perform specific operations.

The SUID permission can be identified through the file's permission representation.

Example:

```text
-rwsr-xr-x
```

The lowercase `s` indicates that the SUID bit is set and the corresponding execute permission is present.

SUID is a legitimate operating system feature, but incorrectly designed or vulnerable SUID-enabled programs can introduce security risks.

**Key takeaway:** Special permissions must be assigned carefully because they influence the privileges under which programs execute.

---

## 5. Privileged System Components and Vulnerabilities

This room highlights how trusted system utilities can become security weaknesses when they contain vulnerabilities.

Two important historical vulnerabilities are introduced:

### 5.1 PwnKit — CVE-2021-4034

PwnKit is a vulnerability affecting `pkexec`, a component of the polkit toolkit.

It demonstrated how a flaw in a privileged system component could allow a local user to obtain elevated permissions.

### 5.2 Baron Samedit — CVE-2021-3156

Baron Samedit is a vulnerability affecting `sudo`.

It demonstrated that even a widely trusted privilege-management utility can contain flaws with serious security consequences.

### 5.3 CVE-2025-32463

The main vulnerability investigated in this room affects the `sudo` utility.

The challenge introduces a vulnerable sudo version and explains how a flaw involving its chroot functionality can lead to local privilege escalation.

**Important security lesson:** Trusted software is not automatically secure. Privileged components require regular updates, security reviews, and careful configuration.

---

## 6. Investigation Overview

The investigation follows the progression from an ordinary user account to administrative control.

### Task 1 — The Initial Foothold

McSkidy and Echo begin with access to the compromised Linux server.

The initial account has limited permissions and cannot directly access all administrative resources.

This establishes the starting point of the investigation.

**Key takeaway:** Having a working login does not mean having complete control over a system.

### Task 2 — Understanding Privilege Escalation

The challenge introduces the concepts required to understand privilege escalation:

- Ordinary user permissions.
- Root privileges.
- Vertical privilege escalation.
- Horizontal privilege escalation.
- SUID permissions.
- Vulnerable privileged applications.

It also introduces historical vulnerabilities such as PwnKit and Baron Samedit.

**Key takeaway:** A vulnerable privileged component can undermine the security boundaries established by the operating system.

### Task 3 — Identifying the Weakness

The investigation examines the security configuration and software version of the target environment.

The challenge highlights the importance of understanding:

- Current account permissions.
- User and group membership.
- Privileged software versions.
- Existing security restrictions.
- Known software vulnerabilities.

The identified issue is associated with:

**CVE-2025-32463**

The room demonstrates why a vulnerable privileged application can represent a serious risk, even when the current account is not authorized to use its normal administrative functionality.

**Key takeaway:** Enumeration and vulnerability verification should come before conclusions about a system's security.

### Task 4 — Understanding the Privilege Escalation Result

The final stage demonstrates the security impact of the vulnerability in the controlled lab environment.

The investigation moves from an ordinary user context to root-level access.

The difference is represented by the account identifiers:

| Account | UID | Permission level |
|---|---:|---|
| Ordinary user | 1001 | Limited privileges |
| Root | 0 | Superuser privileges |

The transition demonstrates how a vulnerability in a trusted privileged component can compromise the security of the entire machine.

**Key takeaway:** Local privilege escalation can turn an initial foothold into full system compromise.

---

## 7. Important Security Concepts Summary

| Concept | Description |
|---|---|
| Privilege Escalation | Obtaining permissions beyond the original account privileges. |
| Vertical Escalation | Moving from lower to higher privileges. |
| Horizontal Escalation | Accessing another account with similar privileges. |
| Root | The Linux superuser account. |
| UID 0 | The user identifier associated with root. |
| SUID | A permission that allows an executable to run with its owner's privileges. |
| sudo | A utility for executing permitted commands with elevated privileges. |
| PwnKit | CVE-2021-4034, affecting pkexec. |
| Baron Samedit | CVE-2021-3156, affecting sudo. |
| CVE-2025-32463 | A sudo vulnerability associated with local privilege escalation. |

---

## 8. Defensive Lessons

This challenge highlights several important Linux security practices:

- Keep privileged software regularly updated.
- Apply security patches promptly.
- Follow the principle of least privilege.
- Review user and group permissions.
- Audit SUID-enabled executables.
- Restrict unnecessary administrative privileges.
- Monitor unexpected privilege changes.
- Review privileged system components regularly.
- Investigate suspicious activity involving root-level permissions.

**Core lesson:** A system is only as secure as the privileged components and permissions protecting it.

---

## 9. Tools and References

| Resource | Purpose |
|---|---|
| [TryHackMe — Linux Fundamentals](https://tryhackme.com/) | Linux command-line foundations |
| [NVD — CVE-2025-32463](https://nvd.nist.gov/vuln/detail/CVE-2025-32463) | Vulnerability reference |
| [NVD — CVE-2021-4034](https://nvd.nist.gov/vuln/detail/CVE-2021-4034) | PwnKit vulnerability reference |
| [NVD — CVE-2021-3156](https://nvd.nist.gov/vuln/detail/CVE-2021-3156) | Baron Samedit vulnerability reference |
| [sudo Project](https://www.sudo.ws/) | Official sudo project |
| [Linux Documentation](https://www.kernel.org/doc/) | Linux kernel documentation |

---

## 11. Conclusion

Day 21 demonstrates how a low-privilege account can represent the starting point of a much larger security compromise.

Through the investigation, I explored Linux privilege levels, SUID permissions, privileged system utilities, and the security implications of vulnerable software.

The challenge reinforces the importance of vulnerability management, regular patching, and least privilege in protecting Linux infrastructure.

---

<div align="center">

**Learn. Practice. Document.**

</div>
