#  Windows Fundamentals — TryHackMe (Cyber Security 101)

![TryHackMe](https://img.shields.io/badge/TryHackMe-Cyber%20Security%20101-red?style=for-the-badge&logo=tryhackme)
![OS](https://img.shields.io/badge/OS-Windows-0078D6?style=for-the-badge&logo=windows)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge)

> A structured, easy-to-review summary of the **Windows Fundamentals** room from TryHackMe's **Cyber Security 101** path.

---

##  Table of Contents

- [Task 1: Windows Editions](#task-1-windows-editions)
- [Task 3: The Desktop (GUI)](#task-3-the-desktop-gui)
- [Task 4: The File System (NTFS)](#task-4-the-file-system-ntfs)
- [Task 5: The Windows & System32 Folders](#task-5-the-windows--system32-folders)
- [Task 6: User Accounts, Profiles, and Permissions](#task-6-user-accounts-profiles-and-permissions)
- [Task 7: User Account Control (UAC)](#task-7-user-account-control-uac)
- [Task 8: Settings, Control Panel & Task Manager](#task-8-settings-control-panel--task-manager)
- [Task 10: Conclusion](#task-10-conclusion)
- [Quick Reference Cheat Sheet](#-quick-reference-cheat-sheet)

---

## Task 1: Windows Editions

Windows dates back to **1985** and is the dominant OS in both home and corporate environments—making it a prime target for hackers and malware writers.

### Version History Highlights
| Version | Notes |
| :--- | :--- |
| **Windows XP** | Widely popular for a long time; its EOL caused major migration challenges for organizations. |
| **Windows Vista** | Complete overhaul with many issues; quickly phased out. |
| **Windows 7** | Replaced XP as the viable corporate standard; now reached End of Support. |
| **Windows 8.x** | Short-lived, similar to Vista. |
| **Windows 10** | Semi-Annual Channel support continued until **October 14, 2025**. |
| **Windows 11** | Current desktop OS (released **October 5, 2021**). Comes in **Home** and **Pro** editions. |
| **Windows Server 2025** | Current server OS version. |

> **Lab Note:** The TryHackMe attached VM runs **Windows Server 2019 Standard** (visible via *System Information*).

---

## Task 3: The Desktop (GUI)

After logging in with valid local or **Active Directory** credentials, you land on the Windows Desktop (GUI).

### Main GUI Components
1. **The Desktop** — Holds shortcuts to programs, folders, and files. Right-click to arrange icons, create items, open **Display settings** (resolution/orientation), or **Personalize** (wallpaper, themes, fonts).
   - *Note:* Some display settings are disabled in a Remote Desktop (RDP) session.
2. **Start Menu** — Replaced the "Start" text with the Windows Logo. Broken into 3 sections:
   - *Left Rail:* Account actions (change settings, lock, sign out), Documents, Pictures, Settings (gear), Power (disconnect RDP, shut down, restart). Expand via the hamburger icon.
   - *Middle List:* Recently added apps at the top, followed by all installed apps in alphabetical order (click any letter heading for an alphabet jump grid).
   - *Right Panel:* **Tiles** (right-click to resize, unpin, or view properties; add apps via *Pin to Start*).
3. **Search Box (Cortana)** — Quickly search files, apps, and settings.
4. **Task View** — View and switch between open windows/virtual desktops.
5. **Taskbar** — Displays currently open (or pinned) apps. Hover for preview thumbnails and tooltips.
6. **Toolbars** — Optional components toggled via right-clicking the taskbar.
7. **Notification Area** — Bottom-right corner displaying date, time, volume, and network icons. Customizable in *Taskbar settings*.

---

## Task 4: The File System (NTFS)

Modern Windows uses **NTFS (New Technology File System)**, replacing older systems like **FAT16/FAT32** (still common on USBs/MicroSDs) and **HPFS**.

### Why NTFS?
NTFS is a **journaling file system**—it can automatically repair files/folders after a failure using a log file. Key advantages over FAT:
- Supports files larger than **4 GB**
- Granular **permissions** on files and folders
- File and folder **compression**
- **Encryption** via EFS (Encrypting File System)

### NTFS Permissions
To view permissions: `Right-click file/folder` → **Properties** → **Security tab**.
- **Full control**
- **Modify**
- **Read & Execute**
- **List folder contents**
- **Read**
- **Write**

### Alternate Data Streams (ADS)
- NTFS-specific file attribute. Every file has at least one data stream (`$DATA`), and ADS allows additional hidden streams.
- **Not shown natively** in Windows Explorer; can be inspected with **PowerShell** or third-party tools.
- **Security perspective:** Malware writers use ADS to hide data, though it also has legitimate uses (e.g., marking files downloaded from the internet).
- *Bonus Practice:* TryHackMe *Advent of Cyber 2 — Day 21*.

---

## Task 5: The Windows & System32 Folders

- **`C:\Windows`** traditionally holds the Windows OS, though it can reside on another drive/folder.
- Represented by the system environment variable **`%windir%`**.
  - Environment variables store OS info such as the system path, processor count, and temp folder locations.
- **`System32`** (`C:\Windows\System32`) holds critical operating system files and many core administrative tools.

> **Caution:** Deleting files or folders inside `System32` can render Windows completely inoperable.

---

## Task 6: User Accounts, Profiles, and Permissions

Local Windows accounts fall into two primary types:
- **Administrator:** Full system changes (add/delete users, modify groups, change system settings, install software).
- **Standard User:** Can only modify their own files/folders; cannot perform system-level changes.

### User Profiles
- Stored under **`C:\Users\<Username>`** (e.g., `C:\Users\Max`).
- Created on first login by the **User Profile Service**.
- Default subfolders include: `Desktop`, `Documents`, `Downloads`, `Music`, and `Pictures`.

### Managing Users & Groups
1. **Settings:** Start Menu → Search `Other users` → *System Settings > Other users* (Admins can add users, remove users, or change account types).
2. **Local Users and Groups (`lusrmgr.msc`):** Press `Win + R` (Run dialog) → type `lusrmgr.msc`.
   - Contains **Users** and **Groups** folders.
   - Users assigned to a group inherit that group's permissions (a user can belong to multiple groups).

---

## Task 7: User Account Control (UAC)

Most home users log in as local administrators, which increases malware risk since malicious programs inherit the user's elevated privileges.

**User Account Control (UAC)** (introduced in Windows Vista) mitigates this:
- Even administrator sessions do **not** run elevated by default.
- When an action requires higher privileges, Windows prompts the user for confirmation.
- Programs requiring elevation display a **shield icon** on their executable icon.
- For a **Standard User**, the UAC prompt asks for an administrator password. If ignored/timed out, the installation is blocked.

> **Note:** By default, UAC does **not** apply to the built-in local `Administrator` account.

---

## Task 8: Settings, Control Panel & Task Manager

### Settings vs. Control Panel
| Feature | Settings | Control Panel |
| :--- | :--- | :--- |
| **Introduced** | Windows 8 (tablet-friendly) | Legacy Windows |
| **Role** | Primary modern UI for system changes | More complex/legacy configurations |
| **Tip** | Some Settings links redirect straight to Control Panel (e.g., *Network & Internet → Change adapter options*). | Use **Programs → Programs and Features** to inspect installed software, publishers, and versions. |

> **Tip:** If unsure where a setting lives, search for it in the **Start Menu** (e.g., `"wallpaper"`).

### Task Manager
- Access via `Right-click Taskbar → Task Manager`.
- Opens in **Simple View** by default; click **More details** to see running applications, processes, and **Performance** metrics (CPU, RAM, etc.).
- *Next Step:* Explore the TryHackMe **Core Windows Processes** room to learn what each core process does.

---

## Task 10: Conclusion

This room serves as a foundational overview of the Windows operating system. Each topic covered here has deeper intermediate and advanced layers—continue practicing with the next rooms in the **Windows Fundamentals** series and **Core Windows Processes**.

---

##  Quick Reference Cheat Sheet

| Command / Path | Purpose |
| :--- | :--- |
| `%windir%` | Environment variable for the Windows directory (`C:\Windows`) |
| `C:\Windows\System32` | Critical OS files and built-in tools |
| `C:\Users\<username>` | User profile directory |
| `lusrmgr.msc` | Open Local Users and Groups management |
| `Win + R` | Open the Run dialog box |
| `$DATA` | Default NTFS data stream |

---

