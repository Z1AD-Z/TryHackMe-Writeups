# Day 08 — Behind Every Door: Directory Enumeration & Brute Forcing

<p align="center">
  <img src="screenshots/p.png" alt="TryHackMe Advent of Cyber 2026 — Day 08 Completion" width="500"/>
</p>

<p align="center">
  <b>TryHackMe Advent of Cyber 2026</b><br/>
  Discovering Hidden Web Directories and Exposed Configuration Files
</p>

---

## Overview

**Day 08** focuses on website directory enumeration and brute forcing, demonstrating how attackers can discover hidden pages, directories, and files that are not publicly linked from a website's homepage.

In this challenge, McSkidy investigates **The Wareville Gazette**, a local newspaper website suspected of being the next target of the GET Bandits.

Although the homepage does not expose an administrative login page, McSkidy suspects that the website contains hidden resources that could reveal more about its internal structure.

Using **Gobuster**, a directory enumeration tool, I performed automated searches against the target website to discover hidden directories and exposed configuration files.

The investigation revealed an administrative panel (`/admin/`) and a publicly accessible `config.env` file containing credentials required to access it.

### Challenge Information

| Category | Details |
|---|---|
| Platform | TryHackMe |
| Event | Advent of Cyber 2026 |
| Day | 08 |
| Challenge | Behind Every Door / Directory Enumeration & Brute Forcing |
| Target | The Wareville Gazette |
| Main Tool | Gobuster (`v3.8`) |
| Wordlist | `/usr/share/wordlists/dirb/common.txt` |
| Main Topics | Directory Enumeration, Brute Forcing, Web Security, Information Disclosure |
| Status | Completed |

---

## Learning Objectives

By completing this room, I learned how to:

- Understand what hidden web directories and files are.
- Explain the difference between directory enumeration and brute forcing.
- Understand dictionary-based brute-force techniques.
- Use Gobuster to discover hidden website resources.
- Work with wordlists during directory enumeration.
- Interpret HTTP status codes returned by web servers.
- Identify exposed configuration files using file extensions.
- Understand the security risks of publicly accessible configuration files.
- Investigate an administrative login page using information discovered during enumeration.

---

## Lab Environment

The challenge requires two running environments:

| Component | Purpose |
|---|---|
| Target Machine | Hosts The Wareville Gazette website (`10.67.137.198`) |
| AttackBox | Provides the tools required for enumeration |
| Gobuster | Performs automated directory and file discovery |
| Wordlist | Provides candidate directory and file names |
| Browser | Used to inspect discovered resources and access the admin panel |

### Target Information

The Gazette website was accessible through the target machine's IP address.

```text
Target URL: [http://10.67.137.198/](http://10.67.137.198/)
```

**Note:** The target IP may change when the lab machine is restarted. Always use the active IP address displayed by TryHackMe.

### Tools Used

| Tool | Purpose |
|---|---|
| Gobuster | Directory and file enumeration |
| DIRB Common Wordlist | Provides common directory and file name candidates |
| Web Browser | Accesses the target website and discovered resources |
| Terminal | Executes enumeration commands |

---

# Task 1 — Introduction

The first task introduces the Wareville Gazette investigation and explains the required lab environment.

McSkidy suspects that the GET Bandits may target The Wareville Gazette because the website could contain hidden resources that have not been properly secured.

Before beginning the investigation, I reviewed the connection instructions and started both required environments:

1. Started the target Lab Machine.
2. Started the TryHackMe AttackBox.
3. Waited for the target machine to become available.
4. Accessed the Gazette website through the browser.

**Target Website:**

```text
[http://10.67.137.198/](http://10.67.137.198/)
```

**Status:** Completed.

---

# Task 2 — What Is a Hidden Folder Really?

## 1. Understanding Website Directories

Websites organize their resources into files and directories, similar to how files are organized on a computer.

For example, a website may contain:

```text
website/
│
├── index.html
├── about/
│   └── index.html
├── contact/
│   └── index.html
├── admin/
│   └── index.php
└── config.env
```

Each directory can contain different pages, scripts, configuration files, or other resources.

When a visitor clicks a link, the browser requests a specific resource from the web server.

However, not every directory or file is necessarily linked from the homepage.

Some resources may exist on the server without being directly accessible through the website's navigation.

Examples include:

- Administrative login pages.
- Backup directories.
- Configuration files.
- Development resources.
- Old or forgotten website pages.

These resources are often called **hidden directories or hidden files**.

### Important Security Concept

A directory is not protected simply because it is not linked from the homepage.

An attacker who discovers its URL may still be able to access it if the server does not enforce appropriate access controls.

This is why relying on obscurity alone is not an effective security measure.

## 2. Understanding Directory Brute Forcing

**Directory brute forcing**, commonly referred to as directory enumeration, is a technique used to discover directories and files hosted on a web server.

Instead of manually guessing website paths one at a time, an automated tool tests a large list of possible names.

For example:

```text
/admin
/login
/backup
/config
/dashboard
/staff
```

The tool sends HTTP requests to each candidate path and analyzes the responses returned by the server.

This makes it possible to identify resources that are not linked publicly.

## 3. Dictionary Attack vs Pure Brute Force

The room introduces two different approaches to guessing possible paths.

### Dictionary-Based Enumeration

A dictionary attack uses a predefined wordlist containing common or likely directory and file names.

For example:

```text
admin
login
backup
config
dashboard
```

The tool checks these names against the target website.

This approach is generally faster because it focuses on realistic candidates.

Gobuster uses this type of approach when performing directory enumeration with a wordlist.

### Pure Brute Force

Pure brute force systematically tries every possible combination within a defined character set and length.

For example, a four-digit combination could be tested as follows:

```text
0000
0001
0002
0003
...
9999
```

Although this approach can eventually cover every possible combination, it may require significantly more time and resources.

### Comparison

| Technique | Description |
|---|---|
| Dictionary Attack | Tests predefined, likely names from a wordlist |
| Pure Brute Force | Tests all possible combinations within a defined range |
| Directory Enumeration | Searches for existing website paths and resources |

**Key Point:** Directory enumeration with a wordlist is useful because it allows security professionals to identify potentially exposed website resources efficiently.

## 4. Understanding Gobuster

**Gobuster** is an open-source command-line tool written in Go.

It supports several enumeration modes, including:

- Directory and file enumeration.
- DNS subdomain enumeration.
- Virtual host discovery.

For this challenge, I used Gobuster in **directory enumeration mode**.

The tool requires two main pieces of information:

| Requirement | Description |
|---|---|
| Target URL | The website being investigated |
| Wordlist | The list of possible directory or file names |

### Task 2 — Challenge Question

**Question:** What do we call it when a tool automatically tries thousands of possible folder or file names on a website to find ones the developer didn't link publicly?

**Answer:**

```text
Directory brute forcing
```

---

# Task 3 — Get Bandits and Their Site

The third task focuses on performing an actual investigation against The Wareville Gazette website.

The objective is to discover hidden website resources, identify an administrative login page, find an exposed configuration file, and use the disclosed credentials to access the dashboard.

## 1. Initial Website Reconnaissance

Before running any enumeration tools, I accessed the target website:

```text
[http://10.67.137.198/](http://10.67.137.198/)
```

The homepage displayed The Wareville Gazette with news articles and a search bar.

However, no obvious link to an administrative login page was visible.

This suggested that an administrative interface might exist without being publicly linked.

<p align="center">
  <img src="screenshots/pc3.png" alt="The Wareville Gazette Public Homepage" width="750"/>
</p>

To investigate further, I used Gobuster.

## 2. First Gobuster Scan — Directory Enumeration

The first scan focused on discovering common directories and files hosted on the target website.

### Command

```bash
gobuster dir -u [http://10.67.137.198](http://10.67.137.198) -w /usr/share/wordlists/dirb/common.txt
```

### Command Breakdown

| Argument | Description |
|---|---|
| `gobuster` | Launches the Gobuster tool |
| `dir` | Selects directory enumeration mode |
| `-u` | Specifies the target URL |
| `-w` | Specifies the wordlist |

### Wordlist Used

```text
/usr/share/wordlists/dirb/common.txt
```

This wordlist contains common directory and file names frequently used in web applications.

### Results

The scan returned several interesting results:

```text
/.hta                 (Status: 403)
/.htaccess            (Status: 403)
/.htpasswd            (Status: 403)
/admin                (Status: 301) [--> [http://10.67.137.198/admin/](http://10.67.137.198/admin/)]
/index.html           (Status: 200)
/server-status        (Status: 403)
```

<p align="center">
  <img src="screenshots/pc4.png" alt="First Gobuster Scan Discovering /admin" width="750"/>
</p>

### Understanding the Results

| Path | HTTP Status | Interpretation |
|---|---|---|
| `/.hta` | 403 | Resource access forbidden |
| `/.htaccess` | 403 | Resource access forbidden |
| `/.htpasswd` | 403 | Resource access forbidden |
| `/admin` | 301 | Resource exists and redirects to `/admin/` |
| `/index.html` | 200 | Resource successfully accessible |
| `/server-status` | 403 | Resource access forbidden |

### Important HTTP Status Codes

| Status Code | Meaning | Interpretation |
|---|---|---|
| 200 | OK | The requested resource was successfully returned |
| 301 | Moved Permanently | The requested resource redirects to another URL |
| 403 | Forbidden | The server refuses access to the requested resource |
| 404 | Not Found | The requested resource does not exist or is not exposed at that path |

A `301` response does not mean that a directory is inaccessible. It commonly indicates that the server redirects the request to a normalized URL.

### Important Discovery: `/admin`

The most interesting result was:

```text
/admin (Status: 301)
```

The server redirected the request to:

```text
[http://10.67.137.198/admin/](http://10.67.137.198/admin/)
```

<p align="center">
  <img src="screenshots/pc5.png" alt="Copying the Discovered /admin URL from Gobuster Output" width="750"/>
</p>

After accessing this URL through the browser, I discovered the Gazette's administrative login page (**The Wareville Gazette — Staff Portal**).

<p align="center">
  <img src="screenshots/pc6.png" alt="The Wareville Gazette Staff Portal Login Page" width="750"/>
</p>

This confirmed that an administrative interface existed even though it was not publicly linked from the homepage.

**Finding:** The administrative panel was discoverable through directory enumeration.

## 3. Second Gobuster Scan — Finding Configuration Files

Discovering the admin panel was only the first step.

To access it, authentication credentials were required.

The challenge explains that developers sometimes accidentally leave configuration files inside publicly accessible web directories.

These files may contain sensitive information, including:

- Database usernames.
- Database passwords.
- Application credentials.
- API keys.
- Other configuration values.

To search for files with the `.env` extension, I performed a second Gobuster scan.

### Command

```bash
gobuster dir -u [http://10.67.137.198](http://10.67.137.198) -w /usr/share/wordlists/dirb/common.txt -x env
```

### Understanding the `-x` Flag

The `-x` option tells Gobuster to append a specified file extension to the names in the wordlist.

In this case:

```text
-x env
```

Gobuster attempts names such as:

```text
admin.env
config.env
backup.env
login.env
```

This makes it possible to discover files that might not be found during a directory-only search.

### Results

The second scan revealed an additional resource:

```text
/.htaccess            (Status: 403)
/.hta                 (Status: 403)
/.hta.env             (Status: 403)
/.htaccess.env        (Status: 403)
/.htpasswd.env        (Status: 403)
/.htpasswd            (Status: 403)
/admin                (Status: 301) [--> [http://10.67.137.198/admin/](http://10.67.137.198/admin/)]
/config.env           (Status: 200)
/index.html           (Status: 200)
/server-status        (Status: 403)
```

<p align="center">
  <img src="screenshots/pc7.png" alt="Second Gobuster Scan Discovering /config.env" width="750"/>
</p>

### Important Discovery: `config.env`

The most important result was:

```text
/config.env (Status: 200)
```

Unlike the first scan, the second scan discovered the configuration file because the `.env` extension was explicitly included.

The `200` response indicated that the resource was accessible.

**Finding:** A configuration file containing sensitive application information was publicly exposed.

## 4. Investigating the Exposed Configuration File

After discovering `config.env`, I accessed it directly through the browser.

### URL

```text
[http://10.67.137.198/config.env](http://10.67.137.198/config.env)
```

The file displayed its contents in plain text without requiring authentication:

```env
APP_NAME=Wareville Gazette CMS
CMS_USERNAME=admin
CMS_PASSWORD=Gazette2026!
```

<p align="center">
  <img src="screenshots/pc8.png" alt="Exposed config.env Contents in Browser" width="750"/>
</p>

These variables represented the credentials used by the Gazette's content management system:

- **Username:** `admin`
- **Password:** `Gazette2026!`

### Security Implication

An exposed configuration file can result in serious information disclosure.

If sensitive credentials are stored in a publicly accessible directory, anyone who discovers the file may be able to retrieve them.

This can allow attackers to:

- Access administrative interfaces.
- Modify website content.
- Obtain additional internal information.
- Compromise other systems if credentials are reused.

**Finding:** The Gazette exposed administrative credentials through a publicly accessible configuration file.

## 5. Accessing the Administrative Panel

After retrieving the required credentials, I returned to the previously discovered administrative login page.

### Admin Panel URL

```text
[http://10.67.137.198/admin/](http://10.67.137.198/admin/)
```

### Login Information

| Field | Value |
|---|---|
| Username | `admin` |
| Password | `Gazette2026!` |

I submitted the credentials to the login form and successfully accessed the Gazette's administrative dashboard.

**Finding:** The exposed configuration file provided the credentials necessary to access the administrative interface.

## 6. Retrieving the Dashboard Flag

After successfully logging in, I inspected the administrative dashboard.

The final objective was to identify the flag displayed inside the dashboard.

### Flag

```text
THM{WEBSITE_HACKED001}
```

<p align="center">
  <img src="screenshots/pc10.png" alt="Staff Dashboard Displaying Captured Flag" width="750"/>
</p>

**Result:** Dashboard access successfully completed.

---

# Investigation Summary

The investigation demonstrated how an attacker could progress from a publicly accessible website to an administrative dashboard by exploiting exposed resources.

The process can be summarized as follows:

1. Visit the Gazette homepage.
2. Identify that no administrative login link is publicly visible.
3. Use Gobuster with a common wordlist to enumerate directories.
4. Discover the `/admin/` administrative interface.
5. Perform a second enumeration scan using the `.env` extension.
6. Discover the publicly accessible `/config.env` file.
7. Retrieve the CMS credentials (`admin` / `Gazette2026!`) from the configuration file.
8. Authenticate to the administrative panel.
9. Access the dashboard and retrieve the challenge flag (`THM{WEBSITE_HACKED001}`).

### Key Findings

| Finding | Evidence | Security Impact |
|---|---|---|
| Hidden admin panel | `/admin/` | Administrative interface discoverable through enumeration |
| Exposed configuration file | `/config.env` | Sensitive information disclosure |
| Publicly accessible credentials | `CMS_USERNAME=admin` and `CMS_PASSWORD=Gazette2026!` | Unauthorized administrative access |
| Successful dashboard access | Admin login | Compromise of the exposed administrative interface |

---

## Challenge Questions and Answers

### Task 2 — What Is a Hidden Folder Really?

| # | Question | Answer |
|---|---|---|
| 1 | What do we call it when a tool automatically tries thousands of possible folder or file names on a website? | **Directory brute forcing** |

### Task 3 — Get Bandits and Their Site

| # | Question | Answer |
|---|---|---|
| 1 | What is the path of the hidden admin panel that Gobuster discovered? | `/admin/` |
| 2 | What is the admin password disclosed in the `config.env` file? | `Gazette2026!` |
| 3 | What is the flag value after logging in to the admin panel's dashboard? | `THM{WEBSITE_HACKED001}` |

---

## Defensive Lessons — How to Protect Web Applications

The challenge demonstrates several common web security weaknesses and the importance of properly protecting administrative resources.

### 1. Do Not Rely on Hidden URLs

An administrative page should never be considered secure simply because it is not linked from the homepage.

Attackers can discover hidden paths using automated enumeration tools.

**Recommendation:** Enforce authentication and authorization on all sensitive administrative resources.

### 2. Protect Configuration Files

Sensitive files such as `.env` files should never be publicly accessible.

These files may contain database credentials, application secrets, API keys, and other sensitive information.

**Recommendation:**

- Store configuration files outside the public web root.
- Restrict direct access to sensitive files.
- Configure the web server to deny access to environment and backup files.
- Avoid storing credentials in publicly accessible directories.

### 3. Secure Administrative Credentials

Credentials exposed through configuration files can give attackers access to sensitive functionality.

**Recommendation:**

- Use strong and unique passwords.
- Enable multi-factor authentication where possible.
- Rotate exposed credentials immediately.
- Avoid reusing administrative passwords across different systems.
- Apply the principle of least privilege.

### 4. Monitor Enumeration Activity

Automated directory enumeration can generate large numbers of HTTP requests against a website.

**Recommendation:**

- Monitor unusual request patterns.
- Review web server access logs.
- Implement suitable rate limiting.
- Use web application firewalls where appropriate.
- Investigate repeated requests targeting common administrative and configuration paths.

### 5. Remove Unnecessary Resources

Old configuration files, backups, and development resources should not remain publicly available.

**Recommendation:** Regularly audit web server directories and remove files that are no longer required.

---

## Key Takeaways

Day 08 provided practical experience with website directory enumeration and demonstrated how seemingly hidden resources can expose sensitive information.

The main lessons learned include:

1. **Directory Enumeration:** Understanding how automated tools discover hidden web directories and files.
2. **Gobuster:** Learning how to use wordlists to identify resources hosted on a web server.
3. **HTTP Status Codes:** Interpreting responses such as `200`, `301`, and `403` during enumeration.
4. **File Extension Discovery:** Using the `-x` option to search for files with specific extensions.
5. **Information Disclosure:** Understanding the risks of exposing configuration files containing sensitive information.
6. **Credential Exposure:** Recognizing how leaked application credentials can lead to unauthorized access.
7. **Web Application Security:** Understanding why administrative interfaces and configuration files require proper protection.

---

## Conclusion

Day 08 demonstrated how automated directory enumeration can reveal resources that are not publicly linked on a website.

Using Gobuster, I discovered The Wareville Gazette's hidden administrative panel and identified a publicly accessible `config.env` file.

The exposed configuration file contained the credentials required to access the administrative dashboard, demonstrating how a seemingly minor configuration mistake can lead to a more serious security compromise.

The challenge reinforced an important security principle:

**Security through obscurity is not security. Hidden directories and files must still be protected by proper access controls, secure configuration, and continuous monitoring.**

---

## References

- [TryHackMe — Advent of Cyber 2026](https://tryhackme.com/adventofcyber26)
- [Gobuster — GitHub Repository](https://github.com/OJ/gobuster)
- [OWASP — Directory Browsing](https://owasp.org/www-community/vulnerabilities/Directory_indexing)
- [OWASP — Secrets Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html)
- [OWASP — Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)

---

<p align="center">
  <b>Learn. Practice. Document.</b><br/>
  TryHackMe Advent of Cyber 2026 — Day 08
</p>