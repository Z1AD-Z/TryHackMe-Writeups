
# TryHackMe: Brooklyn Nine Nine

| Field | Value |
|---|---|
| Room | https://tryhackme.com/room/brooklynninenine |
| Difficulty | Easy |
| Topics | Network reconnaissance, anonymous FTP, information disclosure, steganography, SSH brute-forcing, Linux enumeration, sudo privilege escalation |
| Platform used | Kali Linux (AttackBox or VPN) |
| Goal | Obtain initial access to the target, retrieve the user flag, and escalate privileges to root |

> Spoiler policy: this writeup documents the methodology, commands, and technical concepts without publishing instance-specific flag values, IP addresses, or credentials.

## 1. Learning objectives

- Identify exposed services using Nmap.
- Understand anonymous FTP access and its security implications.
- Extract information from publicly accessible files.
- Understand steganography and hidden information inside image files.
- Use Hydra to audit weak SSH passwords.
- Understand SSH authentication and remote access.
- Identify sudo misconfigurations using `sudo -l`.
- Exploit the `less` binary for privilege escalation.
- Understand how an improperly configured sudo rule can lead to root access.

## 2. Setup

Deploy the machine from the room page and connect through the AttackBox or your own VPN connection.

Once the machine is running, obtain its target IP address.

```bash
export IP=<TARGET_IP>
```

Check your VPN connection:

```bash
ip -4 addr show tun0
```

The `tun0` interface is normally used for the TryHackMe VPN connection.

### Tools used

| Tool | Why it is used |
|---|---|
| `nmap` | Identifies open ports and running services |
| `ftp` | Connects to the FTP service and retrieves exposed files |
| `gobuster` | Discovers hidden web directories |
| `wget` | Downloads the image hosted by the web server |
| `steghide` | Extracts hidden information from image files |
| `stegcracker` (optional) | Attempts to recover a Steghide passphrase using a wordlist |
| `hydra` | Performs SSH password auditing |
| `ssh` | Establishes a remote connection to the target |
| `sudo` | Executes commands with elevated privileges |
| `less` | Displays files and provides an interactive pager |
| GTFOBins | Documents techniques for abusing binaries with elevated privileges |

## 3. Task 1: Reconnaissance

### 3.1 Port scanning with Nmap

The first step is identifying which services are exposed by the target.

```bash
nmap -sC -sV -oN nmap_scan.txt $IP
```

| Flag | Why it is used |
|---|---|
| `-sC` | Executes Nmap's default scripts for additional service enumeration |
| `-sV` | Detects service versions |
| `-oN` | Saves the results in normal text format |

The scan should identify three important services:

| Port | Service | Purpose |
|---|---|---|
| 21 | FTP | File Transfer Protocol |
| 22 | SSH | Secure remote access |
| 80 | HTTP | Web server |

Pay particular attention to port 21.

Nmap's default FTP scripts can identify whether anonymous authentication is enabled and may reveal files accessible through the FTP service.

### 3.2 Understanding the attack surface

The three exposed services provide different investigation opportunities:

- FTP may expose files without authentication.
- SSH may provide remote access if valid credentials are discovered.
- HTTP may expose information through the website and its source code.

The objective is to collect information from each service before attempting authentication.

## 4. Task 2: FTP enumeration

### 4.1 Understanding anonymous FTP

FTP stands for File Transfer Protocol.

It is used to transfer files between a client and a server.

Normally, users authenticate with a username and password. However, some FTP servers allow anonymous access.

Anonymous FTP means that users can access certain resources without providing a personal account.

This configuration can become dangerous when sensitive files are exposed.

### 4.2 Connecting to the FTP server

Connect to the target:

```bash
ftp $IP
```

When prompted, enter:

```text
Name: anonymous
Password: (press Enter)
```

If authentication succeeds, list the available files:

```text
ls -la
```

An interesting file should appear:

```text
note_to_jake.txt
```

### 4.3 Downloading the exposed file

Use the FTP `get` command:

```text
get note_to_jake.txt
```

Exit the FTP session:

```text
bye
```

Read the downloaded file locally:

```bash
cat note_to_jake.txt
```

The note reveals information about Jake's weak password and references other users.

This is important because information disclosure can provide useful intelligence for later authentication attempts.

The note also contains a hint about password reuse and backup files, which becomes relevant when investigating the website.

## 5. Task 3: Web enumeration and steganography

### 5.1 Inspecting the website

Open the web server in your browser:

```text
http://<TARGET_IP>/
```

The homepage contains an image rather than a conventional web application.

Inspect the page source:

```text
Ctrl + U
```

An HTML comment provides an important hint:

```html
<!-- Have you ever heard of steganography? -->
```

This suggests that information may be hidden inside the image.

### 5.2 Understanding steganography

Steganography is the technique of hiding information inside another file or medium.

Unlike encryption, which transforms information into an unreadable format, steganography attempts to conceal the existence of the information itself.

For example:

```text
Normal image:
brooklyn99.jpg

Image containing hidden information:
brooklyn99.jpg
       |
       v
   Hidden text file
       |
       v
   Extracted credentials
```

An image can look completely normal while containing additional hidden data.

### 5.3 Downloading the image

Use `wget` to retrieve the image from the web server:

```bash
wget http://$IP/brooklyn99.jpg
```

Verify the downloaded file:

```bash
file brooklyn99.jpg
```

Inspect its metadata:

```bash
exiftool brooklyn99.jpg
```

Metadata inspection is useful during steganography investigations, although hidden data is not necessarily stored in EXIF metadata.

### 5.4 Extracting hidden information with Steghide

Steghide is a tool that can embed and extract information from supported image and audio formats.

Attempt to extract the hidden content:

```bash
steghide extract -sf brooklyn99.jpg
```

| Option | Why it is used |
|---|---|
| `extract` | Selects extraction mode |
| `-sf` | Specifies the steganographic file |

When prompted for a passphrase, try an empty passphrase first by pressing Enter.

If successful, Steghide extracts a file, commonly named:

```text
note.txt
```

Read its contents:

```bash
cat note.txt
```

The extracted information contains credentials associated with another system user.

**Important:** The hidden information was not visible by simply opening the image. The HTML comment was the clue that directed the investigation toward steganography.

### 5.5 Alternative: Steghide passphrase recovery

If the image requires a passphrase instead of accepting an empty one, a wordlist-based approach can be used.

For example, Stegcracker:

```bash
stegcracker brooklyn99.jpg /usr/share/wordlists/rockyou.txt
```

Stegcracker attempts candidate passphrases against the embedded data.

If successful, it extracts the hidden content into an output file.

This is an alternative technique for analyzing protected Steghide content, not a required step when the image accepts an empty passphrase.

## 6. Task 4: Initial access through SSH

### 6.1 Understanding SSH

SSH stands for Secure Shell.

It is a cryptographic network protocol used to establish secure remote connections.

It normally operates on TCP port 22.

The credentials discovered during the previous enumeration stages can be used to authenticate to the target.

### 6.2 Connecting to the target

Use the SSH client:

```bash
ssh <USERNAME>@$IP
```

For example, the room provides two possible initial-access routes:

- Jake: credentials discovered through password auditing.
- Holt: credentials recovered through the hidden image information.

Enter the corresponding password when prompted.

After successful authentication, verify your identity:

```bash
whoami
```

Check your user ID and group memberships:

```bash
id
```

Check the current directory:

```bash
pwd
```

At this stage, you have obtained an initial foothold on the Linux machine.

## 7. Alternative initial-access method: SSH brute-forcing

### 7.1 Understanding the attack

The FTP note explicitly indicates that Jake is using a weak password.

This information creates an opportunity to investigate SSH authentication.

Hydra is a tool used to test authentication credentials against supported network services.

In this room, it can be used to test a candidate username against a password wordlist.

### 7.2 Preparing the RockYou wordlist

Kali Linux commonly includes the RockYou password list.

If it is compressed, extract it:

```bash
sudo gzip -dk /usr/share/wordlists/rockyou.txt.gz
```

Verify that the file exists:

```bash
ls -lh /usr/share/wordlists/rockyou.txt
```

### 7.3 Using Hydra against SSH

Only perform this operation against the authorized lab target.

```bash
hydra -l jake \
-P /usr/share/wordlists/rockyou.txt \
-t 4 -f ssh://$IP
```

| Option | Why it is used |
|---|---|
| `-l` | Specifies one username |
| `-P` | Specifies a password wordlist |
| `-t 4` | Uses four parallel tasks |
| `-f` | Stops after finding a valid credential |
| `ssh://` | Specifies SSH as the target service |

Hydra tests candidate passwords until it finds a valid combination or exhausts the wordlist.

Once valid credentials are discovered, connect using SSH:

```bash
ssh jake@$IP
```

This is an alternative to the steganography route.

Both approaches provide an initial foothold on the target.

## 8. Task 5: Linux enumeration

Once inside the machine, investigate the current user's permissions and the filesystem.

### 8.1 Identifying the current user

```bash
whoami
id
```

These commands identify the current account and its associated groups.

### 8.2 Exploring user directories

List the available home directories:

```bash
ls -la /home/
```

You may discover multiple user directories.

Inspect the accessible directories:

```bash
ls -la /home/<USERNAME>/
```

In this room, the user flag is located in Holt's home directory.

Depending on the account used for initial access, you may need to investigate another user's directory.

### 8.3 Locating the user flag

Once you have sufficient permissions, inspect the relevant file:

```bash
cat /home/holt/user.txt
```

This completes the user-level objective.

However, obtaining a normal user account does not mean that you have root privileges.

The next step is privilege escalation.

## 9. Task 6: Privilege escalation through sudo

### 9.1 Understanding sudo

`sudo` stands for Superuser Do.

It allows authorized users to execute commands with elevated privileges.

Administrators configure sudo permissions to control which commands users can execute and under which identities.

A poorly configured sudo rule can allow a normal user to execute commands as root.

### 9.2 Checking sudo permissions

The first command to run during this privilege escalation investigation is:

```bash
sudo -l
```

This displays the commands that the current user is allowed to execute through sudo.

The important finding in this room is that the user can execute:

```text
/usr/bin/less
```

with elevated privileges and without a password.

This is a dangerous configuration because `less` is not simply a file viewer.

It supports interactive command execution.

### 9.3 Understanding the less binary

`less` is a terminal-based pager.

It allows users to read large files page by page without printing the entire contents to the terminal.

For example:

```bash
less /etc/passwd
```

Inside the pager, users can navigate through the file and search its contents.

However, `less` also supports executing shell commands through its command interface.

When it is executed with root privileges, this functionality can become a privilege escalation vector.

### 9.4 Exploiting less through GTFOBins

GTFOBins is a reference containing techniques for abusing legitimate Unix binaries when they have excessive privileges.

Reference:

https://gtfobins.github.io/gtfobins/less/#sudo

Since the current user can execute `less` as root, launch it using sudo:

```bash
sudo less /etc/profile
```

Inside the `less` interface, enter:

```text
!/bin/sh
```

Press Enter.

The command launches a shell from inside `less`.

Because the original `less` process was executed with root privileges, the spawned shell inherits those privileges.

Verify the result:

```bash
whoami
```

Expected result:

```text
root
```

Check the user ID:

```bash
id
```

The shell should now operate with UID 0.

### 9.5 Accessing the root flag

Once root access has been obtained:

```bash
cat /root/root.txt
```

This completes the privilege escalation stage.

## 10. Understanding the two attack paths

Brooklyn Nine Nine provides two intended approaches to initial access.

| Stage | Jake route | Holt route |
|---|---|---|
| Initial information | Anonymous FTP note | Website source-code comment |
| Investigation | Weak password discovery | Image steganography |
| Tool | Hydra | Steghide |
| Credential discovery | SSH password | Hidden SSH credentials |
| Initial access | SSH as Jake | SSH as Holt |
| Final objective | User flag and root access | User flag and root access |

The important distinction is how the initial credentials are obtained.

Both routes demonstrate how information disclosure and weak security configurations can lead to system compromise.

## 11. Attack chain summary

```text
             Initial Reconnaissance
                      |
                      v
                  Nmap Scan
                      |
                      v
          FTP / HTTP / SSH Enumeration
                      |
              +-------+-------+
              |               |
              v               v
         Jake Route       Holt Route
              |               |
              v               v
       Anonymous FTP     Website Source
              |               |
              v               v
       Exposed Note       Hidden Image
              |               |
              v               v
       Weak Password     Steganography
              |               |
              v               v
            Hydra          Steghide
              |               |
              v               v
         SSH as Jake      SSH as Holt
              |               |
              +-------+-------+
                      |
                      v
                User Access
                      |
                      v
                  sudo -l
                      |
                      v
              Misconfigured less
                      |
                      v
               GTFOBins Technique
                      |
                      v
                 Root Shell
                      |
                      v
                 Root Flag
```

## 12. Defensive takeaways

| Weakness | Defensive action |
|---|---|
| Anonymous FTP access | Disable anonymous access unless explicitly required and restrict accessible files |
| Information disclosure | Review publicly accessible files and remove internal information |
| Weak SSH passwords | Enforce strong passwords, MFA where possible, and appropriate authentication policies |
| Sensitive information hidden in public images | Treat publicly accessible files as potential information disclosure sources |
| Excessive sudo permissions | Apply least privilege and avoid granting unrestricted execution to interactive utilities |
| Dangerous pager permissions | Audit sudo rules for binaries that can spawn shells or execute commands |
| Unrestricted root command execution | Regularly review sudo configurations and monitor privileged command execution |

## 13. Key concepts to remember

| Concept | Definition |
|---|---|
| FTP | Protocol used to transfer files between systems |
| Anonymous FTP | FTP access without an individual user account |
| SSH | Secure protocol for remote system administration |
| Hydra | Tool used for authentication testing and password auditing |
| Steganography | Hiding information inside another file or medium |
| Steghide | Tool for embedding and extracting hidden data |
| Information disclosure | Exposure of information that should not be publicly accessible |
| sudo | Mechanism for executing commands with elevated privileges |
| less | Terminal pager for viewing files |
| GTFOBins | Reference for abusing legitimate Unix binaries in security assessments |
| Privilege escalation | Obtaining privileges beyond the current user's permissions |

## 14. Final lessons

Brooklyn Nine Nine demonstrates how several basic security weaknesses can be combined to compromise a Linux system.

The main lessons are:

1. Anonymous FTP can expose sensitive information without authentication.
2. Small information leaks can reveal usernames and potential credentials.
3. Steganography can conceal information inside apparently ordinary image files.
4. Weak SSH passwords make remote authentication vulnerable to password attacks.
5. Linux privilege enumeration should always include checking `sudo -l`.
6. Legitimate Linux utilities can become privilege escalation vectors when incorrectly configured with sudo permissions.

The most important takeaway is that privilege escalation does not always require exploiting a software vulnerability.

Sometimes, a legitimate system utility with excessive permissions is enough to obtain complete control of a machine.

---

<div align="center">

**Learn. Practice. Document.**

*ZIAD Z.*

</div>