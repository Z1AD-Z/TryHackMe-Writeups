# Linux CLI Basics

Learner notes from my TryHackMe journey covering terminal navigation, locating hidden files, inspecting system information, and completing first-day CLI missions on a Linux workstation.

## Task 1: Introduction

* **CLI Meaning:** Command-line Interface — a text-based interface used to interact with and control a Linux system by typing commands.
* **Scenario:** First day as an IT Support Engineer on the Cyber Operations Support Team, stepping into the terminal to navigate the filesystem, read files, and gather system details.

## Task 2: Navigation Mission — "Find the Missing Notes"

* **Filesystem Navigation & Listing:**
  * `pwd`: Prints the current working directory path (`/home/ubuntu`).
  * `ls` / `ls -l` / `ls -al`: Lists directory contents, adds detailed permissions/sizes/timestamps (`-l`), and includes hidden dot-files (`-a`).
  * `cd <directory>` / `cd ..`: Moves into a specified directory or steps up one directory level.
* **Finding & Reading Files:**
  * `find ~ -name mission_brief.txt`: Located `/home/ubuntu/Documents/.research/archive/mission_brief.txt`.
  * `cat <file>`: Read `mission_brief.txt` and retrieved the mission flag (`FLAG:MISSION-FOUND`).

<p align="center">
  <img src="screenshots/p9.png" alt="Locating and Reading mission_brief.txt Using find and cat" width="700"/>
</p>

## Task 3: Investigating the System

* **System & Storage Checks:**
  * `whoami`: Printed the current user (`ubuntu`).
  * `uname -a`: Displayed kernel and system details (`Linux tryhackme 6.14.0-1018-aws #18~24.04.1-Ubuntu SMP Mon Nov 24 19:46:27 UTC 2025 x86_64 x86_64 x86_64 GNU/Linux`).
  * `df -h`: Checked human-readable disk usage (`68G` size, `11G` used, `58G` avail, `16%` used on `/dev/root`).
  * `/etc/os-release`: Inspected distribution details (`Ubuntu 24.04.1 LTS`, codename `noble`).

<p align="center">
  <img src="screenshots/p10.png" alt="Running whoami, uname -a, and df -h in the Terminal" width="700"/>
</p>

* **End-of-Day Mini Challenge:**
  * Used `find ~ -name day1_report.txt` to locate `/home/ubuntu/.logs/archive/day1_report.txt` and read it with `cat`, finding `FLAG:END-OF-DAY1`.

<p align="center">
  <img src="screenshots/p11.png" alt="Locating and Reading day1_report.txt for the Mini Challenge" width="700"/>
</p>

## Lab & Investigation Notes

* **Host & User:** `ubuntu@tryhackme` (`Ubuntu 24.04.1 LTS`, kernel `6.14.0-1018-aws`, `x86_64`)
* **Root Disk (`/dev/root`):** `68G` total, `11G` used, `58G` available (`16%` used)
* **Mission Brief Path & Flag:** `/home/ubuntu/Documents/.research/archive/mission_brief.txt` — `FLAG:MISSION-FOUND`
* **Day 1 Report Path & Flag:** `/home/ubuntu/.logs/archive/day1_report.txt` — `FLAG:END-OF-DAY1`