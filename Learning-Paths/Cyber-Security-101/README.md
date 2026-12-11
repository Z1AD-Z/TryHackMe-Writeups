
# TryHackMe — Learning Paths

<p align="center">
  <img src="https://cdn.simpleicons.org/tryhackme/212C42" alt="TryHackMe" width="75"/>
</p>

<p align="center">
  <b>Structured Cybersecurity Learning & Practical Documentation</b><br/>
  Learning Paths • Hands-on Rooms • Technical Notes • Practical Skills • Lessons Learned
</p>

---

## Overview

This directory contains my structured documentation of **TryHackMe Learning Paths**.

Each learning path represents a collection of practical cybersecurity exercises designed to develop knowledge and technical skills in a specific area of information security.

This section of the repository serves as a central index for my learning journey across TryHackMe, covering foundational cybersecurity concepts, offensive security, defensive security, cloud security, AI security, and specialized technical disciplines.

Each learning path is organized separately, with dedicated documentation for its rooms, exercises, commands, methodologies, practical findings, and lessons learned.

**Documentation philosophy:**

- Understand the concepts before applying them.
- Practice through hands-on cybersecurity exercises.
- Document commands, methodologies, and findings.
- Record important lessons and technical references.
- Build a structured and continuously growing knowledge base.

---

## Learning Path Catalog

The following catalog is based on the official TryHackMe learning paths page, checked on December 11, 2026.

The paths are organized by their primary subject to make navigation easier.

**Documentation Status:**

| Status | Meaning |
|---|---|
| In Progress | Documentation has started |
| Documented | Documentation is available in this repository |
| Planned | Not documented yet |
| Legacy | Older version retained for reference |

---

# 1. Cybersecurity Foundations

Learning paths covering essential computing, networking, operating systems, and cybersecurity concepts.

| Learning Path | Level | Documentation Status |
|---|---|---|
| [Pre Security](https://tryhackme.com/path/outline/presecurity) | Easy | Planned |
| [Cyber Security 101](https://tryhackme.com/path/outline/cybersecurity101) | Easy | In Progress |

### Cyber Security 101

**Focus:** A broad introduction to offensive and defensive cybersecurity, including networking, Linux, Windows, Active Directory, cryptography, exploitation, web security, and defensive tools.

**Documentation:**

- [Linux Fundamentals Part 1](./Cyber-Security-101/Linux-Fundamentals/PART-01/README.md)
- [Linux Fundamentals Part 2](./Cyber-Security-101/Linux-Fundamentals/PART-02/README.md)

<sub>More rooms and technical write-ups will be added as the learning path progresses.</sub>

---

# 2. Offensive Security & Penetration Testing

Learning paths focused on identifying vulnerabilities, understanding attack techniques, and conducting authorized security assessments.

| Learning Path | Level | Documentation Status |
|---|---|---|
| [Jr Penetration Tester](https://tryhackme.com/path/outline/jrpenetrationtester) | Intermediate | Planned |
| [Offensive Pentesting](https://tryhackme.com/path/outline/pentesting) | Intermediate | Planned |
| [Red Teaming](https://tryhackme.com/path/outline/redteaming) | Hard | Planned |
| [Web Application Pentesting](https://tryhackme.com/path/outline/webapppentesting) | Intermediate | Planned |
| [Web Application Red Teaming](https://tryhackme.com/path/outline/webappredteaming) | Hard | Planned |
| [CompTIA Pentest+](https://tryhackme.com/path/outline/pentestplus) | Easy | Planned |

**Main areas of study:**

- Reconnaissance and enumeration.
- Vulnerability assessment.
- Web application security.
- Exploitation methodologies.
- Privilege escalation.
- Network penetration testing.
- Active Directory security.
- Red team operations.
- Penetration testing methodologies and reporting.

---

# 3. Defensive Security & Security Operations

Learning paths focused on security monitoring, incident response, threat detection, digital forensics, and defensive operations.

| Learning Path | Level | Documentation Status |
|---|---|---|
| [SOC Level 1](https://tryhackme.com/path/outline/soclevel1) | Easy | Planned |
| [SOC Level 2](https://tryhackme.com/path/outline/soclevel2) | Intermediate | Planned |
| [Windows Incident Response & Forensics](https://tryhackme.com/path/outline/windows-incident-response-forensic) | Hard | Planned |
| [Advanced Endpoint Investigations](https://tryhackme.com/path/outline/advancedendpointinvestigations) | Hard | Planned |
| [Security Engineer](https://tryhackme.com/path/outline/security-engineer-training) | Easy | Planned |

**Main areas of study:**

- Security Operations Center (SOC).
- Security monitoring and alert triage.
- SIEM and log analysis.
- Incident response.
- Digital forensics.
- Threat intelligence.
- Endpoint detection and investigation.
- Malware analysis.
- Threat hunting.
- Security engineering and hardening.

---

# 4. Cloud Security & DevSecOps

Learning paths focused on securing cloud infrastructure, development pipelines, and modern application environments.

| Learning Path | Level | Documentation Status |
|---|---|---|
| [Defending AWS](https://tryhackme.com/path/outline/defendingaws) | Easy | Planned |
| [Defending Azure](https://tryhackme.com/path/outline/azuresecurity) | Intermediate | Planned |
| [DevSecOps](https://tryhackme.com/path/outline/devsecops) | Intermediate | Planned |

**Main areas of study:**

- Cloud security architecture.
- Identity and access management.
- Cloud infrastructure hardening.
- AWS and Azure security.
- CI/CD pipeline security.
- Infrastructure as Code (IaC) security.
- Container security.
- Secure software development practices.

---

# 5. Artificial Intelligence & AI Security

Learning paths focused on understanding AI systems, identifying AI-related vulnerabilities, and securing intelligent applications and autonomous agents.

| Learning Path | Level | Documentation Status |
|---|---|---|
| [AI Security](https://tryhackme.com/path/outline/aisecurity) | Intermediate | Planned |
| [Agentic AI Security](https://tryhackme.com/path/outline/agentic-ai-security) | Intermediate | Planned |

**Main areas of study:**

- Large Language Models (LLMs).
- Prompt injection and jailbreaking.
- AI application vulnerabilities.
- AI data security.
- AI supply chain security.
- Agentic AI systems.
- Tool misuse and privilege abuse.
- AI security monitoring and defence.

---

# 6. Legacy Learning Paths

This section contains older learning path versions that TryHackMe currently identifies as Legacy.

They are retained for historical reference and to keep older documentation organized separately from current learning paths.

| Legacy Learning Path | Original Subject | Status |
|---|---|---|
| [Pre Security (Legacy)](https://tryhackme.com/path/outline/presecuritylegacy) | Computing and cybersecurity fundamentals | Legacy |
| [Jr Penetration Tester (Legacy)](https://tryhackme.com/path/outline/jrpenetrationtester-legacy) | Penetration testing | Legacy |
| [SOC Level 2 (Legacy)](https://tryhackme.com/path/outline/soclevel2-legacy) | Advanced SOC operations | Legacy |
| [Web Fundamentals (Legacy)](https://tryhackme.com/path/outline/web) | Web application fundamentals | Legacy |

**Note:** Legacy paths are kept separate from current learning paths to avoid confusing previous versions with updated training content.

---

## Repository Documentation Structure

Each learning path has its own dedicated directory.

Within each directory, the documentation is organized according to the structure and content of that specific path.

### Example

```text
Learning-Paths/
│
├── README.md
│
├── Cyber-Security-101/
│   ├── README.md
│   │
│   └── Linux-Fundamentals/
│       ├── PART-01/
│       │   └── README.md
│       │
│       └── PART-02/
│           └── README.md
│
├── Pre-Security/
│   └── README.md
│
├── Jr-Penetration-Tester/
│   └── README.md
│
├── SOC-Level-1/
│   └── README.md
│
├── SOC-Level-2/
│   └── README.md
│
└── ...
```

*The tree illustrates the intended organization. Additional directories will be created as documentation is added.*

---

## Documentation Methodology

Each learning path and its associated rooms will be documented using a consistent approach.

### 1. Learning Path Documentation

The main README of each learning path will contain:

- Path overview.
- Learning objectives.
- Topics and skills covered.
- Room index.
- Documentation progress.
- Relevant resources.

### 2. Individual Room Documentation

Individual room write-ups will contain relevant sections such as:

- Overview and objectives.
- Lab environment.
- Tools and technologies.
- Investigation methodology.
- Commands and technical explanations.
- Challenge questions and verified answers.
- Screenshots and evidence.
- Key findings.
- Lessons learned.
- References.

### 3. Technical Accuracy

Documentation aims to distinguish between theoretical explanations and practical lab results.

Commands, outputs, flags, and technical findings should reflect the actual exercises whenever possible.

Sensitive personal information, credentials, and unrelated private data should not be included in public write-ups.

---

## Learning Progress

This section provides an overview of the learning paths currently documented in the repository.

| Learning Path | Progress |
|---|---|
| Cyber Security 101 | Documentation in progress |
| Pre Security | Planned |
| Jr Penetration Tester | Planned |
| Offensive Pentesting | Planned |
| Red Teaming | Planned |
| SOC Level 1 | Planned |
| SOC Level 2 | Planned |
| Security Engineer | Planned |
| AI Security | Planned |
| Agentic AI Security | Planned |

Additional paths will be added to this progress table as documentation begins.

---

## Official Resources

- [TryHackMe — All Learning Paths](https://tryhackme.com/paths)
- [TryHackMe — Cyber Security 101](https://tryhackme.com/path/outline/cybersecurity101)
- [TryHackMe — Learning Roadmap](https://tryhackme.com/hacktivities?tab=paths)
- [TryHackMe — Certifications](https://tryhackme.com/certifications)

---

## Disclaimer

This repository is an independent cybersecurity learning and documentation project.

All TryHackMe names, learning paths, rooms, and associated trademarks belong to their respective owners.

This repository is not affiliated with, endorsed by, or officially associated with TryHackMe.

All exercises and practical activities are intended for educational purposes and should only be performed within authorized environments.

---

<p align="center">
  <b>Learn. Practice. Document.</b><br/>
  Building Knowledge Through Hands-on Cybersecurity Practice.
</p>
