
# Linux Fundamentals Part 2

<p align="center">
  <b>TryHackMe — Cyber Security 101</b><br/>
  Remote Access, Command Arguments, File Management, Directories, and Permissions
</p>

---

## Overview

**Linux Fundamentals Part 2** builds on the basic command-line skills introduced in Part 1 and explores additional Linux administration concepts.

This room focuses on accessing Linux systems remotely, extending commands through arguments, managing files and directories, using manual pages, understanding common Linux filesystem locations, and interpreting file permissions.

These concepts are particularly important in cybersecurity because security professionals frequently work with remote Linux servers, inspect system configurations, manage files, and analyze access permissions.

### Challenge Information

| Category | Details |
|---|---|
| Platform | TryHackMe |
| Learning Path | Cyber Security 101 |
| Room | Linux Fundamentals Part 2 |
| Main Topic | Linux Administration |
| Environment | Linux Terminal |
| Status | Completed |

---

## Learning Objectives

By completing this room, I learned how to:

- Understand how remote access to Linux systems works.
- Connect to remote machines using SSH.
- Pass arguments to Linux commands.
- Understand command options and flags.
- Create, copy, move, and remove files and directories.
- Use Linux manual pages to understand commands.
- Identify important Linux filesystem directories.
- Understand Linux users and groups.
- Interpret file ownership and permissions.
- Read the permission structure displayed by `ls -l`.

---

# I. Accessing Linux Remotely

## 1. Understanding Remote Access

In cybersecurity and system administration, it is often necessary to interact with machines located somewhere else on a network.

Instead of physically accessing a computer, administrators can connect to it remotely and execute commands through a secure connection.

One of the most common protocols used for this purpose is **SSH (Secure Shell)**.

## 2. What Is SSH?

**SSH (Secure Shell)** is a network protocol that provides secure communication between two devices.

It allows users to:

- Access remote machines.
- Execute commands remotely.
- Manage servers.
- Transfer files securely.
- Perform administrative operations.

SSH encrypts the communication between the client and the remote server, helping protect transmitted information from interception.

## 3. Connecting to a Remote Machine

To establish an SSH connection, two important pieces of information are generally required:

1. The IP address or hostname of the remote machine.
2. The username of an account available on that machine.

Authentication may then be performed using a password or an SSH key, depending on the server configuration.

### SSH Command Syntax

```bash
ssh username@IP_ADDRESS
```

### Example

```bash
ssh tryhackme@192.0.2.10
```

This attempts to connect to the machine at the specified address using the username `tryhackme`.

The address `192.0.2.10` is an example address reserved for documentation and should be replaced with the actual target address.

### Understanding the Syntax

| Component | Description |
|---|---|
| `ssh` | Starts the SSH client |
| `username` | Account used on the remote machine |
| `@` | Separates the username from the destination |
| `IP_ADDRESS` | Address of the remote machine |

During the first connection, SSH may ask you to verify the server's host key fingerprint.

After verification, you may be prompted for authentication credentials.

**Key Point:** SSH provides a secure way to access and manage remote Linux systems through the command line.

---

# II. Extending Commands — Arguments

## 1. Understanding Command Arguments

Linux commands can accept additional information called **arguments**.

Arguments allow users to modify a command's default behaviour or specify exactly what the command should operate on.

Some arguments are options, commonly written using:

- A single hyphen: `-`
- Two hyphens: `--`

Options are often called flags.

The available arguments depend on the command being used.

## 2. Example — `ls`

The `ls` command lists files and directories in the current location.

By default, it does not display hidden files.

### Standard Command

```bash
ls
```

Displays ordinary files and directories.

### Using the `-a` Argument

```bash
ls -a
```

The `-a` option displays all entries, including hidden files and directories.

On Linux, hidden files and directories generally have names beginning with a dot (`.`).

Example:

```text
.
..
.bashrc
.profile
Documents
Downloads
```

### Comparison

| Command | Behaviour |
|---|---|
| `ls` | Displays ordinary visible entries |
| `ls -a` | Displays all entries, including hidden ones |

## 3. Example — `ping`

The `ping` command tests network reachability by sending ICMP Echo Request packets to a destination.

It can help determine whether a destination responds over the network.

### Example

```bash
ping -c 4 8.8.8.8
```

### Command Breakdown

| Argument | Purpose |
|---|---|
| `ping` | Executes the network connectivity test |
| `-c` | Specifies the number of packets to send |
| `4` | Sends four ICMP Echo Requests |
| `8.8.8.8` | Destination IP address |

The `-c 4` option limits the test to four packets.

**Important:** A successful ping indicates that the destination responded to ICMP requests. It does not guarantee that every internet service or application is working correctly.

---

# III. Managing Files on Linux

Linux provides several commands for creating, copying, moving, and deleting files and directories.

These operations are essential when organizing files, managing applications, and maintaining a system.

## 1. Creating Files — `touch`

The `touch` command creates an empty file if it does not already exist.

It can also update the timestamps of an existing file.

### Syntax

```bash
touch filename
```

Example:

```bash
touch notes.txt
```

This creates an empty file named `notes.txt` if it does not already exist.

## 2. Creating Directories — `mkdir`

The `mkdir` command stands for **Make Directory**.

It creates a new directory.

### Syntax

```bash
mkdir directory_name
```

Example:

```bash
mkdir Documents
```

This creates a directory named `Documents`.

## 3. Copying Files — `cp`

The `cp` command copies files from one location to another.

### Syntax

```bash
cp source destination
```

Example:

```bash
cp notes.txt backup.txt
```

This creates a copy of `notes.txt` named `backup.txt`.

To copy a directory and its contents recursively:

```bash
cp -r Documents Documents_backup
```

## 4. Moving or Renaming Files — `mv`

The `mv` command moves files or directories to another location.

It can also be used to rename them.

### Syntax

```bash
mv source destination
```

Example — Moving a file:

```bash
mv notes.txt Documents/
```

Example — Renaming a file:

```bash
mv notes.txt new_notes.txt
```

## 5. Removing Files — `rm`

The `rm` command removes files.

### Syntax

```bash
rm filename
```

Example:

```bash
rm notes.txt
```

This removes `notes.txt`.

To remove a directory and its contents recursively:

```bash
rm -r Documents
```

**Important:** Be careful when using `rm`, especially with recursive or force options. Deleted files may not be recoverable through normal means.

### File Management Commands Summary

| Command | Action | Purpose |
|---|---|---|
| `touch` | Create / Update | Creates a file or updates its timestamps |
| `mkdir` | Make Directory | Creates a directory |
| `cp` | Copy | Copies files or directories |
| `mv` | Move | Moves or renames files and directories |
| `rm` | Remove | Deletes files or directories |

---

# IV. Introducing the MAN(ual) Page

## 1. What Are Manual Pages?

Linux provides built-in documentation called **manual pages**, commonly accessed through the `man` command.

Manual pages explain how commands work and provide information about:

- Command descriptions.
- Available options.
- Arguments.
- Syntax.
- Examples.
- Related commands.

They are useful whenever you need to understand an unfamiliar command or discover its available options.

## 2. Using the `man` Command

### Syntax

```bash
man command
```

Example:

```bash
man ls
```

This opens the manual page for the `ls` command.

Another example:

```bash
man ssh
```

This displays documentation about SSH.

To exit a manual page, press:

```text
q
```

### Alternative: `--help`

Many Linux commands also support a `--help` option.

Example:

```bash
ls --help
```

This displays a shorter overview of the command's available options.

### Comparison

| Command | Purpose |
|---|---|
| `man ls` | Opens the complete manual page for `ls` |
| `ls --help` | Displays a brief usage and option summary |

**Key Point:** Manual pages are an important source of documentation when working with Linux.

---

# V. Common Linux Directories

Linux uses a hierarchical filesystem structure.

Unlike systems that use separate drive letters, Linux organizes files and directories under a single starting point called the **root directory**.

## 1. The Root Directory — `/`

The `/` directory is the starting point of the Linux filesystem.

All other files and directories are organized beneath it.

Example:

```text
/
├── etc/
├── var/
├── root/
├── tmp/
├── home/
├── bin/
└── usr/
```

## 2. The `/etc` Directory — Configuration Files

The `/etc` directory contains system-wide configuration files.

It stores configuration information used by the operating system and installed services.

Examples:

| File | Purpose |
|---|---|
| `/etc/passwd` | Stores user account information |
| `/etc/hostname` | Contains the system's hostname |

**Important:** `/etc/passwd` generally contains account information, not users' actual password hashes. Password hashes are normally stored in `/etc/shadow`, which has restricted permissions.

## 3. The `/var` Directory — Variable Data

The `/var` directory stores data that changes during normal system operation.

Examples include:

| Directory | Purpose |
|---|---|
| `/var/log` | Stores system and application logs |
| `/var/cache` | Stores cached application and system data |

Logs are particularly useful during cybersecurity investigations because they can provide information about system activity and potential security incidents.

## 4. The `/root` Directory — Root User's Home

The `/root` directory is the home directory of the root user.

The root user is the administrative account with extensive privileges on a Linux system.

**Important distinction:**

- `/` is the root of the entire filesystem.
- `/root` is the home directory of the root user.

These two paths are not the same.

## 5. The `/tmp` Directory — Temporary Files

The `/tmp` directory is used to store temporary files.

Applications and users may use it for information that is only required temporarily.

It is typically writable by multiple users, with the sticky bit commonly configured to prevent users from deleting files owned by other users.

### Common Directories Summary

| Directory | Purpose | Example |
|---|---|---|
| `/` | Root of the filesystem | Starting point for all paths |
| `/etc` | System configuration files | `/etc/passwd` |
| `/var` | Variable application and system data | `/var/log` |
| `/root` | Root user's home directory | `/root` |
| `/tmp` | Temporary files | Temporary application data |

---

# VI. Permissions — Users and Groups

## 1. Understanding Linux Permissions

Linux uses a permission system to control who can access files and directories and what actions they can perform.

Permissions are assigned to three main categories:

1. Owner
2. Group
3. Others

These categories determine whether a user can read, write, or execute a resource.

## 2. Displaying File Permissions — `ls -l`

The `ls -l` command displays files and directories in long-listing format.

### Syntax

```bash
ls -l
```

It provides additional information, including:

- File type.
- Permissions.
- Owner.
- Group.
- File size.
- Last modification date.
- File or directory name.

Example:

```text
-rw-r--r-- 1 alice developers 1024 Dec 11 14:30 notes.txt
```

The most important part for this section is:

```text
-rw-r--r--
```

This represents the file type and its permission structure.

## 3. Understanding Permission Symbols

Linux uses three main permission symbols:

| Symbol | Permission | Meaning |
|---|---|---|
| `r` | Read | Allows reading file contents |
| `w` | Write | Allows modifying file contents |
| `x` | Execute | Allows executing a file |
| `-` | No Permission | The permission is not granted |

The first character also identifies the file type.

| Symbol | File Type |
|---|---|
| `-` | Regular file |
| `d` | Directory |

## 4. Understanding the Permission Structure

A permission string contains ten characters.

Example:

```text
-rw-r--r--
```

It can be divided into four sections:

```text
- | rw- | r-- | r--
```

### Breakdown

| Section | Characters | Description |
|---|---|---|
| File Type | `-` | Regular file |
| Owner | `rw-` | Owner can read and write |
| Group | `r--` | Group can only read |
| Others | `r--` | Other users can only read |

### Permission Diagram

```text
-rw-r--r--
││  │  │
││  │  └── Others
││  └───── Group
│└──────── Owner
└───────── File Type
```

### Detailed Explanation

**1. File Type**

```text
-
```

The hyphen indicates that the resource is a regular file.

A `d` would indicate a directory.

**2. Owner Permissions**

```text
rw-
```

The owner has:

- Read permission.
- Write permission.
- No execute permission.

**3. Group Permissions**

```text
r--
```

Members of the file's associated group have:

- Read permission.
- No write permission.
- No execute permission.

**4. Others Permissions**

```text
r--
```

All other users have:

- Read permission.
- No write permission.
- No execute permission.

### Understanding Directory Permissions

Permissions have slightly different practical effects on directories:

| Permission | Meaning for Directories |
|---|---|
| Read (`r`) | Allows listing directory contents |
| Write (`w`) | Allows creating, deleting, or renaming entries, subject to other restrictions |
| Execute (`x`) | Allows accessing or searching the directory |

This is important because permissions on a directory can affect access to the files stored inside it.

---

## Command Reference — Quick Revision

| Category | Command | Description |
|---|---|---|
| Remote Access | `ssh username@IP` | Connects to a remote machine |
| Listing Files | `ls` | Lists visible files and directories |
| Hidden Files | `ls -a` | Displays hidden entries |
| Network Testing | `ping -c 4 IP` | Sends four ICMP Echo Requests |
| File Creation | `touch` | Creates an empty file or updates timestamps |
| Directory Creation | `mkdir` | Creates a directory |
| File Copying | `cp` | Copies files |
| Directory Copying | `cp -r` | Copies directories recursively |
| Moving Files | `mv` | Moves or renames files |
| Removing Files | `rm` | Removes files |
| Removing Directories | `rm -r` | Removes directories recursively |
| Documentation | `man` | Opens manual pages |
| Command Help | `--help` | Displays command usage information |
| File Permissions | `ls -l` | Displays permissions and ownership |

---

## Key Takeaways

Linux Fundamentals Part 2 introduced additional administration skills and expanded my understanding of how Linux systems operate.

The main lessons learned include:

1. **Remote Access:** Understanding how SSH provides secure connections to remote Linux systems.
2. **Command Arguments:** Learning how options such as `-a` and `-c` modify command behaviour.
3. **Network Testing:** Using `ping` to test network reachability.
4. **File Management:** Using `touch`, `mkdir`, `cp`, `mv`, and `rm` to manage files and directories.
5. **Manual Pages:** Learning how to use `man` and `--help` to understand Linux commands.
6. **Filesystem Structure:** Identifying important directories such as `/etc`, `/var`, `/root`, and `/tmp`.
7. **Users and Groups:** Understanding how Linux organizes ownership and access permissions.
8. **File Permissions:** Interpreting read, write, and execute permissions using `ls -l`.

---

## Conclusion

Linux Fundamentals Part 2 builds on the command-line knowledge introduced in Part 1 and introduces important concepts related to remote access, file management, filesystem organization, and permissions.

Understanding SSH, command arguments, common directories, and Linux permissions is essential when managing systems and investigating security-related issues.

These concepts also provide a foundation for more advanced Linux administration, network security, and cybersecurity operations.

**Understanding Linux is not only about executing commands; it is also about understanding how systems are accessed, organized, and protected.**

---

## References

- [TryHackMe — Cyber Security 101](https://tryhackme.com/path/outline/cybersecurity101)
- [TryHackMe — Linux Fundamentals Part 2](https://tryhackme.com/room/linuxfundamentalspart2)
- [OpenSSH Manual](https://man.openbsd.org/ssh)
- [Linux Manual Pages](https://man7.org/linux/man-pages/)

---

<p align="center">
  <b>Learn. Practice. Document.</b><br/>
  TryHackMe — Cyber Security 101
</p>
