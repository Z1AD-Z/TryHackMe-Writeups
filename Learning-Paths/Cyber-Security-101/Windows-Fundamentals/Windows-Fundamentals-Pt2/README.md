#  Windows Fundamentals 2 — TryHackMe (Cyber Security 101)

![TryHackMe](https://img.shields.io/badge/TryHackMe-Cyber%20Security%20101-red?style=for-the-badge&logo=tryhackme)
![OS](https://img.shields.io/badge/OS-Windows-0078D6?style=for-the-badge&logo=windows)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge)

> A structured, easy-to-review summary of the **Windows Fundamentals 2** room from TryHackMe's **Cyber Security 101** path, covering core system utilities, troubleshooting tools, and basic Command Prompt commands.

---

##  Table of Contents

- [Task 2: System Configuration & Advanced System Settings](#task-2-system-configuration--advanced-system-settings)
- [Task 3: Change UAC Settings](#task-3-change-uac-settings)
- [Task 4: Computer Management (`compmgmt`)](#task-4-computer-management-compmgmt)
- [Task 5: System Information (`msinfo32`)](#task-5-system-information-msinfo32)
- [Task 6: Resource Monitor (`resmon`)](#task-6-resource-monitor-resmon)
- [Task 7: Command Prompt (`cmd`)](#task-7-command-prompt-cmd)
- [Task 8: Registry Editor (`regedit`)](#task-8-registry-editor-regedit)
- [Task 9: Conclusion](#task-9-conclusion)
- [Quick Reference Cheat Sheet](#-quick-reference-cheat-sheet)

---

## Task 2: System Configuration & Advanced System Settings

### System Configuration (`msconfig`)
- An advanced troubleshooting utility primarily used to diagnose startup issues. Requires **local administrator rights**.
- Contains **5 tabs**:
  1. **General:** Choose boot startup mode (*Normal*, *Diagnostic*, or *Selective*).
  2. **Boot:** Define various OS boot options.
  3. **Services:** Lists all configured system services (running or stopped) — background applications.
  4. **Startup:** *Not* a startup manager; Microsoft directs users to **Task Manager (`taskmgr`)**.
     - *Windows Server Note:* Unlike Windows 10/11, Windows Server hides startup items from both `taskmgr` and `msconfig`. To view user-level startup items on a Windows Server, press `Win + R` → type **`shell:startup`** → press Enter.
  5. **Tools:** Lists built-in Windows utilities with descriptions and a **Selected command** box to launch them via Run, CMD, or the **Launch** button.

### Advanced System Settings
Access by searching **View advanced system settings** (opens *System Properties*).
- **Performance & Virtual Memory (Page File):** Under *Advanced* → *Performance* → *Settings* → *Advanced*.
  - A **page file** acts as extra virtual memory when physical RAM is full.
  - Displays the drive storing the page file, initial/maximum size (MB), and whether Windows manages it automatically.
- **Startup and Recovery (Crash Dumps):** Under *Advanced* → *Startup and Recovery* → *Settings*.
  - Configures the crash dump generated on critical errors (e.g., BSOD) via the *Write debugging information* dropdown:
    - *Automatic memory dump*
    - *Kernel memory dump*
    - *Small memory dump (256 KB)*
    - *Complete memory dump*
    - *None*

---

## Task 3: Change UAC Settings

User Account Control (UAC) can be adjusted via a slider with **four security levels**:

| Level | Behavior |
| :--- | :--- |
| **Always notify** | Highest security. Prompts for app *and* user system changes; dims desktop (*Secure Desktop*). |
| **Notify for apps** | **Default.** Prompts only when apps try to make changes (not when you change Windows settings). |
| **Notify without dimming** | Same as *Notify for apps*, but without dimming the screen. |
| **Never notify** | Notifications turned off (not recommended). No warnings for any changes. |

---

## Task 4: Computer Management (`compmgmt`)

Divided into **three primary sections**: *System Tools*, *Storage*, and *Services and Applications*.

### 1. System Tools
- **Task Scheduler:** Automates running scripts or applications on a schedule (recurring, e.g., daily at 10:00 AM, or one-time), at logon, or at logoff.
  - View existing tasks under **Task Scheduler Library**.
  - Create new ones via **Create Basic Task** in the right pane (*Actions*).
- **Event Viewer:** Provides an audit trail of system activity across three panes (left: log provider tree, middle: event overview/summary, right: actions pane).
  - Contains **5 event types** and standard logs under **Windows Logs**.
  - *Next Step:* Explore the **Windows Event Log** room for deeper analysis.
- **Shared Folders:**
  - **Shares:** Lists shared folders, including default shares (`C$`) and remote admin shares (`ADMIN$`). Right-click → *Properties* to view **Permissions**.
  - **Sessions:** Users currently connected to shares.
  - **Open Files:** Folders/files currently accessed by connected users.
- **Local Users and Groups:** Same as `lusrmgr.msc` (covered in Windows Fundamentals 1).
- **Performance (`perfmon`):** Real-time and log-based performance monitoring for local or remote troubleshooting.
- **Device Manager:** View and configure attached hardware (e.g., disable devices).

### 2. Storage
- Includes *Windows Server Backup* (on Server OS) and **Disk Management**.
- **Disk Management** allows advanced storage operations:
  - Set up a new drive
  - Extend or shrink a partition
  - Assign or change a drive letter (e.g., `E:`)

### 3. Services and Applications
- **Services:** View all background services, statuses, executable paths, and service names (different from display names).
  - **Startup types** (*Right-click → Properties*):
    - *Automatic:* Starts at every system boot.
    - *Manual:* Starts only when triggered by a user or process.
    - *Disabled:* Cannot run at all.
- **WMI Control:** Configures **Windows Management Instrumentation (WMI)**, allowing scripts (VBScript, PowerShell) to manage Windows locally or remotely.
  - *Note:* `WMIC` is deprecated (since Windows 10 v21H1) and superseded by **Windows PowerShell**.

---

## Task 5: System Information (`msinfo32`)

Gathers a comprehensive view of hardware, components, and software environment. Divided into three main sections:
- **Hardware Resources:** Low-level hardware configuration details.
- **Components:** Details on installed hardware devices (e.g., Display, Input).
- **Software Environment:** OS-level and installed software details, including **Network Connections** and **Environment Variables** (e.g., `WINDIR`).

> **Alternate Paths for Environment Variables:**
> - `Control Panel > System and Security > System > Advanced system settings > Environment Variables`
> - `Settings > System > About > System info > Advanced system settings > Environment Variables`

**Tip:** Use the search bar at the bottom of `msinfo32` (e.g., select *Components* and search for `IP address`).

---

## Task 6: Resource Monitor (`resmon`)

Displays per-process and aggregate real-time usage across **4 sections/tabs** (with real-time graphs on the right pane):
- **CPU**
- **Memory**
- **Disk**
- **Network**

Allows advanced filtering, starting/stopping/pausing/resuming services, closing unresponsive apps, and analyzing **deadlocked processes** or **file-locking conflicts**.

---

## Task 7: Command Prompt (`cmd`)

Essential CLI commands for system information and network troubleshooting:

| Command | Description |
| :--- | :--- |
| `hostname` | Outputs the computer name |
| `whoami` | Outputs the currently logged-in user |
| `ipconfig` | Displays network address settings |
| `<command> /?` | Displays the help manual for a command (e.g., `ipconfig /?`) |
| `cls` | Clears the Command Prompt screen |
| `netstat` | Displays protocol statistics and active TCP/IP connections (supports flags like `-a`, `-b`, `-e`) |
| `net` | Manages network resources via sub-commands (`user`, `localgroup`, `use`, `share`, `session`) |
| `net help <sub-cmd>` | Displays help for `net` sub-commands (since `/?` does not work), e.g., `net help user` |

---

## Task 8: Registry Editor (`regedit`)

The **Windows Registry** is a central hierarchical database storing configuration data for:
- User profiles
- Installed applications and document associations
- Folder and icon property sheet settings
- Hardware configuration
- Ports in use

> **Warning:** The Registry is for advanced users. Incorrect modifications can break normal system operations.

---

## Task 9: Conclusion

Many of the tools covered in this room can be launched directly via **MSConfig**, the **Run dialog (`Win + R`)**, **Command Prompt**, or the **Start Menu** without needing to open MSConfig first.

---

##  Quick Reference Cheat Sheet

| Shortcut / Command | Utility |
| :--- | :--- |
| `msconfig` | System Configuration |
| `shell:startup` | User-level Startup folder (Run dialog) |
| `taskmgr` | Task Manager |
| `compmgmt.msc` | Computer Management |
| `perfmon` | Performance Monitor |
| `lusrmgr.msc` | Local Users and Groups |
| `msinfo32` | System Information |
| `resmon` | Resource Monitor |
| `cmd` | Command Prompt |
| `regedit` | Registry Editor |

---
