#  Windows Fundamentals (Parts 1–3) — TryHackMe (Cyber Security 101)

![TryHackMe](https://img.shields.io/badge/TryHackMe-Cyber%20Security%20101-red?style=for-the-badge&logo=tryhackme)
![OS](https://img.shields.io/badge/OS-Windows-0078D6?style=for-the-badge&logo=windows)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge)

> A complete, structured, copy-ready summary of all three **Windows Fundamentals** rooms (**Part 1, Part 2, and Part 3**) from TryHackMe's **Cyber Security 101** path.

---

##  Table of Contents

- [Part 1: OS Basics, File System & Accounts](#-part-1-os-basics-file-system--accounts)
  - [Windows Editions](#windows-editions)
  - [The Desktop (GUI)](#the-desktop-gui)
  - [The File System (NTFS)](#the-file-system-ntfs)
  - [Windows & System32 Folders](#windows--system32-folders)
  - [User Accounts, Profiles & Permissions](#user-accounts-profiles--permissions)
  - [User Account Control (UAC)](#user-account-control-uac)
  - [Settings, Control Panel & Task Manager](#settings-control-panel--task-manager)
- [Part 2: System Utilities & Command Prompt](#-part-2-system-utilities--command-prompt)
  - [System Configuration (`msconfig`) & Advanced Settings](#system-configuration-msconfig--advanced-settings)
  - [Change UAC Settings](#change-uac-settings)
  - [Computer Management (`compmgmt.msc`)](#computer-management-compmgmtmsc)
  - [System Information (`msinfo32`)](#system-information-msinfo32)
  - [Resource Monitor (`resmon`)](#resource-monitor-resmon)
  - [Command Prompt (`cmd`)](#command-prompt-cmd)
  - [Registry Editor (`regedit`)](#registry-editor-regedit)
- [Part 3: Built-in Security Features](#-part-3-built-in-security-features)
  - [Windows Updates](#windows-updates)
  - [Windows Security](#windows-security)
  - [Virus & Threat Protection](#virus--threat-protection)
  - [Firewall & Network Protection](#firewall--network-protection)
  - [App & Browser Control](#app--browser-control)
  - [Device Security & TPM](#device-security--tpm)
  - [BitLocker](#bitlocker)
  - [Volume Shadow Copy Service (VSS)](#volume-shadow-copy-service-vss)
  - [Living Off The Land (LOL)](#living-off-the-land-lol)
- [Active Directory Basics](#active-directory-basics)
- [ Master Quick Reference Cheat Sheet](#-master-quick-reference-cheat-sheet)


---

#  Part 1: OS Basics, File System & Accounts

## Windows Editions

Windows dates back to **1985** and dominates both home and corporate environments, making it a primary target for hackers and malware writers.

| Version | Notes |
| :--- | :--- |
| **Windows XP** | Long-running favorite; its EOL caused major corporate migration challenges. |
| **Windows Vista** | Major overhaul with stability issues; quickly phased out. |
| **Windows 7** | Became the corporate successor to XP; now End of Support. |
| **Windows 8.x** | Short-lived, similar to Vista. |
| **Windows 10** | Semi-Annual Channel support continued until **October 14, 2025**. |
| **Windows 11** | Current desktop OS (released **October 5, 2021**). Editions: **Home** and **Pro**. |
| **Windows Server 2025** | Current server OS version. |

> **Lab Note:** The TryHackMe attached VM runs **Windows Server 2019 Standard** (visible via *System Information*).

---

## The Desktop (GUI)

After authenticating with local or **Active Directory** credentials, you land on the Desktop:

1. **The Desktop:** Shortcuts, files, and folders. Right-click for **Display settings** (resolution/orientation; some disabled in RDP) or **Personalize** (wallpaper, themes, fonts).
2. **Start Menu:** Uses the Windows logo with 3 sections:
   - *Left Rail:* Account actions (settings, lock, sign out), Documents, Pictures, Settings, Power (disconnect RDP, shut down, restart).
   - *Middle List:* Recently added apps and alphabetical list of installed apps (click any letter for the jump grid).
   - *Right Panel:* **Tiles** (right-click to resize, unpin, or view properties; add via *Pin to Start*).
3. **Search Box (Cortana):** Search files, apps, and settings.
4. **Task View:** Switch between open windows and virtual desktops.
5. **Taskbar:** Shows open and pinned apps with hover preview thumbnails.
6. **Toolbars:** Optional components toggled by right-clicking the taskbar.
7. **Notification Area:** Bottom-right corner showing date, time, volume, and network icons.

---

## The File System (NTFS)

Modern Windows uses **NTFS (New Technology File System)**, replacing **FAT16/FAT32** (still used on USBs/MicroSDs) and **HPFS**.

- **Journaling file system:** Automatically repairs files/folders after a failure using a log file.
- **Advantages over FAT:** Files larger than **4 GB**, granular permissions, compression, and **EFS** (Encrypting File System).
- **Permissions** (*Right-click → Properties → Security*): `Full control`, `Modify`, `Read & Execute`, `List folder contents`, `Read`, `Write`.
- **Alternate Data Streams (ADS):** NTFS-specific attribute allowing files to store hidden streams beyond the default `$DATA` stream.
  - Not shown natively in Windows Explorer; inspect with **PowerShell** or third-party tools.
  - Abused by malware to hide data, but also used legitimately (e.g., marking files downloaded from the internet).
  - *Bonus Practice:* TryHackMe *Advent of Cyber 2, Day 21*.

---

## Windows & System32 Folders

- **`C:\Windows`** holds the OS (represented by the **`%windir%`** environment variable).
- **`C:\Windows\System32`** holds critical OS files and core administrative tools.

> **Caution:** Deleting files inside `System32` can render Windows completely inoperable.

---

## User Accounts, Profiles & Permissions

- **Administrator:** Can make system-wide changes (manage users/groups, modify settings, install software).
- **Standard User:** Limited to their own files/folders; cannot perform system-level changes.
- **User Profiles:** Stored under **`C:\Users\<Username>`**, created on first login by the **User Profile Service**. Default folders: `Desktop`, `Documents`, `Downloads`, `Music`, `Pictures`.
- **Management:**
  - *Settings:* Start Menu → `Other users`
  - *Local Users and Groups:* `Win + R` → **`lusrmgr.msc`** (manage **Users** and **Groups**; users inherit permissions from assigned groups).

---

## User Account Control (UAC)

Introduced in **Windows Vista** to prevent malware from silently inheriting elevated administrator privileges.

- Even administrator accounts do **not** run elevated by default.
- Executables requiring elevation show a **shield icon**.
- Standard users are prompted for an admin password; ignoring the prompt blocks installation.

> **Note:** By default, UAC does **not** apply to the built-in local `Administrator` account.

---

## Settings, Control Panel & Task Manager

- **Settings:** Modern primary UI (introduced in Windows 8). Some links redirect to Control Panel (e.g., *Network & Internet → Change adapter options*).
- **Control Panel:** Legacy/complex configurations. Use **Programs → Programs and Features** to inspect installed software, publishers, and versions.
- **Task Manager (`taskmgr`):** *Right-click Taskbar → Task Manager*. Click **More details** to leave Simple View and inspect apps, processes, and **Performance** metrics (CPU, RAM, etc.).

---

#  Part 2: System Utilities & Command Prompt

## System Configuration (`msconfig`) & Advanced Settings

Requires **local administrator rights**. Used to diagnose startup issues across **5 tabs**:

1. **General:** Boot mode (*Normal*, *Diagnostic*, or *Selective*).
2. **Boot:** OS boot options.
3. **Services:** Lists all background services (running or stopped).
4. **Startup:** Points to **Task Manager (`taskmgr`)**.
   - *Windows Server Note:* Startup items do not appear in `taskmgr` or `msconfig` on Windows Server. Access user startup items via `Win + R` → **`shell:startup`**.
5. **Tools:** Built-in utilities with descriptions and a **Selected command** box.

### Advanced System Settings

Search **View advanced system settings** to open *System Properties*:

- **Performance / Virtual Memory (Page File):** *Advanced → Performance → Settings → Advanced*. Shows page file drive, initial/maximum size (MB), and automatic management status.
- **Startup and Recovery (Crash Dumps):** *Advanced → Startup and Recovery → Settings*. Configures BSOD crash dump types:
  - *Automatic memory dump*, *Kernel memory dump*, *Small memory dump (256 KB)*, *Complete memory dump*, or *None*.

---

## Change UAC Settings

| Slider Level | Behavior |
| :--- | :--- |
| **Always notify** | Highest security. Prompts for app *and* user changes; dims desktop (*Secure Desktop*). |
| **Notify for apps** | **Default.** Prompts only when apps make changes. |
| **Notify without dimming** | Same as above, without dimming the screen. |
| **Never notify** | Notifications off (not recommended). |

---

## Computer Management (`compmgmt.msc`)

Organized into **three sections**:

1. **System Tools:**
   - **Task Scheduler:** Automates scripts/apps on a schedule, at logon, or at logoff (*Task Scheduler Library* / *Create Basic Task*).
   - **Event Viewer:** Audit trail of system activity (3 panes: log tree, event summary, actions). Contains 5 event types and standard **Windows Logs**.
   - **Shared Folders:** Lists **Shares** (including `C$`, `ADMIN$`), active **Sessions**, and **Open Files**.
   - **Local Users and Groups:** Same as `lusrmgr.msc`.
   - **Performance (`perfmon`):** Real-time and log-based performance monitoring.
   - **Device Manager:** View and configure attached hardware.
2. **Storage:**
   - **Disk Management:** Initialize drives, extend/shrink partitions, assign/change drive letters (e.g., `E:`).
3. **Services and Applications:**
   - **Services:** View status, executable path, service name, and startup type (`Automatic`, `Manual`, `Disabled`).
   - **WMI Control:** Manages **Windows Management Instrumentation (WMI)**. *(Note: `WMIC` is deprecated; superseded by PowerShell.)*

---

## System Information (`msinfo32`)

Comprehensive hardware and software overview across three sections:

- **Hardware Resources**
- **Components** (e.g., Display, Input)
- **Software Environment** (includes **Network Connections** and **Environment Variables** such as `WINDIR`)

> **Tip:** Use the search bar at the bottom of `msinfo32` (e.g., select *Components* and search `IP address`).

---

## Resource Monitor (`resmon`)

Displays real-time per-process and aggregate usage across **4 tabs** with live graphs:

**CPU** | **Memory** | **Disk** | **Network**

Useful for filtering processes, managing services, closing unresponsive apps, and resolving **deadlocks** or **file-locking conflicts**.

---

## Command Prompt (`cmd`)

| Command | Description |
| :--- | :--- |
| `hostname` | Displays the computer name |
| `whoami` | Displays the currently logged-in user |
| `ipconfig` | Displays network address settings |
| `<command> /?` | Displays the help manual (e.g., `ipconfig /?`) |
| `cls` | Clears the screen |
| `netstat` | Displays protocol statistics and active TCP/IP connections (e.g., `-a`, `-b`, `-e`) |
| `net` | Manages network resources (`user`, `localgroup`, `use`, `share`, `session`) |
| `net help <sub-cmd>` | Help for `net` sub-commands (e.g., `net help user`) |

---

## Registry Editor (`regedit`)

The **Windows Registry** is a central hierarchical database storing configuration data for user profiles, installed apps, document types, folder/icon properties, hardware, and ports in use.

> **Warning:** Incorrect Registry edits can break normal system operations.

---

#  Part 3: Built-in Security Features

## Windows Updates

Delivers security patches, feature updates, and updates for Microsoft products (e.g., Defender).

- **Patch Tuesday:** Released on the **2nd Tuesday of each month** (urgent patches are pushed immediately).
- **Access:** Via *Settings*, or from Run / CMD:

```cmd
control /name Microsoft.WindowsUpdate
```

> **Note:** On Windows 10 and later, updates can only be postponed, not ignored indefinitely.

---

## Windows Security

Central security hub in Settings covering **4 protection areas**:

1. Virus & threat protection
2. Firewall & network protection
3. App & browser control
4. Device security

| Status Icon | Meaning |
| :---: | :--- |
| 🟢 **Green** | Sufficiently protected; no actions needed. |
| 🟡 **Yellow** | Safety recommendation to review. |
| 🔴 **Red** | Warning; requires immediate attention. |

---

## Virus & Threat Protection

- **Scan Options:** *Quick scan*, *Full scan* (can take more than 1 hour), and *Custom scan*.
- **Threat History:** Last scan, quarantined threats, and allowed threats.
- **Key Settings:**
  - **Real-time protection:** Blocks malware in real time. (Disabled on the offline lab VM for performance; keep it **ON** on personal devices.)
  - **Cloud-delivered protection** and **Automatic sample submission**.
  - **Controlled folder access (Ransomware protection):** Blocks unauthorized apps from modifying protected folders (requires Real-time protection).
  - **Exclusions:** Skips selected files/folders during scans to avoid false positives. *(Use with caution.)*
- **On-demand scan:** *Right-click any file/folder → Scan with Microsoft Defender*.

---

## Firewall & Network Protection

Controls incoming and outgoing network traffic through ports. Open advanced settings with `WF.msc`.

| Profile | Applies To |
| :--- | :--- |
| **Domain** | Networks connected to a Domain Controller. |
| **Private** | Trusted home/private networks. |
| **Public** | **Default.** Untrusted networks (cafés, airports, public Wi-Fi). |

Includes options to toggle the firewall, block all incoming connections, and allow apps through the firewall per profile.

---

## App & Browser Control

- **Microsoft Defender SmartScreen:** Protects against phishing, malware sites, and malicious downloads. Set to *Warn*, *Block*, or *Off*.
- **Exploit protection:** Built-in defense against exploit-based attacks (keep the default settings).

---

## Device Security & TPM

- **Core Isolation (Memory Integrity):** Prevents malicious code injection into high-security processes.
- **Trusted Platform Module (TPM):** Tamper-resistant hardware crypto-processor chip for secure cryptographic operations.

---

## BitLocker

Full-drive encryption protecting against data theft from lost, stolen, or decommissioned devices.

- Provides maximum protection when paired with **TPM 1.2 or later**.

---

## Volume Shadow Copy Service (VSS)

Creates point-in-time snapshots (**shadow copies**) stored in the `System Volume Information` folder on protected drives.

- Enables creating restore points, performing system restores, and configuring or deleting restore points.

> **Security Note:** Ransomware often targets and deletes VSS copies to block recovery. Keep offline or off-site backups.

*Bonus Practice:* TryHackMe *Advent of Cyber 2, Day 23*.

---

## Living Off The Land (LOL)

Attackers frequently abuse legitimate, built-in Windows tools and utilities to blend in and avoid detection, a tactic known as **Living Off The Land**.

**Further Reading:** AMSI · Credential Guard · Windows Hello · LOLBAS

---
# Active Directory Basics

> **Lab domain:** `thm.local`

## AD Core Concepts

| Term | Description |
| :--- | :--- |
| **Active Directory (AD)** | Centralized directory of users, computers, groups and resources in a Windows network. |
| **Domain Controller (DC)** | Windows Server running **AD DS**. Stores `ntds.dit`, handles authentication and distributes GPOs. |
| **Windows Domain** | Users and computers centrally administered via AD. |
| **Security Principal** | An object that can be authenticated and granted permissions (users, machines, security groups). |

## AD Objects & Default Groups

- **Users:** People or services (e.g., IIS, MSSQL).
- **Machines:** Named `HOSTNAME$` (e.g., `DC01$`), with long random passwords that rotate automatically.

| Group | Rights |
| :--- | :--- |
| `Domain Admins` | Full control over the domain, including DCs |
| `Server Operators` | Administer DCs; cannot change admin group memberships |
| `Backup Operators` | Access any file regardless of NTFS permissions |
| `Account Operators` | Create or modify non-admin accounts and groups |
| `Domain Users` / `Domain Computers` / `Domain Controllers` | All users / computers / DCs in the domain |

## OUs vs. Security Groups

| Feature | Organizational Unit (OU) | Security Group |
| :--- | :--- | :--- |
| **Purpose** | Apply GPOs and delegate admin rights | Grant permissions to resources |
| **Membership** | Only one OU per object | Multiple groups |

- **Default containers:** `Builtin`, `Computers`, `Users`, `Managed Service Accounts`. GPOs cannot be linked directly to them (`Domain Controllers` is an OU).
- **Deleting a protected OU:** **View → Advanced Features**, then **Properties → Object** and uncheck *Protect object from accidental deletion*.

## Delegation

Lets non-Domain Admins (e.g., Helpdesk) perform specific tasks on an OU.

```powershell
# Reset a user's password
Set-ADAccountPassword sophie -Reset -NewPassword (Read-Host -AsSecureString -Prompt 'New Password') -Verbose

# Force a password change at next logon
Set-ADUser -ChangePasswordAtLogon $true -Identity sophie -Verbose
```

## Group Policy Objects (GPOs)

- **Computer Configuration:** Applies to machine accounts.
- **User Configuration:** Applies to user accounts.
- **Security Filtering:** Limits who receives the GPO (default: `Authenticated Users`).
- **Distribution:** Through the `SYSVOL` share on each DC.
- **Force sync:** `gpupdate /force`

## Authentication Protocols

### Kerberos (default)

1. **AS-REQ / AS-REP:** The client proves knowledge of its password and receives a **TGT** and session key from the KDC.
2. **TGS-REQ / TGS-REP:** The client sends the TGT and an **SPN**, and receives a **TGS** and service session key.
3. **AP-REQ:** The client presents the TGS to the service.

### NetNTLM (legacy)

1. The server sends a random challenge.
2. The client answers with a response computed from its NTLM hash.
3. The server has the DC validate it. The password is never sent.

## Trees, Forests & Trusts

- **Tree:** Domains sharing a namespace (`uk.thm.local`, `us.thm.local`).
- **Forest:** Trees with different namespaces joined together (`thm.local`, `mht.local`).
- **Enterprise Admins:** Admin rights across the whole forest.
- **One-way trust:** If `AAA` trusts `BBB`, users in `BBB` can be authorized in `AAA`.
- **Two-way trust:** Both directions (default within trees and forests).

## AD Attack Mapping

| Concept | Attack | How it works |
| :--- | :--- | :--- |
| `krbtgt` hash | **Golden Ticket** | Forge TGTs for any user |
| SPN accounts | **Kerberoasting** | Request a TGS and crack it offline |
| NetNTLM | **LLMNR Poisoning / Relay** | Capture or relay authentication |
| `SYSVOL` | **GPP Passwords** | Find leaked credentials |
| Backup Operators | **Credential Dumping** | Copy `SAM`, `SYSTEM`, `ntds.dit` |
| Delegation | **ACL / RBCD Abuse** | Exploit excessive rights |
| Trusts | **Domain Pivoting** | Escalate from child to root domain |

---

#  Master Quick Reference Cheat Sheet

| Command / Path / Term | Purpose |
| :--- | :--- |
| `%windir%` | Environment variable for the Windows directory (`C:\Windows`) |
| `C:\Windows\System32` | Critical OS files and built-in tools |
| `C:\Users\<username>` | User profile directory |
| `$DATA` | Default NTFS data stream |
| `lusrmgr.msc` | Local Users and Groups |
| `msconfig` | System Configuration |
| `shell:startup` | User-level Startup folder (Run dialog) |
| `taskmgr` | Task Manager |
| `compmgmt.msc` | Computer Management |
| `perfmon` | Performance Monitor |
| `msinfo32` | System Information |
| `resmon` | Resource Monitor |
| `cmd` | Command Prompt |
| `regedit` | Registry Editor |
| `control /name Microsoft.WindowsUpdate` | Open Windows Update |
| `WF.msc` | Windows Defender Firewall (Advanced Security) |
| `System Volume Information` | Storage folder for Volume Shadow Copies (VSS) |
| **Patch Tuesday** | 2nd Tuesday of each month (Microsoft patch release) |