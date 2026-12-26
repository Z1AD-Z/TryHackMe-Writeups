# Windows Fundamentals 3 — TryHackMe (Cyber Security 101)

![TryHackMe](https://img.shields.io/badge/TryHackMe-Cyber%20Security%20101-red?style=for-the-badge&logo=tryhackme)
![OS](https://img.shields.io/badge/OS-Windows-0078D6?style=for-the-badge&logo=windows)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge)

> A structured, easy-to-review summary of the **Windows Fundamentals 3** room from TryHackMe's **Cyber Security 101** path, covering built-in Windows security features, updates, firewall profiles, BitLocker, and Volume Shadow Copy Service (VSS).

---

## Table of Contents

- [Task 1: Introduction](#task-1-introduction)
- [Task 2: Windows Updates](#task-2-windows-updates)
- [Task 3: Windows Security](#task-3-windows-security)
- [Task 4: Virus & Threat Protection](#task-4-virus--threat-protection)
- [Task 5: Firewall & Network Protection](#task-5-firewall--network-protection)
- [Task 6: App & Browser Control](#task-6-app--browser-control)
- [Task 7: Device Security](#task-7-device-security)
- [Task 8: BitLocker](#task-8-bitlocker)
- [Task 9: Volume Shadow Copy Service (VSS)](#task-9-volume-shadow-copy-service-vss)
- [Task 10: Conclusion & Further Reading](#task-10-conclusion--further-reading)
- [Quick Reference Cheat Sheet](#quick-reference-cheat-sheet)

---

## Task 1: Introduction

Recap of the previous rooms in the series:

- **Windows Fundamentals 1:** Desktop (GUI), file system (NTFS), User Account Control (UAC), Control Panel, Settings, and Task Manager.
- **Windows Fundamentals 2:** Built-in utilities such as System Configuration (`msconfig`), Computer Management (`compmgmt`), Resource Monitor (`resmon`), Command Prompt, and Registry Editor.

---

## Task 2: Windows Updates

**Windows Update** is a Microsoft service that delivers security updates, feature enhancements, and patches for Windows and other Microsoft products (such as Microsoft Defender).

- **Patch Tuesday:** Updates are typically released on the **2nd Tuesday of each month**. Urgent critical patches are pushed immediately without waiting for Patch Tuesday.
- **Access:** Located in *Settings*, or via Run / CMD:

```cmd
control /name Microsoft.WindowsUpdate
```

- **Windows 10+ Behavior:** Updates can no longer be ignored indefinitely. They can only be postponed before Windows automatically installs them and schedules a reboot.

> **Lab Note:** On the attached VM, Windows Update settings are marked as managed and no updates appear because the machine has no internet access to reach Microsoft.

---

## Task 3: Windows Security

**Windows Security** (found in *Settings*) is the central home to manage the built-in tools that protect your device and data.

### Core Protection Areas

- Virus & threat protection
- Firewall & network protection
- App & browser control
- Device security

### Status Icons

| Color | Meaning |
| :--- | :--- |
| 🟢 **Green** | Sufficiently protected; no recommended actions. |
| 🟡 **Yellow** | Safety recommendation available to review. |
| 🔴 **Red** | Warning; requires immediate attention. |

> **Note:** Because the attached VM runs Windows Server 2019, its interface looks slightly different from Windows 10 Home or Pro.

---

## Task 4: Virus & Threat Protection

Divided into **Current threats** and **Virus & threat protection settings**.

### Current Threats

- **Scan Options:**
  - **Quick scan:** Checks folders where threats are commonly found.
  - **Full scan:** Checks all files and running programs on the hard disk (can take more than one hour).
  - **Custom scan:** Checks user-selected files and locations.
- **Threat History:**
  - **Last scan:** Automatic scans performed by Windows Defender Antivirus.
  - **Quarantined threats:** Isolated threats prevented from running and periodically removed.
  - **Allowed threats:** Detected items manually permitted to run. Only allow them if you are 100% certain.

### Virus & Threat Protection Settings

- **Real-time protection:** Locates and stops malware from installing or running. Turned off on the offline lab VM for performance; keep enabled on personal devices unless using a third-party antivirus.
- **Cloud-delivered protection:** Faster protection using the latest threat data in the cloud.
- **Automatic sample submission:** Sends sample files to Microsoft to help protect everyone.
- **Controlled folder access (Ransomware protection):** Protects files, folders, and memory areas from unauthorized changes by malicious or unknown apps. Requires Real-time protection to be enabled.
- **Exclusions:** Files or folders excluded from Defender scans to reduce false positives. Excluded items can hide real threats, so use this feature carefully.
- **Notifications:** Alerts on critical device health and security events.
- **Updates:** Manually check for updated Windows Defender Antivirus definitions.

> **Tip:** Perform an on-demand scan on any file or folder by right-clicking it and selecting **Scan with Microsoft Defender**.

---

## Task 5: Firewall & Network Protection

A **firewall** controls what network traffic is, and isn't, allowed to pass in and out of a device through **ports** (like a security guard checking IDs at the door).

- **Shortcut Command:** Run `WF.msc` to open Windows Defender Firewall with Advanced Security.

### The 3 Firewall Profiles

| Profile | Applies To |
| :--- | :--- |
| **Domain** | Networks where the host can authenticate to a Domain Controller. |
| **Private** | User-assigned profile for trusted home or private networks. |
| **Public** | **Default profile.** Untrusted networks (coffee shops, airports, public Wi-Fi). |

- **Profile Options:** Turn the firewall on/off or block all incoming connections.
- **Allow an app through firewall:** View and manage which apps are allowed on Private and/or Public profiles.

> **Warning:** Leave Windows Defender Firewall enabled unless you are 100% confident in what you are doing.

---

## Task 6: App & Browser Control

Manages **Microsoft Defender SmartScreen** and **Exploit protection**.

- **Microsoft Defender SmartScreen:** Protects against phishing, malware websites/applications, and downloading potentially malicious files.
  - **Check apps and files:** Checks unrecognized apps and files from the web.
  - **Modes:** *Warn*, *Block*, or *Off*.
- **Exploit protection:** Built into Windows 10 and Windows Server 2019 to defend against exploit-based attacks.

> **Warning:** It is recommended to leave the default settings unless you are 100% confident in changing them.

---

## Task 7: Device Security

Covers low-level and hardware-backed security features:

- **Core Isolation (Memory Integrity):** Prevents attacks from inserting malicious code into high-security processes.
- **Security Processor, Trusted Platform Module (TPM):** A dedicated, tamper-resistant hardware cryptographic processor designed to carry out cryptographic operations and protect cryptographic keys.

---

## Task 8: BitLocker

**BitLocker Drive Encryption** protects data against theft or exposure from lost, stolen, or inappropriately decommissioned computers.

- Provides the strongest protection when paired with **TPM version 1.2 or later**, which protects user data and verifies that the computer was not tampered with while offline.

> **Lab Note:** BitLocker is not included in the attached TryHackMe VM.

---

## Task 9: Volume Shadow Copy Service (VSS)

**Volume Shadow Copy Service (VSS)** coordinates creating consistent point-in-time snapshots (**shadow copies**) of data for backup.

- **Storage Location:** Stored inside the `System Volume Information` folder on each drive with protection enabled.
- **When System Protection is enabled**, use *Advanced system settings* to:
  - Create a restore point.
  - Perform a system restore.
  - Configure restore settings.
  - Delete restore points.

> **Security Perspective:** Malware and ransomware writers frequently target and delete Volume Shadow Copies to prevent recovery without offline or off-site backups.

**Bonus Practice:** TryHackMe *Advent of Cyber 2, Day 23*.

---

## Task 10: Conclusion & Further Reading

### Living Off The Land (LOL)

Attackers often abuse legitimate, built-in Windows tools and utilities to stay undetected inside victim environments. This tactic is known as **Living Off The Land (LOL)**.

### Further Reading

- Antimalware Scan Interface (AMSI)
- Credential Guard
- Windows Hello
- Living Off The Land (LOLBAS)

---

## Quick Reference Cheat Sheet

| Command / Concept | Description |
| :--- | :--- |
| `control /name Microsoft.WindowsUpdate` | Open Windows Update via Run / CMD. |
| `WF.msc` | Open Windows Defender Firewall (Advanced Security). |
| **Patch Tuesday** | Second Tuesday of each month (regular Microsoft patch release). |
| **TPM** | Tamper-resistant hardware chip for cryptographic operations. |
| `System Volume Information` | Folder where Volume Shadow Copies (VSS) are stored. |
| **Living Off The Land** | Attackers abusing native Windows tools to stay undetected. |