# Windows CLI Basics

Learner notes from my TryHackMe journey covering the Windows Command Prompt (`CMD`), filesystem navigation, locating and reading files, and gathering system and network details.

## Task 1: Introduction

- **Windows Command Line (`CMD`):** A text-based interface for interacting with Windows by typing commands instead of clicking through menus and folders.
- **Why It Matters in Security:** Many attacks, investigations, and troubleshooting tasks involve Windows endpoints, and the command line provides speed, precision, and control.
- **Scenario:** Day 2 of an internship, using Command Prompt to explore the filesystem, locate a missing file, and collect basic system and network information.

## Task 2: Windows CLI — Navigating Files and Finding Your First File

- **Directory Navigation & Listing:**
  - `cd`: Displays the current working directory path when run without arguments, or changes into a target folder (`cd <folder_name>` / `cd ..` to move up one level).
  - `dir`: Lists visible files and folders in the current directory.
  - `dir /a`: Includes hidden files and folders (hidden items are not secret, just hidden by default).

<p align="center">
  <img src="screenshots/p12.png" alt="Running whoami and dir in C:\Users\Administrator" width="700"/>
</p>

<p align="center">
  <img src="screenshots/p13.png" alt="Listing Hidden Files and Folders with dir /a" width="700"/>
</p>

- **Searching & Reading Files:**
  - `dir /s task_brief.txt`: Recursively searches from the current directory through subfolders to locate `task_brief.txt` and show its full path.
  - `type task_brief.txt`: Prints the contents of the file directly in Command Prompt.

<p align="center">
  <img src="screenshots/p14.png" alt="Searching for task_brief.txt Using dir /s" width="700"/>
</p>

<p align="center">
  <img src="screenshots/p15.png" alt="Navigating to Folder and Reading task_brief.txt with type" width="700"/>
</p>

## Task 3: Gathering System Information on Windows

- **Identity & Hostname:**
  - `whoami`: Displays the current logged-in user account and domain context (`thmlab\administrator`).
  - `hostname`: Prints the computer's network host name (`THMLAB`).
- **OS & Network Details:**
  - `systeminfo`: Displays detailed OS and hardware information, including **OS Name** (`Microsoft Windows Server 2019 Datacenter`), **OS Version** (`10.0.17763 N/A Build 17763`), and **System Type** (`x64-based PC`).
  - `ipconfig`: Displays network adapter settings, including **IPv4 Address** and **Default Gateway**.

<p align="center">
  <img src="screenshots/p16.png" alt="Running systeminfo in Command Prompt" width="700"/>
</p>

## Lab & Investigation Notes

- **Target File:** `task_brief.txt`
- **Discovered File Path:** `C:\Users\Administrator\Documents\Notes\research_yn6\exports_imv\screenshots\notes_wi6\task_brief.txt`[cite: 14, 15]
- **Task Brief Flag:** `FLAG:TASK-BRIEF-FOUND`
- **System Details:** `THMLAB` (`thmlab\administrator`), `Microsoft Windows Server 2019 Datacenter`, Build `17763`, `x64-based PC`, `4,048 MB` physical memory