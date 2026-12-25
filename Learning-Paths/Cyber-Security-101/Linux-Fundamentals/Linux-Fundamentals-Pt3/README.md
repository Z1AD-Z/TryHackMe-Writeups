# Linux Fundamentals Part 3

<p align="center">
  <b>TryHackMe — Cyber Security 101</b><br/>
  Text Editors, General Utilities, Processes, Services, Automation, and System Logs
</p>

---

## Overview

**Linux Fundamentals Part 3** builds upon the knowledge acquired in Parts 1 and 2 and introduces additional Linux system administration concepts.

This room focuses on working with terminal-based text editors, downloading and transferring files, managing processes and services, executing commands in the background, automating tasks, managing software packages, and monitoring system logs.

These concepts are particularly important in cybersecurity because security professionals frequently interact with Linux servers, investigate running processes, manage system services, automate administrative tasks, and analyze logs to identify suspicious activity.

### Challenge Information

| Category | Details |
|---|---|
| Platform | TryHackMe |
| Learning Path | Cyber Security 101 |
| Room | Linux Fundamentals Part 3 |
| Main Topic | Linux System Administration |
| Environment | Linux Terminal |
| Status | Completed |

---

## Learning Objectives

By completing this room, I learned how to:

- Use terminal-based text editors such as Nano and Vim.
- Download files using `wget`.
- Transfer files securely using SCP.
- Host a simple HTTP server using Python.
- Understand Linux processes and Process IDs (PIDs).
- Monitor and manage running processes.
- Understand and manage Linux services using `systemctl`.
- Execute commands in the background.
- Automate tasks using Cron.
- Install, update, and remove software using APT.
- Understand Linux system logs and authentication logs.
- Recognize the importance of system monitoring in cybersecurity.

---

# I. Terminal Text Editors

## 1. Understanding Terminal Text Editors

Linux provides several text editors that allow users to create, read, and modify files directly from the command line.

Two commonly used terminal-based text editors are:

- **Nano:** A simple and beginner-friendly text editor.
- **Vim:** A powerful text editor that uses different modes to perform operations.

These tools are particularly useful when working with Linux configuration files, scripts, and system logs.

## 2. Nano

Nano is a simple command-line text editor that allows users to create and edit text files without leaving the terminal.

### Opening or Creating a File

```bash
nano notes.txt
```

This opens `notes.txt` in Nano.

If the file does not exist, Nano allows us to create it.

### Useful Nano Shortcuts

| Shortcut | Function |
|---|---|
| `CTRL + O` | Save the file |
| `CTRL + X` | Exit Nano |
| `CTRL + W` | Search for text |
| `CTRL + K` | Cut a line |
| `CTRL + U` | Paste a line |
| `CTRL + G` | Display help |

## 3. Vim

Vim is a powerful terminal-based text editor.

Unlike Nano, Vim uses different modes to perform different operations.

### Opening a File

```bash
vim notes.txt
```

This opens `notes.txt` in Vim.

### Understanding Vim Modes

Vim uses three important modes:

| Mode | Purpose |
|---|---|
| Normal Mode | Used for navigation and executing commands |
| Insert Mode | Used to insert and edit text |
| Command Mode | Used to execute commands such as saving and quitting |

### Useful Vim Commands

| Command | Function |
|---|---|
| `i` | Enter Insert Mode |
| `ESC` | Return to Normal Mode |
| `:w` | Save changes |
| `:q` | Quit Vim |
| `:wq` | Save and quit |
| `:q!` | Quit without saving |

### Why It Matters

Text editors are essential when working with Linux configuration files, scripts, logs, and system administration tasks.

In cybersecurity, security professionals frequently use terminal editors to inspect and modify configuration files.

---

# II. General Utilities

Linux includes many utilities that help users interact with the system, download files, and transfer information between machines.

## 1. Downloading Files — `wget`

The `wget` command allows users to download files from the internet using protocols such as HTTP, HTTPS, and FTP.

### Syntax

```bash
wget [URL]
```

### Example

```bash
wget https://example.com/file.txt
```

This downloads `file.txt` into the current working directory.

### Why It Matters

`wget` is useful when downloading scripts, tools, documentation, and other resources onto Linux systems.

## 2. Transferring Files — SCP

SCP stands for **Secure Copy Protocol**.

It allows users to securely transfer files between local and remote machines over SSH.

### Syntax

```bash
scp source destination
```

### Example 1: Local to Remote

```bash
scp file.txt user@192.168.1.10:/home/user/
```

This transfers `file.txt` from the local machine to the remote machine.

### Example 2: Remote to Local

```bash
scp user@192.168.1.10:/home/user/file.txt .
```

This downloads the remote file into the current local directory.

### Understanding the Syntax

| Component | Description |
|---|---|
| `scp` | Executes the secure copy command |
| `source` | Specifies the file or directory to transfer |
| `destination` | Specifies where the file should be transferred |
| `user@IP` | Identifies the remote user and machine |
| `:` | Separates the remote machine from its path |
| `.` | Represents the current directory |

### Why It Matters

SCP is useful for securely transferring files between servers, workstations, and authorized lab environments.

## 3. Hosting a Simple Web Server with Python

Python can be used to start a basic HTTP server directly from the terminal.

### Command

```bash
python3 -m http.server 8000
```

This starts an HTTP server on port `8000` and serves files from the current working directory.

### Accessing the Server Locally

```text
http://127.0.0.1:8000
```

Other machines that can reach the host may access it using the host's IP address and port `8000`.

### Why It Matters

A simple Python HTTP server can help transfer files between machines in authorized testing environments.

> **Security Note:** Do not run this server in a directory containing sensitive files or expose it to untrusted networks.

---

# III. Processes and Managing Services

## 1. Understanding Processes

A **process** is a running instance of a program.

Whenever we execute a command or launch an application, the operating system creates a process to handle its execution.

Each process has a unique identifier called a **PID (Process ID)**.

## 2. Viewing Processes — `ps`

The `ps` command displays information about running processes.

### Example

```bash
ps
```

This displays processes associated with the current terminal session.

To display processes across the system:

```bash
ps aux
```

### Understanding `ps aux`

| Option | Meaning |
|---|---|
| `a` | Displays processes associated with terminals across users |
| `u` | Displays processes in a user-oriented format |
| `x` | Includes processes without an associated terminal |

## 3. Monitoring Processes — `top`

The `top` command provides real-time information about running processes and system resources.

### Command

```bash
top
```

It displays:

- Process IDs (PID).
- CPU usage.
- Memory usage.
- Running processes.
- System resource information.

To exit the interface, press:

```text
q
```

## 4. Terminating Processes — `kill`

The `kill` command sends a signal to a process.

### Syntax

```bash
kill PID
```

### Example

```bash
kill 1234
```

This sends the default termination signal (`SIGTERM`) to process `1234`.

To forcefully terminate a process:

```bash
kill -9 1234
```

This sends `SIGKILL`.

### Important Signals

| Signal | Number | Description |
|---|---:|---|
| `SIGHUP` | 1 | Hangup signal |
| `SIGINT` | 2 | Interrupt signal |
| `SIGKILL` | 9 | Forcefully terminates a process |
| `SIGTERM` | 15 | Requests graceful termination |

> **Important:** Always identify the correct process before terminating it. `SIGKILL` does not allow the process to perform normal cleanup.

## 5. Managing Services — `systemctl`

A **service** is a background program that provides functionality to the operating system or other applications.

Many modern Linux distributions use `systemd` to manage system services.

The `systemctl` command allows administrators to control these services.

### Useful Commands

| Command | Function |
|---|---|
| `systemctl status service` | Displays service status |
| `systemctl start service` | Starts a service |
| `systemctl stop service` | Stops a service |
| `systemctl restart service` | Restarts a service |
| `systemctl enable service` | Enables automatic startup at boot |
| `systemctl disable service` | Disables automatic startup at boot |

### Example

```bash
systemctl status ssh
```

This displays the status of the SSH service.

## 6. Process vs Service

| Process | Service |
|---|---|
| A running instance of a program | A program designed to provide a system or application function |
| Identified by a PID | Commonly managed through a service manager |
| Can run in the foreground or background | Commonly runs in the background |

### Why It Matters

Understanding processes and services helps security professionals investigate suspicious activity, identify unnecessary services, and detect potentially malicious programs.

---

# IV. Background Processes

Linux allows users to execute commands in the background without keeping the terminal occupied by the running task.

This is particularly useful when running long commands while continuing to work in the terminal.

## 1. Running a Command in the Background

The `&` operator runs a command in the background.

### Example

```bash
ping 8.8.8.8 &
```

The command starts running in the background.

The shell displays a job number and a process ID.

## 2. Viewing Background Jobs — `jobs`

The `jobs` command displays background and suspended jobs associated with the current shell session.

### Command

```bash
jobs
```

## 3. Bringing a Job to the Foreground — `fg`

The `fg` command brings a background or suspended job to the foreground.

### Command

```bash
fg
```

To specify a particular job:

```bash
fg %1
```

This brings job number 1 to the foreground.

## 4. Suspending a Process — CTRL + Z

Press the following keyboard combination while a command is running in the foreground:

```text
CTRL + Z
```

This suspends the foreground process and returns control to the shell.

## 5. Sending a Process to the Background — `bg`

After suspending a process with `CTRL + Z`, use:

```bash
bg
```

This resumes the suspended job in the background.

### Background Process Commands Summary

| Command / Shortcut | Function |
|---|---|
| `&` | Starts a command in the background |
| `jobs` | Lists jobs in the current shell |
| `fg` | Brings a job to the foreground |
| `fg %1` | Brings job number 1 to the foreground |
| `CTRL + Z` | Suspends the foreground process |
| `bg` | Resumes a suspended job in the background |

### Why It Matters

Background execution is useful when running long tasks while continuing to work in the terminal.

---

# V. Maintaining Your System — Automation

Linux provides tools that allow administrators to automate repetitive tasks.

One of the most commonly used tools is **Cron**.

## 1. Understanding Cron

Cron is a time-based job scheduler.

It allows users to schedule commands and scripts to execute automatically at specific times or intervals.

For example, Cron can automatically run:

- Backup scripts.
- System maintenance tasks.
- Log cleanup scripts.
- Monitoring scripts.

## 2. Managing Scheduled Tasks — `crontab`

The `crontab` command manages scheduled Cron jobs.

### Display Scheduled Tasks

```bash
crontab -l
```

This lists the current user's scheduled Cron jobs.

### Edit Scheduled Tasks

```bash
crontab -e
```

This opens the current user's Cron configuration for editing.

## 3. Understanding Cron Syntax

A Cron expression contains five time fields:

```text
* * * * * command
│ │ │ │ │
│ │ │ │ └── Day of the week
│ │ │ └──── Month
│ │ └────── Day of the month
│ └──────── Hour
└────────── Minute
```

### Cron Examples

**Run every minute:**

```text
* * * * * command
```

**Run every day at midnight:**

```text
0 0 * * * command
```

**Run every Monday at 8:00 AM:**

```text
0 8 * * 1 command
```

**Run every five minutes:**

```text
*/5 * * * * command
```

### Why It Matters

Cron is useful for automating system administration tasks.

From a cybersecurity perspective, reviewing scheduled tasks can also help identify suspicious or unauthorized automation.

---

# VI. Maintaining Your System — Package Management

Linux distributions use package managers to install, update, and remove software.

For Debian-based distributions such as Ubuntu, **APT** is commonly used.

## 1. Updating Package Lists — `apt update`

The following command downloads the latest package information from configured repositories:

```bash
sudo apt update
```

> **Important:** This updates package lists, not the installed software itself.

## 2. Upgrading Installed Packages — `apt upgrade`

The following command installs available updates for installed packages:

```bash
sudo apt upgrade
```

## 3. Installing Software — `apt install`

APT allows users to install software packages.

### Syntax

```bash
sudo apt install package_name
```

### Example

```bash
sudo apt install nmap
```

This installs Nmap if it is available in the configured repositories.

## 4. Removing Software — `apt remove`

The following command removes an installed package:

```bash
sudo apt remove package_name
```

## 5. Searching for Packages — `apt search`

The `apt search` command searches package information for a specific name or keyword.

### Syntax

```bash
apt search package_name
```

### Package Management Commands Summary

| Command | Function |
|---|---|
| `sudo apt update` | Updates package lists |
| `sudo apt upgrade` | Upgrades installed packages |
| `sudo apt install` | Installs software |
| `sudo apt remove` | Removes software |
| `apt search` | Searches for packages |

### Why It Matters

Keeping software updated is an important security practice because updates often contain security patches and vulnerability fixes.

---

# VII. Logs and Monitoring

## 1. Understanding System Logs

Logs are records of events generated by the operating system and applications.

They help administrators understand what happened on a system and investigate errors or suspicious activities.

System logs can contain information about:

- User authentication.
- System events.
- Application activity.
- Service errors.
- Security-related events.

## 2. The `/var/log` Directory

The `/var/log` directory stores many Linux system and application logs.

### Location

```text
/var/log
```

Logs are particularly useful during cybersecurity investigations because they can provide information about system activity and potential security incidents.

## 3. Viewing Logs

The `cat` command can be used to display the contents of a log file.

### Example

```bash
cat /var/log/syslog
```

This displays the contents of `/var/log/syslog` on systems that use this file.

We can also use `tail` to display the last lines of a file:

```bash
tail /var/log/syslog
```

### Monitoring Logs in Real Time

To monitor new log entries as they are added:

```bash
tail -f /var/log/syslog
```

Press `CTRL + C` to stop monitoring.

## 4. Authentication Logs

On Debian-based systems, authentication events are commonly recorded in:

```text
/var/log/auth.log
```

These logs can contain information about:

- Successful logins.
- Failed authentication attempts.
- SSH authentication activity.
- Privilege-related events.

> **Note:** Log filenames vary between Linux distributions. Some systems use `journald` instead of traditional log files.

### Why It Matters

Security analysts examine authentication logs to investigate suspicious login attempts, brute-force activity, and possible unauthorized access.

---

# VIII. Important Cybersecurity Applications

The concepts covered in Linux Fundamentals Part 3 are directly related to defensive security and system administration.

| Concept | Cybersecurity Application |
|---|---|
| Text Editors | Inspecting and modifying configuration files |
| `wget` | Downloading tools and resources |
| SCP | Secure file transfers |
| Processes | Identifying suspicious running programs |
| Services | Detecting unnecessary or exposed services |
| Background Jobs | Understanding long-running tasks |
| Cron | Investigating suspicious scheduled tasks |
| Package Management | Installing security tools and applying updates |
| System Logs | Monitoring and investigating security events |
| Authentication Logs | Detecting suspicious login attempts |

---

## Command Reference — Quick Revision

| Category | Command | Description |
|---|---|---|
| Text Editor | `nano` | Opens the Nano text editor |
| Text Editor | `vim` | Opens the Vim text editor |
| File Download | `wget` | Downloads files |
| File Transfer | `scp` | Securely transfers files between machines |
| Web Server | `python3 -m http.server 8000` | Starts a simple HTTP server |
| Process Management | `ps` | Displays processes associated with the current terminal |
| Process Management | `ps aux` | Displays processes across the system |
| Process Monitoring | `top` | Monitors processes and system resources |
| Process Management | `kill` | Sends a signal to a process |
| Service Management | `systemctl status` | Checks a service's status |
| Service Management | `systemctl start` | Starts a service |
| Service Management | `systemctl stop` | Stops a service |
| Service Management | `systemctl restart` | Restarts a service |
| Background Jobs | `jobs` | Lists jobs in the current shell |
| Background Jobs | `fg` | Brings a job to the foreground |
| Background Jobs | `bg` | Resumes a suspended job in the background |
| Automation | `crontab -l` | Lists scheduled Cron jobs |
| Automation | `crontab -e` | Edits scheduled Cron jobs |
| Package Management | `apt update` | Updates package lists |
| Package Management | `apt upgrade` | Upgrades installed packages |
| Package Management | `apt install` | Installs packages |
| Package Management | `apt remove` | Removes packages |
| Log Monitoring | `tail -f` | Monitors new log entries |

---

## Key Takeaways

Linux Fundamentals Part 3 introduced additional system administration skills and expanded my understanding of how Linux systems operate.

The main lessons learned include:

1. **Terminal Text Editors:** Learning how to create and modify files using Nano and Vim.
2. **General Utilities:** Understanding how to download files using `wget`, transfer files using SCP, and host a simple HTTP server using Python.
3. **Process Management:** Understanding processes, PIDs, and how to monitor and terminate running processes.
4. **Service Management:** Learning how to manage Linux services using `systemctl`.
5. **Background Processes:** Understanding how to execute commands in the background and manage shell jobs.
6. **Automation:** Learning how Cron schedules commands and scripts to execute automatically.
7. **Package Management:** Understanding how APT installs, updates, and removes software.
8. **Logs and Monitoring:** Identifying important Linux logs and understanding how authentication events can support security investigations.

---

## Conclusion

Linux Fundamentals Part 3 introduced practical system administration concepts that are essential for working with Linux environments.

Understanding processes, services, automation, package management, and system logs is particularly valuable in cybersecurity, especially when monitoring systems and investigating suspicious activities.

Completing all three parts of Linux Fundamentals has helped me build a stronger foundation in Linux and command-line operations.

**Understanding Linux is not only about executing commands; it is also about understanding how systems operate, are managed, and are monitored.**

---

## References

- [TryHackMe — Cyber Security 101](https://tryhackme.com/path/outline/cybersecurity101)
- [TryHackMe — Linux Fundamentals Part 3](https://tryhackme.com/room/linuxfundamentalspart3)
- [Linux Manual Pages](https://man7.org/linux/man-pages/)
- [OpenSSH Manual](https://man.openbsd.org/ssh)

---

<p align="center">
  <b>Learn. Practice. Document.</b><br/>
  TryHackMe — Cyber Security 101
</p>