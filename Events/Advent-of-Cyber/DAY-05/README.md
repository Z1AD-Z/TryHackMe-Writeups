![TryHackMe Advent of Cyber 2026 — Day 05](screenshots/DAY05.png)

# Day 5 — OSINT: Open Source Intelligence

## Overview

| Field | Details |
|---|---|
| **Event** | TryHackMe Advent of Cyber 2026 |
| **Day** | 05 |
| **Challenge** | OSINT: Open Source Intelligence |
| **Category** | Reconnaissance / OSINT |
| **Platform** | TryHackMe |
| **Status** | Completed |

### Introduction

In Day 5 of Advent of Cyber 2026, the investigation focuses on how attackers use publicly available information to learn about their targets before launching an attack.

Following the suspicious phishing emails received by the residents of Wareville, McSkidy investigates the information that may have been exposed through the town's online presence.

The challenge demonstrates how ordinary online content, website configuration files, document metadata, and reused usernames can be combined to build a detailed profile of an individual.

The central concept is **Open Source Intelligence (OSINT)**: collecting and analysing information from publicly accessible sources without directly accessing private systems.

## Learning Objectives

- Understand what OSINT is and why attackers use it.
- Identify website paths that are not directly linked through `robots.txt`.
- Extract information hidden in document metadata.
- Investigate usernames to identify their associated individuals.
- Understand how publicly available information can facilitate targeted phishing attacks.

## Lab Environment

The investigation uses the following environment:

| Component | Description |
|---|---|
| **TryHackMe Lab Machine** | Hosts the Wareville Gazette website (`10.65.186.207`) |
| **AttackBox / Kali VPN** | Provides the browser and tools used during the investigation (`10.65.148.52`) |
| **Firefox** | Used to explore the website and access public resources |
| **ExifTool** | Used to extract metadata from the PDF report |

**Target website:**

```text
http://MACHINE_IP
```

For example, in this lab, the IP address provided by TryHackMe was 10.65.186.207.

![Connecting to the TryHackMe VPN](screenshots/p1.png)

*Figure 1 — Establishing the VPN connection to access the TryHackMe lab environment.*

![Verifying connectivity to the lab environment](screenshots/p2.png)

*Figure 2 — Verifying network connectivity between the attacking machine and the target environment.*

## Investigation Methodology

The investigation follows four main stages, using information exposed by the Wareville Gazette.

### 1. Website Reconnaissance

The first step is to explore the public-facing Wareville Gazette website.

After starting the Lab Machine and AttackBox, open Firefox and navigate to:

```text
http://MACHINE_IP
```

Browse the website and access the **Our Team** (`/staff.html`) page.

This page provides publicly available information about the newspaper's staff, including:

- Employee names
- Professional roles
- Work email addresses
- Email address format (`firstname.lastname@gazette.thm`)

**Security observation:**

A public staff directory can help an attacker identify employees and understand an organization's email naming convention. This information can then be used to create more convincing phishing messages.

![Wareville Gazette front page](screenshots/p3.png)

*Figure 3 — Exploring the public-facing Wareville Gazette homepage.*

### 2. Discovering Unlinked Pages with robots.txt

After examining the public website, the next step is to investigate whether it exposes paths that are not directly linked from its pages.

Most websites use a file named `robots.txt` to provide instructions to search engine crawlers.

Access the file through the browser:

```text
http://MACHINE_IP/robots.txt
```

Inspect its contents and identify the path specified by the `Disallow:` directive (`/archive/`).

Then navigate to that path by appending it to the target website's address:

```text
http://MACHINE_IP/archive/
```

**Important security concept:**

`robots.txt` is publicly accessible. Its `Disallow` directives are recommendations for search engine crawlers, not access-control mechanisms. They do not prevent visitors from accessing the listed paths.

**Investigation result:**

- Discovered file: `robots.txt`
- Disallowed path: `/archive/`
- Page discovered: `Contributor Archive` (`http://MACHINE_IP/archive/`)

![robots.txt investigation](screenshots/p4.png)

*Figure 4 — Inspecting `robots.txt` and discovering the disallowed `/archive/` path.*

![Contributor Archive unlinked page](screenshots/p5.png)

*Figure 5 — Accessing the unlinked Contributor Archive page.*

![Filed documents on the archive page](screenshots/p6.png)

*Figure 6 — Locating the Annual Report 2025 PDF under Filed documents.*

### 3. PDF Metadata Analysis with ExifTool

The previously discovered page contains an annual report published by the Wareville Gazette (`Annual Report 2025 (PDF)`).

Download the PDF report to the AttackBox.

Firefox typically saves downloaded files in:

```text
~/Downloads
```

Open the AttackBox terminal and run:

```bash
exiftool Downloads/WarevilleGazetteAnnualReport2025.pdf
```

ExifTool extracts metadata associated with the document, including information that may not be visible when reading the PDF normally.

Relevant metadata fields extracted:

| Metadata field | Value / Information |
|---|---|
| **File Name** | `WarevilleGazetteAnnualReport2025.pdf` |
| **File Type** | `PDF` (`application/pdf`) |
| **Create Date** | `2025:11:14 09:42:17+00:00` |
| **Creator** | `Microsoft Word` |
| **Producer** | `Microsoft Word` |
| **Title** | `The Wareville Gazette - Annual Report 2025` |
| **Subject** | `Circulation and readership review` |
| **Author** | `jfrostwood` |

**Investigation result:**

The `Author` field is particularly important because it contains the username associated with the person who created the report.

- Document: `WarevilleGazetteAnnualReport2025.pdf`
- Metadata tool: `exiftool`
- Author / username: `jfrostwood`

![PDF metadata extraction](screenshots/p7.jpg)

*Figure 7 — Extracting PDF metadata using ExifTool and identifying the `jfrostwood` author username.*

### 4. Username Enumeration and Identity Discovery

After identifying the username stored in the PDF metadata (`jfrostwood`), the investigation moves to connecting that username with a real person.

The challenge demonstrates an important OSINT principle: people frequently reuse the same username across different online platforms and services.

Return to the Wareville Gazette website (`/staff.html` and `/archive/`) and search for the discovered username.

Identify the associated staff member and examine the publicly available information, including:

- **Full name:** Jamie Frostwood
- **Professional position:** Features Editor
- **Work email:** `jamie.frostwood@gazette.thm`
- **Personal biography & handle details:** Listed on the Contributor Archive page alongside their byline handle (`jfrostwood`)

Tools such as **Sherlock** and **WhatsMyName** can also automate username searches across multiple platforms.

**Investigation result:**

- Discovered username: `jfrostwood`
- Associated staff member: `Jamie Frostwood`
- Professional role: `Features Editor`

![Staff directory and username correlation](screenshots/p8.jpg)

*Figure 8 — Correlating the `jfrostwood` username with the Gazette staff directory.*

## Challenge Questions & Answers

| Question | Answer |
|---|---|
| What is the name of the file that tells search engines which pages to skip? | `robots.txt` |
| Which username is stored in the report's metadata? | `jfrostwood` |
| Which member of Gazette staff does that username belong to? | `Jamie Frostwood` |

![Verifying robots.txt and metadata username answers](screenshots/p9.png)

*Figure 9 — Confirming the `robots.txt` and `jfrostwood` challenge answers on TryHackMe.*

![Verifying the staff member identity answer](screenshots/p10.png)

*Figure 10 — Confirming Jamie Frostwood as the staff member associated with `jfrostwood`.*

## Key Findings

The investigation demonstrates how several publicly available sources can be combined to construct a detailed profile of an individual.

| Information source | Potential information exposed |
|---|---|
| Public staff directory | Names, job titles, email addresses (`jamie.frostwood@gazette.thm`) |
| `robots.txt` | Paths that website owners ask crawlers not to index (`/archive/`) |
| PDF metadata | Document author (`jfrostwood`) and creation details |
| Reused usernames | Connections between online accounts and internal handles |
| Public biography | Personal and professional information |

Individually, these details may appear harmless. However, when correlated, they can provide an attacker with enough context to prepare highly personalised phishing messages.

## Security Lessons & Takeaways

**1. Public information can create security risks.**

Information published online can be collected and analysed by anyone, including potential attackers.

**2. robots.txt is not a security mechanism.**

Sensitive pages must be protected through proper authentication and access controls rather than relying on crawler instructions.

**3. Document metadata can expose information.**

Before publishing documents, organisations should inspect and remove unnecessary metadata that could reveal usernames, author details, or internal information.

**4. Username reuse makes correlation easier.**

Using the same username across multiple platforms can make it easier to connect different accounts to the same individual.

**5. OSINT can support targeted phishing.**

The more an attacker knows about a target, the easier it becomes to create convincing messages that appear legitimate.

## Conclusion

Day 5 highlights an important stage of the attack lifecycle: reconnaissance.

The investigation shows that attackers do not always need to exploit a technical vulnerability or compromise an account to obtain useful information. Sometimes, the information they need is already publicly available.

Understanding OSINT helps security professionals recognise information exposure, assess their digital footprint, and reduce the amount of information that could be misused.

**Learn. Practice. Document.**

---

## References

- [TryHackMe — Advent of Cyber 2026](https://tryhackme.com/adventofcyber26)
- [TryHackMe — OSINT: OhSINT](https://tryhackme.com/room/ohsint)
- [ExifTool — Official Website](https://exiftool.org/)
- [Sherlock — GitHub Repository](https://github.com/sherlock-project/sherlock)
- [WhatsMyName — GitHub Repository](https://github.com/WebBreacher/WhatsMyName)

## Repository

[View all Advent of Cyber 2026 write-ups](../README.md)