# TryHackMe: Pickle Rick

| Field | Value |
|---|---|
| Room | https://tryhackme.com/room/picklerick |
| Difficulty | Easy (about 30 minutes) |
| Topics | Port scanning, web enumeration, source-code recon, command injection, Linux privilege escalation |
| Platform used | Kali Linux attack box |
| Goal | Find 3 ingredients (flags) hidden on the target to complete Rick's potion |

> Spoiler policy: this writeup teaches the method, not the three ingredient strings. Run the commands yourself to get them.

## 1. Learning objectives

- Scan a host and decide which services matter.
- Read page source and common web files before trying anything noisy.
- Recognise a command-injection point in a web app and use it to get code execution.
- Escalate privileges on Linux by checking what you're allowed to run as another user.

## 2. Setup

Deploy the machine from the room page and note its IP. Add it to `/etc/hosts` so you can refer to it by name instead of typing an IP every time.

```bash
echo "<TARGET_IP> pickle_rick.thm" | sudo tee -a /etc/hosts
```

| Tool | Why it is used |
|---|---|
| `nmap` | Finds open ports and fingerprints the services behind them |
| `curl` / browser view-source | Reads raw HTML, including comments hidden from the rendered page |
| `gobuster` or `dirb` | Brute-forces hidden directories and files a web server hosts |
| Browser login form | Target for discovered credentials |
| A command-injection field in the app | The actual way in — see Task 2 |
| `nc` (netcat) | Catches a reverse shell if you choose that route, or just interacts with raw TCP |
| `sudo -l` | Lists what the current user can run as another user without a password |

## 3. Task 1: Reconnaissance

### 3.1 Port scan

```bash
nmap -p- --open -sS -n -Pn -oN scan.txt pickle_rick.thm
```

| Flag | Why it is used |
|---|---|
| `-p-` | Scans all 65535 ports, not just the top 1000 — CTF boxes often hide services on unusual ports |
| `--open` | Only lists ports that responded, cutting noise |
| `-sS` | SYN scan: faster and stealthier than a full TCP connect scan |
| `-n` | Skips reverse DNS lookups, speeding the scan up |
| `-Pn` | Skips the host-alive ping check, since some targets block ICMP and would otherwise be skipped entirely |
| `-oN` | Saves output to a file you can grep later |

Expect an open web port (Apache) and SSH. Once you know the web port, fingerprint it:

```bash
nmap -sV -sC -p<port> pickle_rick.thm
```

`-sV` detects service versions, `-sC` runs nmap's default safe script set (banner grabs, common misconfig checks).

### 3.2 Reading the page

Open the site in a browser and view the page source (`Ctrl+U`), not just the rendered page — comments left in HTML are invisible on screen but readable in source. Look for anything that resembles a username or hint.

```bash
curl -s http://pickle_rick.thm/ | grep -i -A2 -B2 '<!--'
```

`grep -i` is case-insensitive, `-A2 -B2` shows 2 lines of context around each match so you don't miss where a comment starts or ends.

### 3.3 Checking standard files

```bash
curl -s http://pickle_rick.thm/robots.txt
```

`robots.txt` tells search-engine crawlers what *not* to index — site owners sometimes list sensitive paths here by mistake, effectively advertising them to anyone who checks.

### 3.4 Directory brute-forcing

```bash
gobuster dir -u http://pickle_rick.thm -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt -x php,txt,html
```

| Flag | Why it is used |
|---|---|
| `dir` | Tells gobuster to brute-force directories/files, not DNS or vhosts |
| `-u` | Target URL |
| `-w` | Wordlist of candidate names to try |
| `-x php,txt,html` | Also tries each candidate with these extensions, since a bare guess like `admin` might really be `admin.php` |

Look for a login page and any assets directory. An image or CSS folder sometimes hides a credentials file in plain sight.

## 4. Task 2: Getting a foothold

With a username (from source comments) and a password (often found in a hidden file during enumeration), log in to the CMS admin panel you discovered.

Inside, look for any page that **runs a system command on your behalf** — a common one in this room is a field meant to run a single, fixed command (like `ls`) but which does not validate its input.

### Why this is exploitable

```
Intended use:  field -> ls                    -> server runs: ls
Abuse:         field -> ls ; whoami           -> server runs: ls ; whoami
```

If the application builds a shell command by directly concatenating your input instead of treating it as plain data, a shell metacharacter like `;`, `&&`, `|`, or a newline lets you append your own command. This class of bug is called **OS command injection**.

```bash
ls ; whoami
ls ; cat /etc/passwd
```

Confirm you have command execution, then look around:

```bash
ls -la /home/*
sudo -l
```

`sudo -l` is the single most useful command after landing a shell: it lists every command the current account can run as another user, with or without a password — which is exactly how this room's privilege escalation works.

## 5. Task 3: Privilege escalation and the final ingredient

If `sudo -l` shows you can run a specific binary as root, GTFOBins (gtfobins.github.io) documents how most common binaries can be abused to spawn a root shell, read arbitrary files, or write arbitrary files when granted sudo rights — check the relevant entry for the binary you found.

General pattern for a binary that can read any file as root:

```bash
sudo <binary> /root/3rd.txt
```

If you have a true interactive shell rather than only a web command-injection box, confirm with:

```bash
whoami
id
cat /root/<final_ingredient_file>
```

## 6. Defensive takeaways

| Lesson | Defender's action |
|---|---|
| HTML comments leak information | Strip developer comments and credentials from anything shipped to production |
| Hidden files are not secret | Don't rely on obscure paths; enforce real authentication on every sensitive route |
| String-built shell commands are dangerous | Use parameterised APIs (e.g. `subprocess.run([...])` instead of `os.system(string)`); never pass raw user input to a shell |
| Broad `sudo` grants are risky | Grant the minimum command and minimum arguments needed (`sudoers` with fixed args), and check new rules against GTFOBins before deploying them |

<div align="center">

**Learn. Practice. Document.**

*ZIAD Z.*

</div>