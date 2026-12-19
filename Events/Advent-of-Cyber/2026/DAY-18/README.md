<div align="center">

## Living Off the Land (LOTL)

<p align="center">
  <img src="screenshots/pic1.png" alt="Day 18 — Homemade Completion Screen" width="700"/>
</p>

| Information | Details |
|---|---|
| **Platform** | TryHackMe |
| **Event** | Advent of Cyber 2026 |
| **Day** | 18 |
| **Topic** | Living Off the Land (LOTL) |
| **Category** | Blue Team / Threat Detection |
| **Focus** | LOLBins, PowerShell, Sysmon, and Persistence |

---

## 1. Introduction

Day 18 focuses on **Living Off the Land (LOTL)**, an attack technique in which adversaries abuse legitimate, pre-installed operating system tools to perform malicious activities.

Instead of introducing custom malware, attackers use trusted Windows utilities to execute commands, retrieve files, and establish persistence while blending into normal system administration activity.

In this challenge, McSkidy investigates suspicious outbound network activity from the workstation:

`WAREVILLE-DSKTP-007`

The objective is to reconstruct the GET Bandits' attack chain by analyzing Windows Sysmon event logs.

<p align="center">
  <img src="screenshots/pic2.png" alt="Workstation Desktop — task3-logs, task4-logs, task5-logs" width="700"/>
</p>

## 2. Learning Objectives

- Understand Living Off the Land (LOTL) and LOLBins.
- Explain why attackers abuse legitimate Windows utilities.
- Understand why LOTL techniques can evade traditional antivirus detection.
- Recognize suspicious PowerShell execution.
- Analyze Sysmon process creation, network connection, and file creation events.
- Understand persistence through Windows Scheduled Tasks.

## 3. Key Concepts

### 3.1 Living Off the Land (LOTL)

Living Off the Land refers to the abuse of legitimate tools already available on a compromised system.

These tools are normally used for administration, automation, and maintenance, but attackers can misuse them to perform malicious activities.

### 3.2 LOLBins

**LOLBins** stands for Living Off the Land Binaries.

These are legitimate system utilities that can be abused by attackers.

Examples covered in this room:

| Utility | Legitimate purpose |
|---|---|
| `powershell.exe` | Automation and system administration |
| `certutil.exe` | Certificate management |
| `bitsadmin.exe` | Background file transfers |
| `curl.exe` | Data transfer |
| `mshta.exe` | Running HTML applications |
| Scheduled Tasks | Automating system operations |

Reference: [LOLBAS Project](https://lolbas-project.github.io/)

### 3.3 Why LOTL Is Effective

- Trusted utilities may be allowed by security controls.
- Traditional signature-based antivirus focuses heavily on known malicious files.
- Malicious activity can blend into normal administrative operations.
- Fileless execution can leave fewer suspicious files on disk.

**Important:** LOTL does not mean an attack is undetectable. Detecting abnormal behavior is more important than simply trusting a process name or digital signature.

---

## 4. Investigation Walkthrough

The investigation reconstructs the intrusion through three main stages.

### Task 3 — From Phishing to LOTL Execution

**Log file:** `task3-logs.evtx`

The initial access involved a phishing campaign impersonating a Winter Paid Leave Program.

The victim encountered a fake CAPTCHA page that used a social engineering technique known as **ClickFix**.

Instead of performing a genuine verification, the page manipulated the victim into executing a command manually through the Windows Run dialog.

The investigation focuses on:

- PowerShell process creation.
- Encoded command-line arguments.
- Suspicious execution context.
- Outbound network connections.

<p align="center">
  <img src="screenshots/pic3.png" alt="Event Viewer — Sysmon Operational Logs on WAREVILLE-DSKTP-007" width="700"/>
</p>

**Sysmon events:**

| Event ID | Event type | Purpose |
|---|---|---|
| 1 | Process Creation | Identify the process and its execution context. |
| 3 | Network Connection | Examine network activity associated with the process. |

**Important indicators:**

- `explorer.exe` spawning `powershell.exe`.
- Encoded PowerShell command-line arguments.
- Hidden execution.
- Download-and-execute behavior.

**Key takeaway:** A legitimate Windows process can be abused as part of a malicious execution chain.

### Task 4 — Downloading the Malicious Executable

**Log file:** `task4-logs.evtx`

The next stage involves abusing `certutil.exe`, a legitimate Windows utility designed for certificate-related operations.

The attackers misuse this utility to retrieve a second-stage executable.

The investigation examines:

- Process creation activity.
- Associated network connections.
- File creation events.
- The relationship between the process, destination, and downloaded file.

**Sysmon events:**

| Event ID | Event type | Purpose |
|---|---|---|
| 1 | Process Creation | Identify the utility and its execution context. |
| 3 | Network Connection | Examine the associated network connection. |
| 11 | File Create | Identify files created on the workstation. |

**Key takeaway:** The process name alone is insufficient. Its arguments, parent process, network activity, and resulting file creation provide important investigative context.

### Task 5 — Keeping Access Through Persistence

**Log file:** `task5-logs.evtx`

After staging the second-stage executable, the GET Bandits establish persistence using Windows Scheduled Tasks.

Scheduled Tasks are legitimate Windows features used to execute operations automatically based on a schedule or trigger.

Attackers can abuse this functionality to maintain access after a restart or user logon.

The investigation focuses on:

- Suspicious process execution.
- Scheduled Task creation.
- Task naming and execution context.
- The relationship between the task and the staged executable.

**Verified Findings (`task5-logs.evtx`):**
* **Utility used for persistence:** `schtasks.exe`[cite: 3]
* **Sysmon Event ID observed:** `10` (Process accessed) — `PowerShell.exe` accessing `C:\Windows\System32\schtasks.exe`[cite: 3]
* **User context:** `SYSTEM`

**Key takeaway:** Legitimate automation features can become persistence mechanisms when used maliciously.

<p align="center">
  <img src="screenshots/pic4.png" alt="Task 5 — Event ID 10 showing PowerShell accessing schtasks.exe as SYSTEM" width="700"/>
</p>
---

## 5. Sysmon Event ID Reference

Sysmon provides detailed information about system activity, helping security analysts investigate suspicious behavior.

| Event ID | Description | Investigation purpose |
|---|---|---|
| 1 | Process Creation | Identify launched processes and their execution context. |
| 3 | Network Connection | Examine network communication associated with processes. |
| 10 | Process Accessed | Detect when one process accesses another (e.g., `PowerShell.exe` interacting with `schtasks.exe`). |
| 11 | File Create | Identify file creation activity on the system. |

Correlating these events helps analysts reconstruct suspicious activity instead of investigating isolated events.


---

## 6. Attack Chain Summary

The investigation presents the following sequence:

1. **Initial Access:** A phishing email directs the victim to a fake verification page.
2. **User Execution:** ClickFix social engineering tricks the victim into executing a command.
3. **LOTL Execution:** PowerShell is abused to retrieve and execute code.
4. **Second Stage:** `certutil.exe` is abused to download an executable.
5. **Persistence:** A Windows Scheduled Task is created via `schtasks.exe` running under the `SYSTEM` context to maintain access.


---

## 7. Detection and Defensive Lessons

This challenge highlights several important blue-team practices:

- Monitor unusual parent-child process relationships.
- Investigate suspicious command-line arguments.
- Pay attention to encoded PowerShell execution.
- Correlate process creation with network connections.
- Investigate unexpected file creation.
- Monitor Scheduled Task registration and execution.
- Apply the principle of least privilege.
- Focus on behavioral detection rather than relying exclusively on file signatures.

**Core lesson:** Security analysts should investigate what a legitimate tool is doing, not simply whether the tool itself is trusted.

---

## 8. Tools and References

| Resource | Purpose |
|---|---|
| [TryHackMe — Sysmon](https://tryhackme.com/room/sysmon) | Understanding Sysmon events |
| [TryHackMe — Log Analysis](https://tryhackme.com/room/loganalysis-aoc2026-84rlodr7fx) | Windows log investigation |
| [LOLBAS](https://lolbas-project.github.io/) | Windows LOLBins reference |
| [GTFOBins](https://gtfobins.org/) | Unix/Linux utility abuse reference |
| [CyberChef](https://gchq.github.io/CyberChef/) | Data decoding and analysis |
| [TryHackMe — Pyramid of Pain](https://tryhackme.com/room/pyramidofpainax) | Threat detection concepts |

---

## 9. Screenshots and Evidence

Screenshots collected during the investigation are stored in the `screenshots/` directory:

```text
DAY-18/
├── README.md
└── screenshots/
    ├── pic1.png
    ├── pic2.png
    ├── pic3.png
    └── pic4.png
```

---

## 10. Conclusion

Day 18 demonstrates why Living Off the Land attacks are challenging for traditional security solutions.

Attackers can abuse trusted Windows utilities to execute code, communicate externally, download files, and establish persistence without relying entirely on custom malware.

For blue-team analysts, understanding process behavior and correlating Sysmon events are essential skills for reconstructing an attack.

<div align="center">

**Learn. Practice. Document.**

</div>
