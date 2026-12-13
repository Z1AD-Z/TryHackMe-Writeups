# Operating Systems Introduction

Learner notes from my TryHackMe journey on what an operating system is, how it manages resources and security, and common OS types.

## What I Practiced

* **Role of an OS & Privilege Separation:** Coordinates hardware, apps, and system resources while separating privileged **kernel space** (direct hardware access) from restricted **user space** (standard apps using system calls).
* **Core OS Duties:**
  * **Process Management:** Schedules, prioritizes, and manages running programs.
  * **Memory Management:** Allocates/protects RAM and uses virtual memory when needed.
  * **File System Management:** Handles files, folders, paths, permissions, and metadata.
  * **User Management:** Manages accounts, authentication, and access permissions.
  * **Device Management:** Loads drivers and abstracts hardware for apps.
* **Built-In OS Security:** Enforces authentication, permissions, process isolation, and system protection.
* **GUI vs. CLI:**
  * **GUI:** Visual interaction via windows, icons, and menus.
  * **CLI:** Text-based commands offering speed, precision, and control.
* **OS Categories & Examples:**
  * **Desktop:** Windows (10, 11), macOS (Sonoma, Sequoia, Tahoe), Linux distributions (Ubuntu, Debian, Fedora).
  * **Server:** Windows Server (2016–2025), Linux server distros (Ubuntu Server, Debian, CentOS, Red Hat), Unix (AIX, Solaris).
  * **Mobile:** Android (14–16), iOS (17, 18, 26).
  * **Embedded & IoT:** Embedded Linux (OpenWrt, Ubuntu Core, Yocto) and Real-Time OSes (FreeRTOS, VxWorks, QNX).
  * **Virtual & Cloud:** Cloud/VM systems (Ubuntu LTS, Amazon Linux, Rocky Linux) and container-optimized OSes (Alpine Linux, Bottlerocket AWS, Flatcar Linux).

## Lab & Investigation Notes

* **Scenario:** Inspecting a gifted Ubuntu machine starting with **About This Computer** (System Monitor) and the **Home** directory on the Desktop.