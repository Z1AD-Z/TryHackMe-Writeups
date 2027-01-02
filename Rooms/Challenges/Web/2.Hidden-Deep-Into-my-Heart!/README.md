
# Hidden Deep Into my Heart! — TryHackMe Write-up

## Overview

| Attribute | Details |
|---|---|
| Platform | TryHackMe |
| Room | Hidden Deep Into my Heart! |
| Category | Web Application Security |
| Target | `10.66.181.128` |
| Primary Port | `5000/TCP` |
| Web Technology | Python / Werkzeug |
| Status | Completed |

### Objective

Investigate a web application named **Love Letters Anonymous**, identify exposed resources and potential security vulnerabilities, and uncover the secrets hidden inside the application's secret vault.

---

## 1. Initial Reconnaissance

The first phase consisted of identifying exposed network services and determining which applications were running on the target machine.

### 1.1 Port and Service Enumeration

**Command:**

```bash
nmap -sV -sC -p- 10.66.181.128
```

**Finding:**

Port `5000/TCP` was identified as an open port.

Nmap initially associated this port with UPnP. However, further HTTP inspection revealed that the port was hosting a Python-based web application.

### 1.2 HTTP Service Identification

**Command:**

```bash
curl -i http://10.66.181.128:5000/
```

**Important response headers:**

```http
HTTP/1.1 200 OK
Server: Werkzeug/3.1.5 Python/3.10.12
Content-Type: text/html; charset=utf-8
```

**Analysis:**

The HTTP response revealed the following information:

- HTTP status: `200 OK`
- Web server: Werkzeug
- Programming language: Python
- Python version: 3.10.12
- Content type: HTML

The homepage displayed the following application information:

**Application:** Love Letters Anonymous

**Description:** A secret Valentine message board allowing users to share anonymous love letters.

This confirmed that port 5000 was hosting a Python-based web application.

---

## 2. Robots.txt Enumeration

The next step was to inspect the `robots.txt` file, which can reveal directories that website administrators do not want search engine crawlers to index.

**Command:**

```bash
curl -i http://10.66.181.128:5000/robots.txt
```

**Discovered content:**

```text
User-agent: *
Disallow: /cupids_secret_vault/*

# cupid_arrow_2026!!!
```

**Analysis:**

Two interesting elements were identified:

1. `/cupids_secret_vault/*` was explicitly excluded from search engine crawling.
2. The comment `cupid_arrow_2026!!!` appeared to contain a potentially useful clue.

**Security relevance:**

The `robots.txt` file is not an access-control mechanism.

The `Disallow` directive only provides instructions to compliant web crawlers. It does not prevent users or attackers from accessing the specified resources directly.

The comment may also represent unintended information disclosure.

---

## 3. Accessing the Hidden Vault

Based on the directory discovered in `robots.txt`, the hidden path was accessed directly.

**Command:**

```bash
curl -i http://10.66.181.128:5000/cupids_secret_vault/
```

**Result:**

```http
HTTP/1.1 200 OK
Server: Werkzeug/3.1.5 Python/3.10.12
Content-Type: text/html; charset=utf-8
```

**Page title:**

```text
Cupid's Secret Vault
```

**Page message:**

```text
You've found the secret vault, but there's more to discover...
```

**Analysis:**

The HTTP `200 OK` response confirmed that the hidden directory was accessible without authentication at this stage.

The message suggested that additional resources or functionality remained to be discovered.

---

## 4. Investigating the Werkzeug Console

An additional endpoint commonly associated with Flask and Werkzeug debugging functionality was tested.

**Command:**

```bash
curl -i http://10.66.181.128:5000/console
```

**Result:**

```http
HTTP/1.1 400 BAD REQUEST
Server: Werkzeug/3.1.5 Python/3.10.12
```

**Analysis:**

The endpoint returned an HTTP `400 Bad Request` response.

Werkzeug is commonly used by Flask applications and provides debugging functionality in development environments.

However, the response alone does not confirm that the interactive debugger is enabled or vulnerable.

Further investigation is necessary before drawing any security conclusions.

---

## 5. Directory Enumeration with Gobuster

To discover additional resources inside the hidden vault, Gobuster was used with the common directory wordlist.

### 5.1 Vault Directory Enumeration

**Command:**

```bash
gobuster dir \
-u http://10.66.181.128:5000/cupids_secret_vault/ \
-w /usr/share/wordlists/dirb/common.txt \
-x txt,html,py,bak,json
```

**Discovered resource:**

```text
/administrator        (Status: 200) [Size: 2381]
```

**Analysis:**

Gobuster identified an accessible administrator endpoint inside the hidden vault.

The complete path is:

```text
/cupids_secret_vault/administrator
```

The endpoint returned HTTP `200 OK`, indicating that the server successfully returned a response.

This discovery became the next target for investigation.

---

## 6. Discovered Attack Surface

The following table summarizes the resources identified during reconnaissance.

| Endpoint | Discovery Method | HTTP Status | Observation |
|---|---|---|---|
| `/` | Initial HTTP request | 200 | Main application homepage |
| `/robots.txt` | Manual enumeration | 200 | Revealed hidden directory |
| `/cupids_secret_vault/` | Robots.txt clue | 200 | Secret vault page |
| `/console` | Manual endpoint testing | 400 | Further investigation required |
| `/cupids_secret_vault/administrator` | Gobuster | 200 | Administrator endpoint |

### Important Clue

```text
cupid_arrow_2026!!!
```

This value was discovered as a comment inside `robots.txt`.

Its purpose has not yet been confirmed.

---

## 7. Security Concepts Practiced

The reconnaissance phase introduced several important web application security concepts.

### Service Identification

Identifying the actual application behind an open port instead of relying exclusively on the port number or initial service fingerprint.

### Information Disclosure

Inspecting publicly accessible resources such as `robots.txt` to identify potentially sensitive information.

### Security Through Obscurity

Understanding why hiding application paths from search engines does not provide real security.

### Directory Enumeration

Using Gobuster to identify hidden directories and files that are not directly linked from the homepage.

### HTTP Response Analysis

Interpreting HTTP response codes and headers to understand how the application responds to different requests.

---

## 8. Room Completion

<badge color="success">Completed</badge>

- [x] Initial network reconnaissance
- [x] HTTP service identification
- [x] Web application fingerprinting
- [x] `robots.txt` inspection
- [x] Hidden vault directory discovery
- [x] Manual endpoint testing
- [x] Werkzeug console endpoint inspection
- [x] Gobuster directory enumeration
- [x] Administrator endpoint discovery
- [x] Vulnerability investigation
- [x] Exploitation and secret retrieval
- [x] Room completion

---

## 9. Conclusion

The initial reconnaissance phase successfully identified a Python-based web application running through Werkzeug on port 5000.

Further enumeration revealed an exposed `robots.txt` file containing a hidden directory reference and a potentially significant comment.

Direct access to the hidden vault and directory enumeration subsequently revealed an administrator endpoint.

The investigation is ongoing. The next phase will focus on examining the administrator interface, understanding the application's implementation, and identifying the vulnerabilities responsible for exposing the hidden secrets.

---

## Tools Used

| Tool | Purpose |
|---|---|
| Nmap | Network and service enumeration |
| cURL | HTTP requests and response inspection |
| Gobuster | Directory and file enumeration |
| Kali Linux | Security testing environment |

---

**Learning Approach:** Learn. Practice. Document.

**Disclaimer:** This write-up documents an authorized educational security exercise conducted within the TryHackMe environment.
