
# Linux Fundamentals Part 1

<p align="center">
  <b>TryHackMe — Cyber Security 101</b><br/>
  Introduction to Linux Commands, Navigation, Searching, and Shell Operators
</p>

---

## Overview

**Linux Fundamentals Part 1** introduces the Linux command-line environment and the essential commands used to interact with a Linux operating system.

In cybersecurity, Linux is widely used for servers, penetration testing environments, system administration, and security investigations. Understanding how to interact with Linux through a terminal is therefore an important foundational skill.

This room introduces basic command execution, filesystem navigation, file searching, and shell operators.

The objective is to become comfortable using the terminal to interact with the operating system without relying on a graphical interface.

### Challenge Information

| Category | Details |
|---|---|
| Platform | TryHackMe |
| Learning Path | Cyber Security 101 |
| Room | Linux Fundamentals Part 1 |
| Main Topic | Linux Fundamentals |
| Environment | Linux Terminal |
| Status | Completed |

---

## Learning Objectives

By completing this room, I learned how to:

- Understand how to interact with Linux through the terminal.
- Identify the currently logged-in user.
- Display text using the `echo` command.
- Navigate the Linux filesystem.
- List files and directories.
- Read file contents from the terminal.
- Search for files and specific text.
- Understand Linux shell operators.
- Redirect command output into files.
- Execute multiple commands using shell operators.

---

# I. Talking to Linux

## 1. Understanding the Linux Terminal

Linux is widely used in cybersecurity because of its flexibility, command-line tools, and ability to perform administrative and security-related operations.

Unlike a graphical interface, the terminal allows users to interact with the operating system by entering commands.

A **command** is an instruction given to the operating system to perform a specific task.

Commands can be used to:

- Identify the current user.
- Navigate directories.
- Read and modify files.
- Search for information.
- Execute programs.
- Manage system resources.

## 2. Identifying the Current User — `whoami`

The `whoami` command displays the username of the account currently being used.

### Syntax

```bash
whoami
```

### Example

```bash
whoami
```

Possible output:

```text
tryhackme
```

**Cybersecurity relevance:**

Knowing which user is currently active is important because user privileges determine which files, commands, and system resources can be accessed.

During security investigations, it is common to switch between different user accounts or investigate the permissions associated with them.

## 3. Displaying Text — `echo`

The `echo` command displays text or variable values in the terminal.

### Syntax

```bash
echo "Your text here"
```

### Example

```bash
echo "Hello, Linux!"
```

Output:

```text
Hello, Linux!
```

The `echo` command can also be used with other Linux features, such as output redirection, to write information into files.

Example:

```bash
echo "Welcome to Linux"
```

---

# II. Finding Your Way Around

Navigating the Linux filesystem is an essential skill when working with servers, directories, and files.

The following commands allow users to move around the system and inspect its contents directly from the terminal.

## 1. Listing Files — `ls`

The `ls` command displays the files and directories inside the current directory.

### Syntax

```bash
ls
```

Example:

```bash
ls
```

Possible output:

```text
Documents  Downloads  Pictures  scripts.txt
```

## 2. Changing Directory — `cd`

The `cd` command allows users to move from one directory to another.

### Syntax

```bash
cd directory_name
```

Example:

```bash
cd Documents
```

This moves the user into the `Documents` directory.

To move one level back:

```bash
cd ..
```

To return to the home directory:

```bash
cd ~
```

## 3. Reading File Contents — `cat`

The `cat` command displays the contents of a file directly in the terminal.

### Syntax

```bash
cat filename
```

Example:

```bash
cat notes.txt
```

This displays the contents of `notes.txt`.

It is particularly useful when reading configuration files, logs, scripts, and other text-based files.

## 4. Identifying the Current Location — `pwd`

The `pwd` command stands for **Print Working Directory**.

It displays the absolute path of the directory in which the user is currently working.

### Syntax

```bash
pwd
```

Possible output:

```text
/home/tryhackme/Documents
```

This helps identify the current filesystem location before executing additional commands.

### Navigation Commands Summary

| Command | Full Name / Meaning | Purpose |
|---|---|---|
| `ls` | List | Display files and directories |
| `cd` | Change Directory | Move between directories |
| `cat` | Concatenate | Display file contents |
| `pwd` | Print Working Directory | Display the current directory |

---

# III. Let the Machine Do the Searching

Searching manually through large directories or files can be time-consuming.

Linux provides commands that allow users to search for files and identify specific text without manually inspecting everything.

## 1. Searching for Files — `find`

The `find` command searches for files and directories based on specified criteria.

### Syntax

```bash
find directory -name "filename"
```

Example:

```bash
find . -name "passwords.txt"
```

This searches for a file named `passwords.txt` inside the current directory and its subdirectories.

**Command breakdown:**

| Argument | Meaning |
|---|---|
| `find` | Executes the search |
| `.` | Starts from the current directory |
| `-name` | Searches using the specified filename |
| `"passwords.txt"` | Name of the file being searched for |

## 2. Searching Inside Files — `grep`

The `grep` command searches for specific text patterns inside files.

### Syntax

```bash
grep "text" filename
```

Example:

```bash
grep "password123" password.txt
```

This searches `password.txt` for lines containing the text `password123`.

By default, the search is case-sensitive.

### `find` vs `grep`

| Command | What It Searches | Example |
|---|---|---|
| `find` | Files and directories | `find . -name "passwords.txt"` |
| `grep` | Text inside files | `grep "password123" password.txt` |

**Cybersecurity relevance:**

These commands are especially useful when investigating:

- Configuration files.
- System logs.
- Application directories.
- Source code.
- Files containing potentially sensitive information.

---

# IV. Shell Operators — Combining Commands

Linux provides special characters called **shell operators** that control how commands are executed and how their output is handled.

They allow users to combine commands, execute processes in the background, and redirect output into files.

## 1. Background Execution — `&`

The `&` operator executes a command in the background.

This allows the terminal to return control to the user without waiting for the background process to finish.

### Example

```bash
sleep 60 &
```

The `sleep` process runs in the background while the terminal remains available.

**Purpose:** Useful when running commands that take time or processes that should continue while other commands are executed.

## 2. Conditional Command Execution — `&&`

The `&&` operator executes the second command only if the first command finishes successfully.

### Syntax

```bash
command1 && command2
```

Example:

```bash
whoami && pwd
```

The commands execute sequentially:

1. Linux executes `whoami`.
2. If it succeeds, Linux executes `pwd`.

**Purpose:** Useful when one command depends on the successful completion of another.

## 3. Output Redirection — `>`

The `>` operator redirects standard output into a file.

If the file already exists, its previous contents are overwritten.

### Syntax

```bash
command > filename
```

Example:

```bash
echo "hey" > welcome
```

This creates a file named `welcome` containing:

```text
hey
```

If `welcome` already exists, its previous contents are replaced.

## 4. Appending Output — `>>`

The `>>` operator also redirects output into a file, but instead of overwriting existing contents, it appends the new output to the end.

### Example

```bash
echo "Welcome again" >> welcome
```

The new text is added after the existing contents.

To verify:

```bash
cat welcome
```

Possible output:

```text
hey
Welcome again
```

### Shell Operators Summary

| Operator | Purpose | Behaviour |
|---|---|---|
| `&` | Background execution | Runs the preceding command in the background |
| `&&` | Conditional execution | Runs the second command only if the first succeeds |
| `>` | Output redirection | Creates or overwrites a file |
| `>>` | Output redirection | Appends output to an existing file |

### Practical Comparison

```bash
echo "First line" > example.txt
echo "Second line" >> example.txt
cat example.txt
```

Expected output:

```text
First line
Second line
```

---

## Command Reference — Quick Revision

| Category | Command | Description |
|---|---|---|
| User Identification | `whoami` | Displays the current user |
| Text Output | `echo` | Displays text |
| Navigation | `pwd` | Shows the current directory |
| Navigation | `ls` | Lists directory contents |
| Navigation | `cd` | Changes directory |
| File Reading | `cat` | Displays file contents |
| File Search | `find` | Searches for files and directories |
| Text Search | `grep` | Searches for text inside files |
| Shell Operator | `&` | Executes a command in the background |
| Shell Operator | `&&` | Executes the next command if the previous succeeds |
| Redirection | `>` | Overwrites file contents |
| Redirection | `>>` | Appends to file contents |

---

## Key Takeaways

Linux Fundamentals Part 1 introduced the basic skills required to interact with a Linux system through the command line.

The main lessons learned include:

1. **Terminal Interaction:** Understanding how commands allow users to communicate directly with Linux.
2. **User Identification:** Using `whoami` to identify the currently active account.
3. **Filesystem Navigation:** Using `ls`, `cd`, and `pwd` to navigate the system.
4. **File Inspection:** Using `cat` to read information from files.
5. **Search Operations:** Using `find` and `grep` to locate files and specific text.
6. **Shell Operators:** Understanding how `&` and `&&` control command execution.
7. **Output Redirection:** Using `>` and `>>` to save command output into files.

---

## Conclusion

Linux Fundamentals Part 1 provides an essential introduction to the Linux command-line environment.

By learning how to identify users, navigate directories, inspect files, search for information, and combine commands, I developed a foundation for working with Linux systems.

These skills are particularly important in cybersecurity, where terminal-based interaction is frequently required for system administration, enumeration, troubleshooting, and security investigations.

**Understanding Linux starts with understanding how to communicate with the system through the command line.**

---

## References

- [TryHackMe — Cyber Security 101](https://tryhackme.com/path/outline/cybersecurity101)
- [TryHackMe — Linux Fundamentals Part 1](https://tryhackme.com/room/linuxfundamentalspart1)
- [Linux Manual Pages](https://man7.org/linux/man-pages/)

---

<p align="center">
  <b>Learn. Practice. Document.</b><br/>
  TryHackMe — Cyber Security 101
</p>
