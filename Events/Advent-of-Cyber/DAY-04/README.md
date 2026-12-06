
# TryHackMe Advent of Cyber 2026 — Day 04: /home Alone

> An investigation of a forgotten Ubuntu machine in Wareville's Data Centre. Starting with basic Linux enumeration, the investigation uncovers an abandoned project, an Apache web server that has been running for over a year, and a Bash script containing a hidden secret.

| Field | Value |
|---|---|
| Platform | TryHackMe |
| Event | Advent of Cyber 2026 |
| Challenge | /home Alone |
| Day | 4 |
| Category | Linux Fundamentals / System Administration |
| Target | `ECTO1-WEB` |
| Operating System | Ubuntu 24.04.4 LTS |
| User | `mcskidy` |
| Status | Completed |
| Author | [Z1AD-Z](https://github.com/Z1AD-Z) |
| LinkedIn | [Day 4 — LinkedIn Post](ADD_LINK_HERE) |

---

## Table of Contents

1. [Scenario](#1-scenario)
2. [Learning Objectives](#2-learning-objectives)
3. [Tools and Environment](#3-tools-and-environment)
4. [Connecting to the Machine](#4-connecting-to-the-machine)
5. [Initial Linux Enumeration](#5-initial-linux-enumeration)
6. [Investigating the Old Notes](#6-investigating-the-old-notes)
7. [System Information and Health Check](#7-system-information-and-health-check)
8. [Investigating Running Services](#8-investigating-running-services)
9. [Finding the Forgotten Project](#9-finding-the-forgotten-project)
10. [Inspecting the Bash Script](#10-inspecting-the-bash-script)
11. [Findings Summary](#11-findings-summary)
12. [Problems I Hit](#12-problems-i-hit)
13. [What I Learned](#13-what-i-learned)
14. [References](#14-references)

---

## 1. Scenario

With Wareville deserted, McSkidy begins performing an inventory of the machines in the Data Centre.

During the inspection, she discovers an old test machine that has been running unattended for a long time. Fortunately, she still has the credentials needed to access it.

The machine turns out to be an old Ubuntu server hosting a forgotten project.

The investigation starts with basic Linux enumeration to understand the machine's identity, filesystem, uptime, and resource usage. It then moves to the running services and the Apache web directory, where an old Bash script reveals more about the forgotten application.

The objective is to understand what is running on the machine and identify the secret hidden in the project's script.

---

## 2. Learning Objectives

The challenge focuses on the following Linux fundamentals:

- Navigate around a Linux filesystem.
- Read file contents from the terminal.
- Identify the current user and hostname.
- Check basic system information.
- Monitor RAM and disk usage.
- Investigate running services.
- Navigate Apache web server directories.
- Inspect Bash scripts and understand their contents.

---

## 3. Tools and Environment

| Tool / Command | Purpose |
|---|---|
| TryHackMe AttackBox | Accessing the target environment |
| SSH | Connecting to the Linux machine |
| `pwd` | Displaying the current working directory |
| `ls` | Listing directory contents |
| `whoami` | Identifying the current user |
| `hostname` | Identifying the target machine |
| `uptime -p` | Checking system uptime |
| `cat` | Reading file contents |
| `lsb_release -a` | Identifying the Linux distribution |
| `free -h` | Checking RAM usage |
| `df -h` | Checking disk usage |
| `systemctl status` | Inspecting system and service status |
| `cd` | Changing directories |
| `less` | Reading files interactively |
| Bash | Inspecting the project's shell script |

---

## 4. Connecting to the Machine

The room provides a target Linux machine and credentials to access it.

The machine can be accessed through the TryHackMe split-screen interface or through SSH over a VPN connection.

### Connection details

| Field | Value |
|---|---|
| Username | `mcskidy` |
| Password | Not published |
| Connection | SSH |
| Target IP | `MACHINE_IP` |
| Hostname | `ECTO1-WEB` |

SSH command:

```bash
ssh mcskidy@MACHINE_IP
```

After authentication, the terminal provides access to the target machine.

---

## 5. Initial Linux Enumeration

Before investigating the machine, I started by identifying my current location, the logged-in user, and the target hostname.

### 5.1 Checking the Working Directory

The `pwd` command displays the current working directory.

```bash
pwd
```

Output:

```text
/home/mcskidy
```

The session starts inside the home directory of the `mcskidy` user.

![Working directory and initial enumeration](screenshots/pic1.png)

### 5.2 Listing Directory Contents

The `ls` command displays the contents of the current directory.

```bash
ls
```

Output:

```text
notes.txt
```

Only one visible file is present: `notes.txt`.

This file becomes the next point of investigation.

### 5.3 Identifying the Current User

The `whoami` command identifies the account currently executing commands.

```bash
whoami
```

Output:

```text
mcskidy
```

### 5.4 Identifying the Hostname

The `hostname` command displays the name assigned to the machine.

```bash
hostname
```

Output:

```text
ECTO1-WEB
```

![User and hostname identification](screenshots/pic2.png)

---

## 6. Investigating the Old Notes

The home directory contains `notes.txt`, which may provide information about the machine's history.

The `cat` command displays the entire contents of a text file.

```bash
cat notes.txt
```

Output:

```text
2025-11-02 23:07
starting development
TODO: think of a name

2025-11-09 21:47
things are not great, branching is horrible
might need to use regex
thought of calling it ELIZA but could be misleading
TECHNO does not sound right either
TODO: find a proper name

2025-11-15 01:17
it does something, not sure what
answers are all over the place
named it ECTO1 in the end, it sounds nice
TODO: polish the interface

2025-11-16 16:40
milk
potatoes
eggs
candy
TODO: use a real grocery list app

2025-11-30 11:56
leaving everything running before the holidays
hope nothing breaks
TODO: add guardrails
```

### Analysis

The notes reveal several details about the machine:

- Development started on November 2, 2025.
- The developer considered several names before choosing `ECTO1`.
- The project appears to be an experimental application.
- The final note mentions leaving everything running before the holidays.
- The developer intended to add guardrails but did not document completing that task.

The notes suggest that the machine hosts an abandoned development project.

![Contents of notes.txt](screenshots/pic3.png)

---

## 7. System Information and Health Check

After identifying the machine's history, the next step is to inspect its current state and available resources.

### 7.1 Checking System Uptime

The `uptime -p` command displays how long the system has been running in a readable format.

```bash
uptime -p
```

Output:

```text
up 399 days, 0 hours, 51 minutes
```

The machine has been running for more than a year without a reboot.

![System uptime](screenshots/pic4.png)

### 7.2 Identifying the Linux Distribution

The `lsb_release -a` command displays information about the installed Linux distribution.

```bash
lsb_release -a
```

Output:

```text
No LSB modules are available.
Distributor ID: Ubuntu
Description:    Ubuntu 24.04.4 LTS
Release:        24.04
Codename:       noble
```

**Identified operating system:** Ubuntu 24.04.4 LTS.

### 7.3 Checking RAM Usage

The `free -h` command displays memory usage using human-readable units.

```bash
free -h
```

Output:

```text
               total        used        free      shared  buff/cache   available
Mem:           435Mi       289Mi        15Mi       1.2Mi       166Mi       146Mi
Swap:             0B          0B          0B
```

The system has approximately 435 MiB of RAM, with 153 MiB available.

### 7.4 Checking Disk Usage

The `df -h` command displays filesystem storage usage.

```bash
df -h
```

Output:

```text
Filesystem      Size  Used Avail Use% Mounted on
/dev/root        20G   17G  2.4G  88% /
tmpfs           218M     0  218M   0% /dev/shm
tmpfs            88M  852K   87M   1% /run
tmpfs           5.0M     0  5.0M   0% /run/lock
tmpfs            44M   12K   44M   1% /run/user/1001
```

The root filesystem is using 88% of its available storage, leaving approximately 2.5 GB free.

This indicates that disk space should be monitored, especially on a machine that has been running unattended for an extended period.

![Operating system and resource usage](screenshots/pic5.png)

---

## 8. Investigating Running Services

A system inventory should also identify which services are currently running.

### 8.1 Checking Overall System Status

The `systemctl status` command displays the overall systemd status, including the system state, loaded units, failed units, and running services.

```bash
systemctl status
```

Relevant output:

```text
● ECT01-WEB
    State: running
    Units: 420 loaded (incl. loaded aliases)
     Jobs: 0 queued
   Failed: 0 units
    Since: Sun 2025-11-02 20:07:44 UTC; 399 days ago
  systemd: 255.4-1ubuntu8.16
   CGroup: /
           ├─init.scope
           │ └─1 /sbin/init
           └─system.slice
             ├─acpid.service
             │ └─582 /usr/sbin/acpid
             ├─apache2.service
             │ ├─688 /usr/sbin/apache2 -k start
             │ ├─690 /usr/sbin/apache2 -k start
             │ ├─693 /usr/sbin/apache2 -k start
             │ └─694 /usr/sbin/apache2 -k start
             ├─badr.service
             │ └─1223 /etc/badr/badr --config /etc/badr/rules.yaml --config /etc/badr/room.config.yaml --config /etc/badr/labels.yaml ">" /var/log/badr.log "2>&1"
             ├─cron.service
             │ └─586 /usr/sbin/cron -f -P
             ├─dbus.service
             │ └─587 @dbus-daemon --system --address=systemd: --nofork --nopidfile --systemd-activation --syslog-only
             ├─multipathd.service
             │ └─174 /sbin/multipathd -d -s
             ├─polkit.service
             │ └─773 /usr/lib/polkit-1/polkitd --no-debug
             ├─rsyslog.service
             │ └─774 /usr/sbin/rsyslogd -n -iNONE
             └─snap.amazon-ssm-agent.amazon-ssm-agent.service
```

### Analysis

The output shows that the machine is currently running normally:

- **System state:** `running`.
- **Loaded units:** 420.
- **Failed units:** 0.
- **System uptime:** 399 days.
- **Apache:** Multiple Apache processes are running.
- **Badr:** A background service named `badr.service` is also running.
- **Other services:** cron, dbus, multipathd, polkit, rsyslog, and Amazon SSM Agent are present.

Unlike a degraded system, this machine reports no failed systemd units.

The process tree also reveals services running in the background, providing useful information about the machine's current activity.

![Systemctl status output](screenshots/pic6.png)

### 8.2 Checking the Apache Web Server

The machine is named `ECTO1-WEB`, so checking its web server is an important next step.

```bash
systemctl status apache2
```

Relevant output:

```text
● apache2.service - The Apache HTTP Server
     Loaded: loaded (/usr/lib/systemd/system/apache2.service; enabled; preset: enabled)
     Active: active (running) since Sun 2025-11-02 20:07:58 UTC; 376 days ago
       Docs: https://httpd.apache.org/docs/2.4/
   Main PID: 693 (apache2)
      Tasks: 56 (limit: 494)
     Memory: 8.0M (peak: 8.7M)
        CPU: 201ms
```

The Apache service is active and running.

The service has also been running for approximately 376 days according to the displayed status.

This confirms that the machine is still hosting a web service despite being considered abandoned.

![System and Apache service status](screenshots/pic6.png)

---

## 9. Finding the Forgotten Project

Since Apache is running, the next step is to inspect its web directory.

The default Apache web content directory is located under `/var/www/`.

### 9.1 Navigating to the Web Directory

```bash
cd /var/www/
ls
```

Output:

```text
ecto1  html
```

An `ecto1` directory is present alongside the default `html` directory.

### 9.2 Inspecting the ECTO1 Directory

Navigate into the project directory:

```bash
cd ecto1
ls
```

Output:

```text
call-ecto1.sh  index.html  quotes.txt
```

Three files are present:

| File | Description |
|---|---|
| `call-ecto1.sh` | Bash script associated with the ECTO1 project |
| `index.html` | HTML page |
| `quotes.txt` | Text file containing quotes |

The most interesting file is `call-ecto1.sh`.

Unlike the HTML page and text file, this is a shell script containing application logic.

![ECTO1 project directory](screenshots/pic7.png)

---

## 10. Inspecting the Bash Script

### 10.1 Reading the Script

Instead of executing an unfamiliar script, I inspected its contents first.

The `cat` command is piped into `less` to allow interactive scrolling.

```bash
cat call-ecto1.sh | less
```

This combination works as follows:

- `cat` reads the script contents.
- `|` passes the output to another command.
- `less` displays the contents interactively.
- Press `q` to exit the viewer.

The beginning of the script contains:

```bash
#!/bin/bash
# call-ecto1.sh - dual CLI/CGI script.

QUOTES_FILE="/var/www/ecto1/quotes.txt"

urldecode() {
    local data="${1//+/ }"
    printf '%b' "${data//%/\\x}"
}
```

### 10.2 Initial Script Analysis

A few details are immediately visible:

- The script is written in Bash.
- It supports both CLI and CGI usage, according to its comment.
- It references `quotes.txt` as its data file.
- It defines a function called `urldecode()` to process URL-encoded input.

The challenge indicates that the project does not use real AI. Instead, it relies on keyword-based pattern matching to generate responses.

The remaining script must be inspected to identify the secret.

### 10.3 Identifying the Secret

**Challenge question:**

What is the secret revealed in the script file?

**Answer:**

`[INSERT THE EXACT SECRET FOUND IN THE SCRIPT]`

![Bash script inspection and secret](screenshots/pic8.png)

---

## 11. Findings Summary

| Item | Finding |
|---|---|
| Target hostname | `ECTO1-WEB` |
| Logged-in user | `mcskidy` |
| Home directory | `/home/mcskidy` |
| Operating system | Ubuntu 24.04.4 LTS |
| Distribution codename | `noble` |
| Uptime | 397 days, 16 hours, 51 minutes |
| Root filesystem usage | 88% |
| Available disk space | 2.5 GB |
| Overall system state | `degraded` |
| Failed system units | 1 |
| Apache status | `active (running)` |
| Apache web directory | `/var/www/ecto1/` |
| Project script | `call-ecto1.sh` |
| Project data file | `quotes.txt` |
| Challenge secret | `[INSERT VERIFIED ANSWER]` |

---

## 12. Problems I Hit

[Document any actual problems encountered while completing the room.]

| Problem | What happened | How I solved it |
|---|---|---|
| No significant problems documented | The challenge was completed using the supplied Linux environment and basic terminal commands. | Not applicable |

---

## 13. What I Learned

1. `pwd`, `ls`, and `cd` are essential commands for navigating and understanding a Linux filesystem.
2. `whoami` and `hostname` help establish the identity of the current user and target machine.
3. `cat` and `less` provide simple but effective ways to inspect files directly from the terminal.
4. `uptime -p` provides a quick overview of how long a system has been running.
5. `lsb_release -a`, `free -h`, and `df -h` help identify the operating system and evaluate system resources.
6. `systemctl status` is useful for checking the overall health of a Linux system and inspecting individual services.
7. Apache's web directory can be investigated by examining its directories and associated files.
8. Reading and understanding an unfamiliar Bash script before executing it is an important security practice.

The challenge reinforced an important principle: before securing an unfamiliar machine, first understand its users, filesystem, resources, services, and running applications.

---

## 14. References

- [TryHackMe — Advent of Cyber 2026](https://tryhackme.com/adventofcyber26)
- [Linux Fundamentals Part 1](https://tryhackme.com/room/linuxfundamentalspart1)
- [Operating Systems: Introduction](https://tryhackme.com/room/operatingsystemsintroduction)
- [Apache HTTP Server Documentation](https://httpd.apache.org/docs/2.4/)

---

> This write-up documents my work on a TryHackMe training challenge for educational purposes. Challenge materials and trademarks belong to their respective owners.
