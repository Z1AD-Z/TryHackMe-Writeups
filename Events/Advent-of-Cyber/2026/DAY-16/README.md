<div align="center">

# Day 16 — SSH Brute-Force Detection

<p align="center">
  <img src="screenshots/pic1.jpg" alt="Day 16 — Footprints in the Snow Completion Screen" width="700"/>
</p>

### Investigating Unauthorized Access Through Linux Authentication Logs

[![Event](https://img.shields.io/badge/Event-Advent_of_Cyber_2026-red?style=flat-square)](https://tryhackme.com/)
[![Category](https://img.shields.io/badge/Category-Defensive_Security-blue?style=flat-square)](https://tryhackme.com/)
[![Focus](https://img.shields.io/badge/Focus-SSH_&_Log_Analysis-green?style=flat-square)](https://tryhackme.com/)
[![Platform](https://img.shields.io/badge/Platform-Linux-black?style=flat-square)](https://www.kernel.org/)

**Learn. Practice. Document.**

</div>

---

## Table of Contents

- [1. Overview](#1-overview)
- [2. Understanding SSH](#2-understanding-ssh)
  - [2.1 What Is SSH?](#21-what-is-ssh)
  - [2.2 How SSH Authentication Works](#22-how-ssh-authentication-works)
  - [2.3 Password vs SSH Key Authentication](#23-password-vs-ssh-key-authentication)
  - [2.4 Connecting to an SSH Server](#24-connecting-to-an-ssh-server)
- [3. Understanding Brute-Force Attacks](#3-understanding-brute-force-attacks)
  - [3.1 What Is a Brute-Force Attack?](#31-what-is-a-brute-force-attack)
  - [3.2 How SSH Brute-Force Attacks Work](#32-how-ssh-brute-force-attacks-work)
  - [3.3 Automated Password Testing with Hydra](#33-automated-password-testing-with-hydra)
  - [3.4 Why Brute-Force Attacks Succeed](#34-why-brute-force-attacks-succeed)
- [4. Understanding Authentication Logs](#4-understanding-authentication-logs)
  - [4.1 Where Authentication Logs Are Stored](#41-where-authentication-logs-are-stored)
  - [4.2 Reading SSH Log Entries](#42-reading-ssh-log-entries)
  - [4.3 Recognizing Suspicious Activity](#43-recognizing-suspicious-activity)
- [5. Investigating SSH Authentication Logs](#5-investigating-ssh-authentication-logs)
  - [5.1 Searching for Failed Logins](#51-searching-for-failed-logins)
  - [5.2 Identifying Successful Logins](#52-identifying-successful-logins)
  - [5.3 Identifying Suspicious Source IPs](#53-identifying-suspicious-source-ips)
  - [5.4 Building an Investigation Timeline](#54-building-an-investigation-timeline)
- [6. Practical Investigation](#6-practical-investigation)
- [7. Defending Against SSH Brute-Force Attacks](#7-defending-against-ssh-brute-force-attacks)
- [8. Key Concepts and Takeaways](#8-key-concepts-and-takeaways)
- [9. Screenshots](#9-screenshots)
- [10. Conclusion](#10-conclusion)
- [11. References](#11-references)

---

# 1. Overview

Day 16 focuses on **SSH Brute-Force Attacks** and how security analysts detect unauthorized access attempts through Linux authentication logs.

During the investigation of the compromised Wareville server, McSkidy's SOC team discovers hundreds of failed login attempts originating from an unknown machine.

The investigation aims to determine whether the GET Bandits successfully authenticated to the server and obtained unauthorized access.

To understand the attack, I explored how SSH authentication works, how automated tools such as Hydra test passwords, and how Linux authentication logs record login activity.

The challenge demonstrates how attackers can exploit weak passwords and how defenders can use authentication records to identify suspicious behaviour.

### Learning Objectives

By completing this room, I learned how to:

- Understand SSH and remote authentication.
- Differentiate between password and SSH key authentication.
- Explain how brute-force attacks work.
- Understand how automated tools such as Hydra test SSH credentials.
- Recognize suspicious login patterns.
- Locate and investigate Linux authentication logs.
- Identify failed and successful authentication attempts.
- Understand how defenders can strengthen SSH security.

---

# 2. Understanding SSH

## 2.1 What Is SSH?

**SSH (Secure Shell)** is a network protocol used to establish secure remote connections between computers.

It allows users and administrators to manage remote systems without physically accessing them.

Common SSH use cases include:

- Remote server administration.
- Executing commands on another computer.
- Managing Linux infrastructure.
- Transferring files securely.
- Troubleshooting remote systems.

SSH normally operates over TCP port `22`, although administrators can configure it to use another port.

### Basic SSH Architecture

```text
+---------------------+              +---------------------+
|                     |              |                     |
|    SSH Client       |  Encrypted   |    SSH Server       |
|                     | Connection   |                     |
|  User's Computer    | <----------> |  Remote Linux Host  |
|                     |              |                     |
+---------------------+              +---------------------+
```

The client initiates a connection to the SSH server. After establishing the secure connection, the user must authenticate before accessing the remote system.

## 2.2 How SSH Authentication Works

**Authentication** is the process of verifying the identity of a user or system.

When connecting through SSH, the server verifies that the user is authorized to access the requested account.

A simplified authentication workflow:

| Step | Description |
|---|---|
| 1. Connection | The SSH client connects to the remote SSH service. |
| 2. Account Selection | The client specifies the username. |
| 3. Authentication | The client proves its identity using an accepted authentication method. |
| 4. Verification | The server verifies the authentication information. |
| 5. Access | If authentication succeeds, an SSH session is established. |

SSH supports several authentication methods, including passwords and public-key authentication.

## 2.3 Password vs SSH Key Authentication

### Password Authentication

Password authentication requires the user to provide a password associated with the requested account.

Example:

```bash
ssh username@server_ip
```

The SSH client requests the password:

```text
username@server_ip's password:
```

The server verifies the supplied credentials and either accepts or rejects the authentication attempt.

**Security consideration:** Weak, reused, or predictable passwords can be targeted through automated guessing attempts.

### SSH Key Authentication

SSH key authentication uses public-key cryptography.

It relies on a key pair:

- **Private key:** Kept secret by the user.
- **Public key:** Configured on the SSH server.

The client proves possession of the private key without transmitting the private key itself to the server.

Example:

```bash
ssh -i id_rsa.pem username@server_ip
```

The `-i` option specifies the identity file containing the private key.

The server verifies the authentication using the corresponding public key.

### Comparison

| Authentication Method | Strength | Security Consideration |
|---|---|---|
| Password | Simple and widely supported. | Can be guessed, reused, or stolen. |
| SSH Key | Uses cryptographic authentication. | Private keys must be protected and managed securely. |

SSH key authentication generally provides stronger protection against password-guessing attacks.

However, private-key theft, weak passphrases, and compromised client systems remain security risks.

## 2.4 Connecting to an SSH Server

The standard SSH command syntax is:

```bash
ssh username@server_ip
```

Example:

```bash
ssh analyst@MACHINE_IP
```

The SSH client attempts to connect to the server using the `analyst` account.

### Connecting with a Private Key

```bash
ssh -i id_rsa.pem username@server_ip
```

The private key must be accessible to the user and protected against unauthorized access.

On Linux, a common permission setting for a private key is:

```bash
chmod 600 id_rsa.pem
```

This restricts access to the file owner.

---

# 3. Understanding Brute-Force Attacks

## 3.1 What Is a Brute-Force Attack?

A **brute-force attack** is a technique in which an attacker repeatedly attempts possible passwords or authentication secrets until a valid combination is discovered.

Rather than exploiting a software vulnerability, the attacker relies on repeated guesses.

The effectiveness of the attack depends on factors such as:

- Password complexity and length.
- Password reuse.
- Available username information.
- The attacker's wordlists and computational resources.
- Authentication rate limits and security controls.

### Brute-Force Attack Workflow

```text
       Identify Target
              |
              v
      Discover SSH Service
              |
              v
      Select Target Account
              |
              v
     Prepare Password List
              |
              v
       Submit Login Attempts
              |
              v
      Authentication Result
              |
       +------+------+
       |             |
       v             v
   Rejected       Accepted
       |             |
       v             v
 Try Another      Access
   Password       Granted
```

## 3.2 How SSH Brute-Force Attacks Work

An attacker generally needs three main pieces of information:

| Component | Description |
|---|---|
| Target Server | IP address or hostname running SSH. |
| Username | Account the attacker wants to access. |
| Password List | Collection of possible passwords to test. |

A typical attack involves:

1. Identifying an accessible SSH service.
2. Selecting a username.
3. Testing possible passwords.
4. Analyzing the authentication responses.
5. Identifying a valid credential combination if one is accepted.

### Manual Password Guessing

An SSH login attempt can be made manually:

```bash
ssh admin@10.10.10.10
```

Example response:

```text
admin@10.10.10.10's password:

Permission denied, please try again.
```

Repeated manual attempts are inefficient, which is why password-auditing tools can automate authorized testing.

## 3.3 Automated Password Testing with Hydra

**Hydra** is an open-source network login auditing tool that supports multiple authentication protocols and services.

It can be used by security professionals to evaluate the strength of authentication configurations in authorized environments.

### General SSH Syntax

```bash
hydra -l <username> -P <wordlist.txt> ssh://<authorized-target>
```

### Option Breakdown

| Option | Meaning |
|---|---|
| `hydra` | Executes the Hydra tool. |
| `-l` | Specifies a single username. |
| `-P` | Specifies a password list file. |
| `ssh://` | Identifies the SSH service. |
| `<authorized-target>` | IP address or hostname of the authorized lab system. |

### Understanding the Results

A Hydra report may indicate that a valid credential combination was discovered.

For security documentation, record the following without publishing sensitive passwords:

- Target service.
- Username tested.
- Whether authentication succeeded.
- Number of attempts.
- Relevant timestamps.
- Authorized testing environment.

**Important:** Only perform password-auditing tests against systems for which explicit authorization has been obtained.

## 3.4 Why Brute-Force Attacks Succeed

Brute-force attacks are more likely to succeed when authentication security is weak.

Common contributing factors include:

### Weak Passwords

Short or common passwords are easier to guess.

### Password Reuse

Users sometimes reuse the same password across different services.

A password compromised elsewhere may therefore provide access to another account.

### Predictable Usernames

Publicly available information may help attackers identify valid account names.

### Insufficient Authentication Controls

Missing rate limiting, monitoring, or account protection can make repeated attempts easier.

### Automation

Automated tools can perform repeated authentication tests more efficiently than manual attempts.

**Key takeaway:** SSH itself may be functioning correctly. The weakness can be the credentials or the controls protecting the account.

---

# 4. Understanding Authentication Logs

Authentication logs provide records of activities related to user authentication.

They are valuable sources of evidence during incident investigations.

They can contain information about:

- Successful logins.
- Failed password attempts.
- Invalid usernames.
- SSH authentication methods.
- Source IP addresses.
- Connection details.
- Authentication-related errors.

## 4.1 Where Authentication Logs Are Stored

On Debian-based systems such as Ubuntu, SSH authentication events are commonly stored in:

```text
/var/log/auth.log
```

On many Red Hat-based systems, authentication records are commonly stored in:

```text
/var/log/secure
```

In the challenge, the relevant rotated log file is:

```text
/var/log/auth.log.1
```

The `.1` suffix commonly indicates a rotated log file.

Log rotation allows systems to archive older log data while continuing to write new records.

**Note:** Log locations and logging configurations depend on the Linux distribution and system configuration.

## 4.2 Reading SSH Log Entries

Consider the following illustrative authentication records:

```text
2026-07-27T10:22:04 corp-srv sshd[2190]: Failed password for it-backup from 10.10.130.54 port 59811 ssh2

2026-07-27T10:22:04 corp-srv sshd[2198]: Failed password for it-backup from 10.10.130.54 port 59809 ssh2

2026-07-27T10:22:05 corp-srv sshd[2330]: Failed password for invalid user it-admin from 10.10.130.54 port 59854 ssh2

2026-07-27T10:22:06 corp-srv sshd[2190]: Accepted password for it-backup from 10.10.130.54 port 59811 ssh2
```

These records contain several important fields.

### Log Breakdown

| Field | Description |
|---|---|
| Timestamp | Date and time of the recorded event. |
| Hostname | System that generated the log. |
| `sshd` | SSH daemon responsible for handling the connection. |
| Process ID | Identifier of the SSH daemon process. |
| Authentication Result | Whether the login succeeded or failed. |
| Username | Account involved in the authentication attempt. |
| Source IP | Address from which the connection originated. |
| Source Port | Client-side port associated with the connection. |
| `ssh2` | Indicates SSH protocol version 2. |

### Important Authentication Messages

| Log Message | Meaning |
|---|---|
| `Failed password` | Password authentication failed. |
| `Invalid user` | The requested username was not recognized. |
| `Accepted password` | Password authentication succeeded. |
| `Accepted publickey` | Public-key authentication succeeded. |
| `Connection closed` | The SSH connection was closed. |

**Important distinction:** A log entry such as `port 59811` usually represents the client's temporary source port, not the SSH server's listening port.

The default SSH service port is TCP `22`, unless configured otherwise.

## 4.3 Recognizing Suspicious Activity

One failed login does not automatically indicate an attack.

Legitimate users can mistype passwords or enter incorrect usernames.

A large number of authentication failures within a short period can indicate suspicious behaviour.

### Common Indicators

| Indicator | Possible Interpretation |
|---|---|
| Repeated failures from one IP address. | Possible brute-force activity. |
| Attempts against many usernames. | Possible username enumeration or password guessing. |
| Repeated attempts against one account. | Possible targeted password attack. |
| Successful login following many failures. | Possible account compromise. |
| Unexpected login from an unfamiliar IP. | Potential unauthorized access. |
| Login at an unusual time. | Activity requiring additional investigation. |

A successful authentication following repeated failures is particularly important.

It may indicate that an attacker eventually obtained valid credentials.

However, the surrounding evidence must be reviewed before confirming an incident.

---

# 5. Investigating SSH Authentication Logs

Linux provides command-line utilities that help analysts search and investigate authentication records.

One of the most useful tools is `grep`.

## 5.1 Searching for Failed Logins

The following command searches for failed password authentication attempts:

```bash
sudo grep "Failed password" /var/log/auth.log.1
```

This filters the log and displays only lines containing `Failed password`.

Example:

```text
Failed password for it-backup from 10.10.130.54 port 59811 ssh2
Failed password for it-backup from 10.10.130.54 port 59809 ssh2
Failed password for invalid user it-admin from 10.10.130.54 port 59854 ssh2
```

### Searching for Invalid Usernames

```bash
sudo grep "Invalid user" /var/log/auth.log.1
```

This helps identify attempts involving accounts that do not exist on the system.

### Searching for Multiple Authentication Events

```bash
sudo grep -E "Failed password|Invalid user|Accepted password" /var/log/auth.log.1
```

This combines several useful authentication indicators in one search.

## 5.2 Identifying Successful Logins

Successful password logins can be searched using:

```bash
sudo grep "Accepted password" /var/log/auth.log.1
```

Example:

```text
Accepted password for it-backup from 10.10.130.54 port 59811 ssh2
```

This indicates that password authentication succeeded for the specified account.

For broader SSH authentication investigations, also search for successful public-key logins:

```bash
sudo grep -E "Accepted password|Accepted publickey" /var/log/auth.log.1
```

This is important because not all successful SSH sessions use password authentication.

## 5.3 Identifying Suspicious Source IPs

The source IP address helps analysts identify where repeated authentication attempts originated.

To extract source addresses from failed-password records:

```bash
sudo grep "Failed password" /var/log/auth.log.1
```

A useful method for counting failed attempts by source IP is:

```bash
sudo awk '/Failed password/ {
    for (i = 1; i <= NF; i++) {
        if ($i == "from") print $(i+1)
    }
}' /var/log/auth.log.1 | sort | uniq -c | sort -nr
```

### Command Explanation

| Command | Purpose |
|---|---|
| `awk` | Processes structured text fields. |
| `/Failed password/` | Selects failed-password records. |
| `for` | Searches each field in the record. |
| `$i == "from"` | Locates the source indicator. |
| `$(i+1)` | Extracts the IP immediately following `from`. |
| `sort` | Groups identical addresses together. |
| `uniq -c` | Counts repeated addresses. |
| `sort -nr` | Sorts counts from highest to lowest. |

This provides a summary of which IP addresses generated the greatest number of failed authentication attempts.

## 5.4 Building an Investigation Timeline

An investigation should consider the sequence of authentication events rather than reviewing isolated log entries.

A useful timeline includes:

1. First failed authentication attempt.
2. Repeated attempts against targeted accounts.
3. Any invalid username attempts.
4. Successful authentication, if present.
5. Subsequent activity involving the authenticated account.

### Investigation Questions

- Which source IP generated the failed login attempts?
- Which accounts were targeted?
- How many failed attempts occurred?
- Did any authentication attempt succeed?
- Which account successfully authenticated?
- At what time did the successful authentication occur?
- Was the successful login associated with the same source IP?
- What additional activity followed the successful login?

These questions help distinguish ordinary login mistakes from suspicious authentication patterns.

---

# 6. Practical Investigation

The final task investigates the compromised Wareville server.

The relevant authentication log is:

```text
/var/log/auth.log.1
```

The objective is to identify the suspicious login activity and determine whether the GET Bandits successfully authenticated.

### Investigation Procedure

**Step 1 — Access the Lab Environment**

Connect to the authorized TryHackMe machine through SSH.

**Step 2 — Locate the Authentication Log**

Navigate to the relevant log file:

```bash
sudo less /var/log/auth.log.1
```

**Step 3 — Identify Failed Attempts**

Search for repeated authentication failures:

```bash
sudo grep "Failed password" /var/log/auth.log.1
```

**Step 4 — Identify Invalid Accounts**

Search for invalid usernames:

```bash
sudo grep "Invalid user" /var/log/auth.log.1
```

**Step 5 — Find Successful Authentication**

Search for accepted password logins:

```bash
sudo grep "Accepted password" /var/log/auth.log.1
```

**Step 6 — Correlate the Evidence**

Compare timestamps, usernames, and source IP addresses.

Look for a successful authentication that follows suspicious failed attempts.

**Step 7 — Document the Findings**

Record the attacker indicators and the successful login evidence without making assumptions unsupported by the logs.

### Investigation Findings

Complete this table using the actual evidence extracted from the lab:

| Investigation Item | Finding |
|---|---|
| Target service | SSH |
| Relevant log file | `/var/log/auth.log.1` |
| Suspicious source IP | `ADD_ACTUAL_IP` |
| Targeted username | `ADD_USERNAME` |
| Number of failed attempts | `ADD_COUNT` |
| Successful authentication | `ADD_RESULT` |
| Successful account | `ADD_ACCOUNT` |
| Successful login timestamp | `ADD_TIMESTAMP` |

### Evidence Interpretation

A large number of failed attempts followed by a successful login from the same source IP can strongly suggest that the attacker eventually obtained valid credentials.

The successful authentication must be correlated with the previous failed attempts and any subsequent activity before concluding that an account was compromised.

**Important:** The values in the investigation table should come from the actual lab logs. Do not substitute illustrative values for verified findings.

---

# 7. Defending Against SSH Brute-Force Attacks

Detecting brute-force attacks is important, but preventing unauthorized access is equally necessary.

Several defensive measures can strengthen SSH security.

## 7.1 Use Strong Passwords

Use long, unique passwords that are difficult to predict.

Avoid:

- Common dictionary words.
- Short passwords.
- Personal information.
- Reused passwords.
- Default credentials.

A password manager can help generate and store unique passwords securely.

## 7.2 Prefer SSH Key Authentication

Public-key authentication reduces dependence on reusable account passwords.

Private keys should be protected with appropriate filesystem permissions and, where possible, strong passphrases.

## 7.3 Disable Password Authentication When Appropriate

Administrators can configure SSH to disable password-based authentication after verifying that key-based access works correctly.

A relevant SSH configuration directive is:

```text
PasswordAuthentication no
```

The configuration is commonly found in:

```text
/etc/ssh/sshd_config
```

Changes must be tested carefully to avoid locking administrators out of their systems.

## 7.4 Restrict Remote Access

Restrict SSH access to trusted networks, VPN connections, or approved management systems where possible.

Firewall rules can reduce unnecessary exposure.

## 7.5 Use Multi-Factor Authentication

Additional authentication factors help protect accounts even when a password is compromised.

MFA can significantly improve authentication security when correctly configured.

## 7.6 Use Automated Blocking and Monitoring

Tools such as Fail2ban can monitor authentication logs and temporarily block source IP addresses that exceed configured failure thresholds.

Security monitoring should also detect:

- Repeated failed authentication attempts.
- Invalid username activity.
- Unexpected successful logins.
- Authentication from unfamiliar sources.

## 7.7 Disable Direct Root Login

An SSH server can be configured to prevent direct root authentication:

```text
PermitRootLogin no
```

This reduces exposure of the privileged root account.

### Defensive Checklist

- [ ] Use strong and unique account passwords.
- [ ] Prefer SSH key authentication.
- [ ] Protect private keys.
- [ ] Disable password authentication when operationally appropriate.
- [ ] Restrict SSH access through firewalls.
- [ ] Disable unnecessary SSH accounts.
- [ ] Avoid direct root login.
- [ ] Enable appropriate authentication monitoring.
- [ ] Review failed and successful login records.
- [ ] Investigate unusual authentication patterns.

---

# 8. Key Concepts and Takeaways

| Concept | Key Takeaway |
|---|---|
| SSH | Secure protocol for remote system access. |
| Authentication | Process of verifying a user's identity. |
| Password Authentication | Uses a password to authenticate an account. |
| SSH Key Authentication | Uses public-key cryptography to verify identity. |
| Brute-Force Attack | Repeatedly tests possible passwords or credentials. |
| Hydra | Tool used for authorized network login auditing. |
| `sshd` | SSH server daemon. |
| `/var/log/auth.log` | Common authentication log on Debian-based systems. |
| `/var/log/auth.log.1` | Example of a rotated authentication log. |
| `grep` | Searches text for specified patterns. |
| `Failed password` | Indicates unsuccessful password authentication. |
| `Accepted password` | Indicates successful password authentication. |
| Source IP | Identifies the origin of a network connection. |
| Fail2ban | Monitors log activity and can temporarily block sources. |

### What I Learned

Through this challenge, I learned how SSH provides secure remote access and how weak account credentials can become a target for automated password attacks.

I also explored how tools such as Hydra can be used to audit authentication security in authorized environments.

More importantly, I learned how to investigate Linux authentication logs using `grep` and other command-line utilities to distinguish failed login attempts from successful authentication events.

The main lesson is that authentication logs are valuable sources of evidence during security investigations. Repeated failures, unexpected source addresses, and successful logins following suspicious activity can help analysts identify potential account compromise.

---


---

# 10. Conclusion

Day 16 provided a practical introduction to SSH authentication security, brute-force attacks, and incident detection through Linux authentication logs.

By investigating the compromised Wareville server, I explored how repeated password attempts can expose weak authentication configurations and how successful login records can reveal potential unauthorized access.

The challenge also reinforced the importance of monitoring authentication activity, securing SSH configurations, and investigating suspicious login patterns.

The main takeaway is that detecting an attack is not just about counting failed logins. Analysts must correlate the evidence, identify successful authentication events, and determine whether unauthorized access actually occurred.

**Learn. Practice. Document.**

---

# 11. References

- [OpenSSH — Official Website](https://www.openssh.com/)
- [OpenSSH Manual Pages](https://www.openssh.com/manual.html)
- [SSH Protocol Specifications — RFC 4251](https://www.rfc-editor.org/rfc/rfc4251)
- [Hydra — Official GitHub Repository](https://github.com/vanhauser-thc/thc-hydra)
- [GNU Grep Manual](https://www.gnu.org/software/grep/manual/grep.html)
- [Fail2ban — Official GitHub Repository](https://github.com/fail2ban/fail2ban)
- [Linux Manual Pages](https://man7.org/linux/man-pages/)

---

<div align="center">

**Learn. Practice. Document.**


</div>