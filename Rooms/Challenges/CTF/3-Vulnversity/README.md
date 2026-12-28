# TryHackMe: Vulnversity

| Field | Value |
|---|---|
| Room | https://tryhackme.com/room/vulnversity |
| Difficulty | Easy (about 45 minutes) |
| Topics | Active reconnaissance, directory brute-forcing, unrestricted file upload, reverse shells, SUID privilege escalation |
| Platform used | Kali Linux (AttackBox or VPN) |
| Goal | Get a shell on the box, read the user flag, then escalate to root |

> Spoiler policy: this writeup teaches the method, not the room's flag values or its exact IP, directory name, or credentials — those are unique to your deployed instance.

## 1. Learning objectives

- Run a full port scan and decide which services are worth investigating.
- Brute-force hidden web directories to find functionality that isn't linked anywhere.
- Understand why an unrestricted file upload is dangerous and how extension filters are bypassed.
- Catch a reverse shell with netcat.
- Find and abuse a SUID binary to escalate from a low-privilege user to root.

## 2. Setup

Deploy the machine from the room page and connect via the AttackBox or your own VPN connection, then record the target IP.

```bash
echo "<TARGET_IP> vulnversity.thm" | sudo tee -a /etc/hosts
```

| Tool | Why it is used |
|---|---|
| `nmap` | Finds open ports and identifies the services and versions behind them |
| `gobuster` (or `ffuf`/`dirb`) | Brute-forces directories a web server hosts but doesn't link publicly |
| A web browser | Interacts with the discovered upload form |
| `php-reverse-shell.php` (pentestmonkey) | A ready-made PHP script that calls back to your machine once executed |
| `nc` (netcat) | Listens on your machine for the shell the uploaded script sends back |
| `find` | Searches the filesystem for SUID binaries once you have a shell |
| GTFOBins (gtfobins.github.io) | Documents how specific SUID binaries can be abused for privilege escalation |

## 3. Task 2: Reconnaissance

```bash
nmap -sV -sC -p- -oN scan.txt vulnversity.thm
```

| Flag | Why it is used |
|---|---|
| `-sV` | Detects service versions — the web server version here points toward later exploitation steps |
| `-sC` | Runs nmap's default script set: banner grabs, basic enumeration |
| `-p-` | Scans all 65535 ports; this room deliberately hides its interesting port outside the common range |
| `-oN` | Saves output to a file so you can grep it later instead of re-scanning |

Expect to find FTP, SSH and an HTTP(S) port in the output. Note which port serves the web application — it is not the default port 80, which is the whole point of scanning every port rather than just the common ones.

## 4. Task 3: Locating directories

Browsing the site's homepage alone won't reveal much, because the interesting functionality isn't linked from the navigation. Brute-force it:

```bash
gobuster dir -u http://vulnversity.thm:<port> -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt
```

| Flag | Why it is used |
|---|---|
| `dir` | Brute-forces directories/files, as opposed to DNS subdomains or vhosts |
| `-u` | Target URL, including the non-default port found in Task 2 |
| `-w` | Wordlist of candidate directory names |

Look for a path that looks like it hosts an upload feature. Visit it in your browser to confirm.

## 5. Task 4: Compromising the web server

### 5.1 Why file upload is a common vulnerability

```
Safe design:    validate file CONTENT and type server-side, store outside the web root,
                rename on disk, never execute uploaded files
This box:       only checks the file EXTENSION client-side or with an incomplete blocklist
```

An upload form that only blocks `.php` can often still be tricked with an equivalent extension the server will still execute as PHP — this room's extension list is visible in its task text (`.php3`, `.php4`, `.php5`, `.phtml`, etc.). Knowing which extensions a web server (Apache with `mod_php`, in this case) treats as executable PHP, rather than a flat extension blocklist, is exactly the gap this task tests.

```bash
gobuster dir -u http://vulnversity.thm:<port>/internal -w /usr/share/wordlists/seclists/Discovery/Web-Content/web-extensions.txt -x php,php3,php4,php5,phtml
```

Confirm which extension the upload form accepts by trying a harmless test file first, before uploading anything that executes code.

### 5.2 Preparing the payload

Download a known-good PHP reverse shell template (pentestmonkey's `php-reverse-shell.php` is the standard one and ships on Kali under `/usr/share/webshells/php/`).

```bash
cp /usr/share/webshells/php/php-reverse-shell.php ./shell.phtml
```

Edit two lines near the top of the file: your IP (the `tun0` interface — check with `ip a` or `ifconfig tun0`) and a port you choose to listen on.

```bash
ip a show tun0
```

Renaming the file to a permitted extension (e.g. `.phtml`) is what lets it pass the upload filter while Apache still executes it as PHP — this is the actual exploit, not the shell code itself.

### 5.3 Catching the shell

Start a listener **before** you trigger the upload, since the payload connects out the moment it runs:

```bash
nc -lvnp <port>
```

| Flag | Why it is used |
|---|---|
| `-l` | Listen for an incoming connection |
| `-v` | Verbose, so you see the connection arrive |
| `-n` | Skip DNS resolution |
| `-p` | Local port to listen on, matching the port you set inside the shell file |

Upload `shell.phtml`, then browse to wherever uploads are served (often `/internal/uploads/shell.phtml`) to trigger execution. Your listener should receive a connection.

### 5.4 Stabilising the shell

A raw netcat shell is fragile (no tab-completion, breaks on Ctrl+C). Upgrade it:

```bash
python3 -c 'import pty;pty.spawn("/bin/bash")'
```

Then find the user flag:

```bash
find / -iname "user.txt" 2>/dev/null
```

`2>/dev/null` discards permission-denied noise so only real hits show.

## 6. Task 5: Privilege escalation

### 6.1 Finding SUID binaries

A SUID (Set User ID) bit on an executable means it runs with its **owner's** privileges, not the invoking user's. If root owns a SUID binary that lets you read files, write files, or spawn a shell, you can use it to escalate.

```bash
find / -perm -u=s -type f 2>/dev/null
```

| Part | Why it is used |
|---|---|
| `-perm -u=s` | Matches files with the SUID bit set |
| `-type f` | Restricts results to regular files, skipping directories |
| `2>/dev/null` | Hides permission errors from directories you can't read |

Compare the output against the standard SUID binaries every Linux system ships with. One entry won't belong on that list — that's the binary this room wants you to find.

### 6.2 Exploiting it

Look that binary up on GTFOBins (gtfobins.github.io) under its "SUID" heading. GTFOBins documents, for dozens of common Unix binaries, the exact one-liner that abuses a SUID bit on that binary to spawn a root shell or read/write arbitrary files — use the command it lists for your binary's SUID case.

```bash
whoami
cat /root/root.txt
```

## 7. Defensive takeaways

| Lesson | Defender's action |
|---|---|
| Scanning only common ports misses services | Scan the full port range during an assessment or audit, not just the top 1000 |
| Unlinked pages aren't hidden | Don't rely on obscurity; enforce authentication on every sensitive route, including ones with no visible link |
| Extension blocklists are bypassable | Validate file content (magic bytes/MIME sniffing) server-side, store uploads outside the web root, and never let the web server execute files from the upload directory |
| SUID bits are high-value targets | Audit SUID binaries regularly (`find / -perm -u=s`) and remove the bit from anything that doesn't need it |

<div align="center">

**Learn. Practice. Document.**

*ZIAD Z.*

</div>