 <div align="center">

<img src="https://cdn.simpleicons.org/tryhackme/212C42" alt="TryHackMe" width="90" />

# TryHackMe-Writeups

**Hands-on Cybersecurity Learning, Documented Room by Room**

Rooms • Walkthroughs • CTF Practice • Network Labs • Learning Paths • Enumeration • Methodologies • Lessons Learned

<sub>An independent learning repository documenting practical cybersecurity training and personal progress through TryHackMe.<br/>Not affiliated with or endorsed by TryHackMe.</sub>

<br/>

![TryHackMe](https://img.shields.io/badge/TryHackMe-Learning-212C42?style=flat-square&logo=tryhackme&logoColor=white)
![Cybersecurity](https://img.shields.io/badge/Cybersecurity-Learning-0A0A0A?style=flat-square)
![CTF](https://img.shields.io/badge/CTF-Capture%20The%20Flag-1c1c1c?style=flat-square)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Windows](https://img.shields.io/badge/Windows-0078D4?style=flat-square&logo=windows&logoColor=white)
![Networking](https://img.shields.io/badge/Networking-004080?style=flat-square)
![Markdown](https://img.shields.io/badge/Documentation-Markdown-informational?style=flat-square&logo=markdown&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)

</div>

## Table of Contents

1. [About](#about)
2. [Mission](#mission)
3. [Platform Overview](#platform-overview)
4. [Topics Covered](#topics-covered)
5. [Tools & Technologies](#tools--technologies)
6. [Repository Structure](#repository-structure)
7. [Room Documentation Methodology](#room-documentation-methodology)
8. [Room Writeup Template](#room-writeup-template)
9. [Learning Philosophy](#learning-philosophy)
10. [Documentation Standards](#documentation-standards)
11. [Learning Paths & Events](#learning-paths--events)
12. [Progress Tracking](#progress-tracking)
13. [Roadmap](#roadmap)
14. [Lessons Learned](#lessons-learned)
15. [Contributions](#contributions)
16. [Ethics & Responsible Use](#ethics--responsible-use)
17. [Maintainer](#maintainer)
18. [Disclaimer](#disclaimer)
19. [License](#license)

---

## About

**TryHackMe-Writeups** is a personal cybersecurity learning repository dedicated to documenting practical exercises, technical investigations, and hands-on learning experiences completed through the TryHackMe platform.

The repository serves as a structured knowledge base covering different cybersecurity domains, including networking, Linux, Windows, web security, Active Directory, digital forensics, penetration testing, and defensive security.

Rather than simply collecting answers, the objective is to document the reasoning and methodology behind each exercise:

- What was investigated and why.
- Which enumeration techniques were used.
- What vulnerabilities or misconfigurations were identified.
- How technical problems were analyzed and resolved.
- Which tools and commands were useful.
- What could be improved in future investigations.

Each writeup should provide a clear technical record of the learning process, supported by relevant evidence and explanations.

> The objective is not simply to complete rooms, but to understand the concepts, techniques, and methodologies behind them.

---

## Mission

> Learn systematically. Investigate carefully. Document accurately. Improve continuously.

The mission of this repository is to develop practical cybersecurity knowledge through structured experimentation and consistent documentation.

The main objectives are to:

- Strengthen networking, Linux, and Windows fundamentals.
- Develop systematic enumeration and reconnaissance techniques.
- Understand common vulnerabilities and exploitation methods.
- Improve Linux and Windows privilege escalation knowledge.
- Explore offensive and defensive security concepts.
- Develop practical incident investigation and forensic analysis skills.
- Build reusable technical references and methodologies.
- Maintain a documented record of continuous learning.

The repository will evolve alongside practical experience, with an emphasis on accuracy, transparency, and technical understanding.

---

## Platform Overview

TryHackMe provides practical cybersecurity training through interactive rooms, tasks, virtual machines, and structured learning content.

This repository organizes eligible learning material into three main room categories.

### Walkthrough Rooms

Rooms focused on learning specific cybersecurity concepts through explanations and guided practical exercises.

Examples of subjects covered:

- Linux and Windows fundamentals.
- Networking concepts.
- Web application security.
- Active Directory.
- Privilege escalation.
- Digital forensics.
- Cloud security.

### Challenge Rooms

Practical environments designed to test the application of previously acquired knowledge.

Topics can include:

- Capture The Flag (CTF).
- Web exploitation.
- Cryptography.
- Digital forensics.
- Reverse engineering.
- General security challenges.

### Network Rooms

Rooms focused on understanding network infrastructures and environments, including:

- Active Directory environments.
- Windows domains.
- Network administration.
- Enterprise network concepts.
- Authentication and access control.

The directory organization in this repository is a practical documentation structure, not a representation of every official TryHackMe category.

---

## Topics Covered

<details>
<summary><strong>Networking</strong></summary>

TCP/IP · OSI Model · IPv4 · IPv6 · Subnetting · Routing · Switching · VLANs · DNS · DHCP · HTTP/HTTPS · SMB · FTP · SSH · SMTP · LDAP · Kerberos · Network Enumeration · Network Analysis

</details>

<details>
<summary><strong>Linux</strong></summary>

Linux Fundamentals · File Systems · File Permissions · Users & Groups · Processes · Services · SUID / SGID · Sudo Misconfigurations · Cron Jobs · Linux Enumeration · Bash Scripting · SSH · Linux Privilege Escalation

</details>

<details>
<summary><strong>Windows</strong></summary>

Windows Fundamentals · Windows Administration · PowerShell · Users & Groups · NTFS Permissions · Windows Services · Registry · Scheduled Tasks · Windows Enumeration · Windows Privilege Escalation

</details>

<details>
<summary><strong>Active Directory</strong></summary>

Domain Fundamentals · LDAP · Kerberos · SMB · NTLM · Domain Enumeration · Users & Groups · Group Policy · Active Directory Misconfigurations · BloodHound · Kerberoasting · AS-REP Roasting · Pass-the-Hash · Lateral Movement

</details>

<details>
<summary><strong>Web Application Security</strong></summary>

HTTP Requests · Authentication · Authorization · Cookies & Sessions · HTTP Headers · Directory Traversal · File Inclusion · File Upload Vulnerabilities · Command Injection · SQL Injection · Cross-Site Scripting (XSS) · Server-Side Request Forgery (SSRF) · IDOR · API Security · Burp Suite

</details>

<details>
<summary><strong>Enumeration & Reconnaissance</strong></summary>

Nmap · RustScan · Service Enumeration · Port Scanning · DNS Enumeration · SMB Enumeration · Directory Discovery · Subdomain Enumeration · Technology Fingerprinting · Attack Surface Analysis · Information Gathering

</details>

<details>
<summary><strong>Privilege Escalation</strong></summary>

Linux Privilege Escalation · Windows Privilege Escalation · SUID / SGID · Sudo Misconfigurations · Capabilities · Cron Jobs · Weak File Permissions · Vulnerable Services · Credential Discovery · Scheduled Tasks

</details>

<details>
<summary><strong>Cryptography</strong></summary>

Hashing · Encoding · Encryption · Decryption · RSA · AES · Base64 · Password Cracking · Hash Identification · Cryptographic Weaknesses

</details>

<details>
<summary><strong>Digital Forensics & Incident Response</strong></summary>

Log Analysis · File Analysis · Metadata Analysis · PCAP Analysis · Wireshark · Windows Artifacts · Linux Artifacts · Timeline Reconstruction · Evidence Collection · Incident Investigation · Threat Analysis

</details>

<details>
<summary><strong>Reverse Engineering & Binary Analysis</strong></summary>

ELF & PE Formats · Static Analysis · Dynamic Analysis · Strings Analysis · GDB · Debugging · Binary Inspection · Basic Reverse Engineering · Buffer Overflow Concepts

</details>

<details>
<summary><strong>Cryptocurrency, OSINT & Miscellaneous Security</strong></summary>

Open-Source Intelligence · Username Discovery · Public Information Analysis · Steganography · File Carving · Data Recovery · Security Automation · Scripting

</details>

<details>
<summary><strong>Cloud & Defensive Security</strong></summary>

Cloud Fundamentals · Cloud Misconfigurations · Security Monitoring · Log Monitoring · SOC Fundamentals · Threat Detection · Security Operations · Incident Response

</details>

---

## Tools & Technologies

The tools below represent examples of technologies that may be encountered throughout the documented learning exercises.

| Category | Tools |
|---|---|
| **Network Reconnaissance** | Nmap, RustScan, Netcat |
| **Web Enumeration** | Gobuster, Feroxbuster, ffuf, Dirsearch |
| **Web Security** | Burp Suite, OWASP ZAP, Nikto |
| **Network Analysis** | Wireshark, tcpdump |
| **Exploitation** | Metasploit Framework, Netcat, Socat |
| **Linux Enumeration** | LinPEAS, pspy, Linux utilities |
| **Windows Enumeration** | WinPEAS, PowerShell, Windows utilities |
| **Active Directory** | BloodHound, Impacket, ldapsearch |
| **Password Analysis** | John the Ripper, Hashcat, Hydra |
| **Forensics** | Autopsy, Volatility, binwalk |
| **Development & Scripting** | Python, Bash, PowerShell |

Tools will be documented according to their actual use in individual exercises. Their inclusion does not imply mastery.

---

## Repository Structure

```text
TryHackMe-Writeups/
│
├── Assets/                                  # General supporting assets (currently empty)
│
├── Events/
│   └── Advent-of-Cyber/
│       │
│       ├── 2026/
│       │   ├── README.md                    # Event overview + Days 01–03 summaries
│       │   ├── DAILY-FOLDERS.md
│       │   ├── DAY-WRITEUP-TEMPLATE.md
│       │   │
│       │   ├── assets/
│       │   │   └── alone127.0.0.1.png
│       │   │
│       │   ├── DAY-04/
│       │   │   ├── README.md
│       │   │   └── screenshots/
│       │   │       ├── pic1.png
│       │   │       ├── pic2.png
│       │   │       └── ...
│       │   │
│       │   ├── DAY-05/
│       │   │   ├── README.md
│       │   │   └── screenshots/
│       │   │       ├── DAY05.png
│       │   │       ├── p1.png
│       │   │       └── ...
│       │   │
│       │   ├── DAY-06/
│       │   │   ├── README.md
│       │   │   └── screenshots/
│       │   │       ├── pc1.png
│       │   │       └── ...
│       │   │
│       │   ├── DAY-07/
│       │   │   ├── README.md
│       │   │   └── screenshots/
│       │   │       ├── pc1.png
│       │   │       └── ...
│       │   │
│       │   ├── DAY-08/
│       │   │   ├── README.md
│       │   │   └── screenshots/
│       │   │       ├── p.png
│       │   │       ├── pc2.png
│       │   │       └── ...
│       │   │
│       │   ├── DAY-09/
│       │   │   ├── README.md
│       │   │   └── screenshots/
│       │   │       ├── pc1.png
│       │   │       └── ...
│       │   │
│       │   ├── DAY-10/
│       │   │   ├── README.md
│       │   │   └── screenshots/
│       │   │       ├── pc1.png
│       │   │       └── ...
│       │   │
│       │   └── DAY-11/
│       │       ├── README.md
│       │       └── screenshots/
│       │           ├── pc1.png
│       │           └── ...
│       │
│       └── 2027/
│           └── .gitkeep
│
├── Learning-Paths/
│   │
│   └── Cyber-Security-101/
│       ├── README.md
│       │
│       └── Linux-Fundamentales/
│           ├── Linux-Fundamentals-Pt1/
│           │   └── README.md
│           │
│           └── Linux-Fundamentals-Pt2/
│               └── README.md
│
├── Resources/
│   ├── .gitkeep
│   │
│   ├── Cheatsheets/
│   │   └── .gitkeep
│   │
│   ├── Enumeration/
│   │   └── .gitkeep
│   │
│   ├── Methodologies/
│   │   └── .gitkeep
│   │
│   └── Report-Templates/
│       ├── .gitkeep
│       └── Room-Writeup-Template.md
│
├── Rooms/
│   ├── .gitkeep
│   │
│   ├── Challenges/
│   │   ├── .gitkeep
│   │   ├── Crypto/
│   │   │   └── .gitkeep
│   │   ├── CTF/
│   │   │   └── .gitkeep
│   │   ├── Forensics/
│   │   │   └── .gitkeep
│   │   ├── Misc/
│   │   │   └── .gitkeep
│   │   ├── Reversing/
│   │   │   └── .gitkeep
│   │   └── Web/
│   │       └── .gitkeep
│   │
│   ├── Network-Rooms/
│   │   ├── .gitkeep
│   │   ├── Active-Directory/
│   │   │   └── .gitkeep
│   │   ├── Networking/
│   │   │   └── .gitkeep
│   │   └── Windows/
│   │       └── .gitkeep
│   │
│   └── Walkthroughs/
│       ├── Active-Directory/
│       │   └── .gitkeep
│       ├── Cloud/
│       │   └── .gitkeep
│       ├── DFIR/
│       │   └── .gitkeep
│       ├── Linux/
│       │   └── .gitkeep
│       ├── Misc/
│       │   └── .gitkeep
│       ├── Networking/
│       │   └── .gitkeep
│       ├── Privilege-Escalation/
│       │   └── .gitkeep
│       ├── Web/
│       │   └── .gitkeep
│       └── Windows/
│           └── .gitkeep
│
├── Scripts/
│   └── .gitkeep
│
├── .gitignore
├── LICENSE
└── README.md
```

### Directory Organization

| Directory | Purpose |
|---|---|
| `Events/Advent-of-Cyber/` | Annual cybersecurity event documentation |
| `Events/Advent-of-Cyber/2026/README.md` | Event overview and combined Days 01–03 summaries |
| `Events/Advent-of-Cyber/2026/DAY-XX/` | Individual daily documentation from Day 04 onwards |
| `Learning-Paths/` | Structured documentation of TryHackMe learning paths |
| `Rooms/Walkthroughs/` | Guided room exercises organized by technical domain |
| `Rooms/Challenges/` | CTF and practical challenge documentation |
| `Rooms/Network-Rooms/` | Network infrastructure and environment exercises |
| `Resources/Cheatsheets/` | Reusable technical reference sheets |
| `Resources/Enumeration/` | Enumeration commands, checklists, and references |
| `Resources/Methodologies/` | General investigation and security methodologies |
| `Resources/Report-Templates/` | Reusable documentation templates |
| `Scripts/` | Reusable cybersecurity scripts and automation utilities |
| `Assets/` | General supporting visual assets |
| `Events/Advent-of-Cyber/2026/assets/` | Supporting images for Advent of Cyber documentation |

---

## Room Documentation Methodology

Each room writeup should follow a consistent workflow to ensure clarity, reproducibility, and technical accuracy.

```text
Room Overview
     |
     v
Learning Objectives
     |
     v
Environment & Scope
     |
     v
Reconnaissance
     |
     v
Enumeration
     |
     v
Technical Analysis
     |
     v
Exploitation / Investigation
     |
     v
Validation & Evidence
     |
     v
Key Findings
     |
     v
Lessons Learned
     |
     v
Documentation
```

| Stage | Documentation |
|---|---|
| **Room Overview** | Room name, category, difficulty, and relevant information |
| **Learning Objectives** | Concepts and technical skills being studied |
| **Environment & Scope** | Lab environment, target information, and authorized scope |
| **Reconnaissance** | Initial observations and information gathering |
| **Enumeration** | Ports, services, users, technologies, and exposed attack surfaces |
| **Technical Analysis** | Investigation of vulnerabilities, configurations, and relevant evidence |
| **Exploitation / Investigation** | The technical procedure used in the authorized lab |
| **Validation & Evidence** | Results, command output, and relevant screenshots |
| **Key Findings** | Important technical discoveries and conclusions |
| **Lessons Learned** | New concepts, mistakes, and possible improvements |

The workflow is adapted to each room. Not every exercise requires exploitation, privilege escalation, or every listed stage.

---

## Room Writeup Template

A reusable template is maintained at:

`Resources/Report-Templates/Room-Writeup-Template.md`

The following outline provides the recommended documentation format:

```markdown
# Room Name

## Overview

## Room Information

- Platform: TryHackMe
- Category:
- Difficulty:
- Room Status:
- Date Completed:

## Learning Objectives

## Environment & Scope

## Reconnaissance

## Enumeration

### Network Enumeration

### Service Enumeration

### Web Enumeration

### Other Findings

## Technical Analysis

## Exploitation / Investigation

## Evidence & Findings

## Key Takeaways

## Lessons Learned

## Tools Used

## References
```

Sections should be adapted to the room instead of being filled with irrelevant information.

For public documentation, only include eligible retired content and never reproduce protected certification or examination material.

---

## Learning Philosophy

The quality of the learning process matters more than the number of completed rooms.

- Understand commands before executing them.
- Never blindly copy commands or exploitation techniques.
- Investigate unfamiliar services and technologies.
- Document failed attempts and explain why they failed.
- Use evidence to support technical conclusions.
- Develop repeatable enumeration methodologies.
- Understand the underlying vulnerability rather than memorizing its exploitation.
- Review previous writeups to identify better approaches.
- Keep documentation accurate and technically reproducible.

> A completed room represents an exercise. Understanding the methodology represents actual progress.

---

## Documentation Standards

To maintain consistency throughout the repository, the following standards should be respected.

### Naming Conventions

- Use descriptive folder names.
- Use consistent capitalization for Markdown files.
- Use hyphens to separate words in directory and file names.
- Keep screenshots numbered and logically ordered.
- Give scripts descriptive filenames.


### Technical Accuracy

- Include commands in formatted code blocks.
- Explain important command arguments.
- Distinguish verified findings from assumptions.
- Avoid documenting tools or commands that were not actually used.
- Reference external documentation when necessary.
- Do not include passwords, private credentials, personal information, or confidential data.

---

## Learning Paths & Events

The repository includes dedicated areas for broader learning activities.

### Learning Paths

`Learning-Paths/` is intended for organized notes and progress records associated with TryHackMe learning paths.

Documentation may include:

- Learning objectives.
- Module summaries.
- Important technical concepts.
- Practical exercises.
- Additional references.
- Areas requiring further study.

### Advent of Cyber Documentation Convention

The 2026 event follows two documentation formats:

- **Days 01–03:** Documented together in the main `2026/README.md`, without individual folders or screenshots.
- **Day 04 onwards:** Each challenge has a dedicated directory containing a `README.md` explaining the objectives, methodology, findings, and lessons learned, alongside a `screenshots/` directory containing supporting evidence.

Room-specific screenshots and supporting assets remain inside their respective directories.

**Note:** `.gitkeep` files preserve otherwise empty directories in Git. They can be removed once actual documentation or resources are added.

## Progress Tracking

Progress should reflect actual learning and documented work rather than estimated achievements.

The repository will gradually record:

- Completed and eligible rooms.
- Documented technical concepts.
- Learning path progress.
- New tools and methodologies explored.
- Areas requiring additional practice.

No completion statistics or proficiency claims should be added unless they can be verified.

---

## Roadmap

The following roadmap represents potential learning objectives for the repository. It does not indicate that the listed topics have already been completed.

**Phase 1 — Foundations**

- [ ] Linux fundamentals
- [ ] Windows fundamentals
- [ ] Networking fundamentals
- [ ] Basic reconnaissance and enumeration
- [ ] Basic web application security

**Phase 2 — Intermediate Security**

- [ ] Linux privilege escalation
- [ ] Windows privilege escalation
- [ ] Web application vulnerabilities
- [ ] Active Directory fundamentals
- [ ] Network enumeration and analysis
- [ ] Cryptography fundamentals

**Phase 3 — Advanced Security**

- [ ] Advanced Active Directory concepts
- [ ] Advanced web exploitation
- [ ] Digital forensics and incident response
- [ ] Reverse engineering fundamentals
- [ ] Advanced privilege escalation
- [ ] Cloud security concepts

**Phase 4 — Practical Development**

- [ ] Complete relevant advanced learning paths
- [ ] Improve technical investigation methodologies
- [ ] Develop reusable enumeration scripts
- [ ] Build structured security references
- [ ] Produce detailed, evidence-based technical reports
- [ ] Strengthen independent problem-solving abilities

---

## Lessons Learned

Beyond individual exercises, this repository aims to capture broader technical lessons.

Examples include:

- Enumeration techniques that revealed unexpected attack surfaces.
- Incorrect assumptions and how they were corrected.
- Misconfigurations and their security implications.
- Differences between Linux and Windows environments.
- Common authentication and authorization weaknesses.
- Tool limitations and alternative approaches.
- Investigation techniques that improved technical understanding.
- Concepts that required additional research or repeated practice.

The objective is to turn individual exercises into reusable knowledge.

---

## Contributions

This repository primarily serves as a personal technical learning record.

Suggestions, corrections, and improvements are welcome, provided they respect the platform's content restrictions.

Potential contributions include:

- Correcting technical inaccuracies.
- Improving explanations and documentation.
- Suggesting relevant external references.
- Improving reusable scripts.
- Enhancing documentation structure.
- Identifying better general-purpose methodologies.

### Contribution Workflow

```text
Practice in an Authorized Lab
          |
          v
     Analyze Findings
          |
          v
      Document
          |
          v
       Review
          |
          v
      Improve
          |
          v
     Commit Changes
          |
          v
     Share Knowledge
```

Do not submit active-room answers, flags, walkthroughs, or restricted certification content.

---

## Ethics & Responsible Use

All techniques, tools, scripts, and methodologies documented in this repository are intended for educational purposes and authorized security testing.

### Authorized Environments

Practical security testing must remain limited to:

- TryHackMe lab environments specifically assigned to the user.
- Personal cybersecurity laboratories.
- Authorized CTF environments.
- Systems for which explicit, current authorization has been granted.

Unauthorized testing against systems outside these environments is not supported or encouraged.

### TryHackMe Content Publication

Public documentation must respect the current TryHackMe Acceptable Use Policy.

In particular:

- Do not publicly publish flags, answers, solutions, room-specific exploit code, or step-by-step walkthroughs for active content.
- Public writeups may be published for content designated as retired, subject to TryHackMe's writeup guidance.
- Do not publish, reproduce, or distribute certification or examination content at any time.
- Respect third-party intellectual property and content restrictions.
- Verify the publication status of a room before uploading its writeup.

Official policy:

https://tryhackme.com/legal/acceptable-use-policy

The repository is intended to document legitimate learning, not to bypass platform rules or facilitate unauthorized activities.

---

## Maintainer

| Username | GitHub | Focus |
|---|---|---|
| Z1AD-Z | [GitHub Profile](https://github.com/Z1AD-Z) | Networking, Systems Administration & Cybersecurity |

---

## Disclaimer

This is an independent educational repository and is not affiliated with, sponsored by, or endorsed by TryHackMe.

TryHackMe is a trademark of its respective owner. All platform names, trademarks, and third-party tools remain the property of their respective owners.

The documentation represents personal learning notes and technical observations. It is provided without guarantees of completeness, accuracy, or suitability for any particular purpose.

The MIT License in this repository applies to original contributions to the extent that the author owns the relevant rights. It does not grant permission to redistribute TryHackMe materials, trademarks, or third-party copyrighted content.

---

## License

This repository includes the MIT License.

Original code and documentation authored for this repository may be used, modified, and distributed under the terms of the MIT License, subject to its conditions.

Third-party materials remain subject to their respective licenses, copyright, and usage terms.

See the [LICENSE](LICENSE) file for details.

---

<div align="center">

> Learn by doing. Understand by investigating. Improve by documenting.

<br/>

<sub>Built through continuous learning, practical experimentation, and technical curiosity.</sub>

<br/>

**Z1AD-Z | TryHackMe-Writeups**

</div>