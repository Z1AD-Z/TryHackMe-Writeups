# Day 13 — The Town Goes Dark

<p align="center">
  <img src="screenshots/p7.png" alt="Advent of Cyber Day 13 Completion Screen" width="700"/>
</p>

> **Event:** TryHackMe Advent of Cyber 2026
> **Room:** The Town Goes Dark
> **Category:** Defensive Security / SOC
> **Focus:** SOC Operations, SIEM, Log Analysis, Alert Triage
> **Status:** Completed

---

## 1. Overview

Day 13 introduces the fundamentals of a **Security Operations Centre (SOC)** and the role of **Security Information and Event Management (SIEM)** systems in monitoring and investigating suspicious activity.

In this challenge, McSkidy investigates a blackout affecting Wareville. While several important systems stop reporting, the Security Operations Centre remains operational.

Using Wareville Watch, I explored how security records from different devices and network sources are collected, analyzed, and transformed into alerts that require investigation.

The investigation demonstrates an important principle of defensive security: an alert is not automatically an incident. Analysts must examine the available evidence, understand the surrounding context, and make decisions based on what the records actually prove.

### Learning Objectives

By completing this room, I learned how to:

- Explain the responsibilities of a Security Operations Centre.
- Understand how a SIEM collects and analyzes security logs.
- Identify host-based and network-based log sources.
- Distinguish between events, logs, alerts, and incidents.
- Identify source and destination fields in network records.
- Evaluate alerts using supporting evidence and context.
- Determine when suspicious activity should be escalated.
- Prepare a clear incident hand-off for another analyst.

---

## 2. Understanding Network Records

A network connects devices and allows them to exchange information.

When one device communicates with another, the connection record contains information that helps an analyst understand what happened.

### Important Fields

| Field | Description |
|---|---|
| Time | When the activity occurred. |
| Source | The device or system that initiated the activity. |
| Destination | The device or system the activity was directed toward. |
| Action | The decision made by the security control, such as a firewall. |

### Example Network Record

```yaml
Time:         08:02
Source:       SCHOOL-LAPTOP-03
Destination:  school.wareville.local
Action:       Allowed
```

This record indicates that the school laptop connected to the school website at 08:02.

The connection was allowed by the firewall.

A firewall evaluates network traffic against configured security rules. Depending on those rules, a connection can be:

- **Allowed:** The connection is permitted.
- **Blocked:** The connection is denied.

Understanding normal network activity helps analysts recognize unusual connections during an investigation.

<p align="center">
  <img src="screenshots/p1.png" alt="Wareville Watch Overview and Network Connection Record" width="700"/>
</p>

<p align="center">
  <img src="screenshots/p2.png" alt="Checkpoint 1 Normal Event Analysis and Wareville Network Status" width="700"/>
</p>

---

## 3. How a SIEM Works

A **Security Information and Event Management (SIEM)** system provides a centralized platform for collecting, storing, correlating, and analyzing security information from across an environment.

Without centralized monitoring, analysts would need to inspect individual devices and network systems separately.

A SIEM brings these records together so that suspicious activity can be detected more efficiently.

### 3.1 Understanding Events and Logs

Two fundamental concepts are important when working with security monitoring systems.

**Event:** A single activity or occurrence on a device or network.

Examples include:

- A user signing in.
- A file being accessed.
- A network connection being established.

**Log:** A stored record containing information about one or more events.

Logs provide the information analysts use to investigate what happened.

### 3.2 Types of Log Sources

Security logs generally come from two broad categories.

#### Host Sources

Host sources are individual devices and systems that record their own activity.

Examples:

- Laptops.
- Workstations.
- Servers.
- Grid controllers.

For example, `SCHOOL-LAPTOP-03` may record a user sign-in, while `BANK-SERVER-01` may record access to a sensitive file.

#### Network Sources

Network sources monitor or manage communication between devices.

Examples:

- Firewalls.
- Proxy servers.
- DNS servers.
- Network security devices.

For example, `TOWN-DNS-01` can record domain lookups, while a firewall can record allowed and blocked connections.

### Host vs Network Logs

| Host Logs | Network Logs |
|---|---|
| Record activity on individual systems. | Record network communication and traffic-related activity. |
| Include logins and file access. | Include DNS queries and connection decisions. |
| Help investigate what happened on a machine. | Help investigate communication between systems. |

Using both types provides a more complete picture of an incident.

### 3.3 Log Collection and Ingestion

A SIEM receives records from multiple sources through agents, forwarders, or other log-collection mechanisms.

The process of bringing these records into the centralized platform is called **log collection** or **log ingestion**.

The SIEM can then store and normalize the records into a common format, making them easier to search, compare, and analyze.

### 3.4 Correlation and Detection Rules

After collecting the logs, a SIEM can correlate related records and evaluate them against detection rules.

A detection rule describes a pattern or activity that may require attention.

Examples include:

- Repeated failed login attempts.
- Access to sensitive systems.
- Connections to unexpected destinations.
- Unusual activity involving critical infrastructure.

When activity matches a detection rule, the SIEM generates an **alert** for an analyst to review.

### SIEM Workflow

```text
Devices and Network Sources
             |
             v
       Log Collection
             |
             v
      Centralized SIEM
             |
             v
   Correlation and Analysis
             |
             v
      Detection Rules
             |
             v
         Alert
             |
             v
     Analyst Investigation
             |
             v
     Incident or Closed Case
```

<p align="center">
  <img src="screenshots/p3.png" alt="Host and Network Sources Feeding Log Collection and SIEM Detection Rules" width="700"/>
</p>

---

## 4. From Events to Alerts

Security monitoring involves several stages, and understanding the difference between them is essential.

| Term | Definition |
|---|---|
| Event | Something that happened on a device or network. |
| Log | A stored record of activity. |
| Alert | A notification generated when activity matches a detection rule. |
| Incident | A confirmed security problem that requires investigation and response. |

### Understanding the Relationship

An event can be recorded in a log.

A detection rule can identify suspicious activity within one or more logs and generate an alert.

An analyst then investigates the alert and decides whether it represents a genuine security incident.

**An alert is a question, not a verdict.**

The presence of an alert does not automatically prove malicious activity.

<p align="center">
  <img src="screenshots/p4.png" alt="Progression from Event to Alert via Detection Rule and to Incident via Analyst Judgement" width="700"/>
</p>

---

## 5. Alert Triage: Expected vs Suspicious Activity

The first alert investigated by McSkidy concerned access to the SOC generator.

### Alert Information

```yaml
Time:         08:05
Source:       MCSKIDY-SOC
Destination:  HOUSE-GENERATOR
Alert:        Generator controller accessed
```

Initially, the alert appeared suspicious.

However, an analyst should not make a decision based only on the alert title.

McSkidy checked the maintenance schedule and found:

```text
Daily generator status check: 08:05
```

The timestamp and activity matched the planned maintenance operation.

### Investigation Result

The activity was expected because it corresponded to the scheduled generator status check.

This demonstrates the importance of contextual analysis.

An alert can be validly generated by a detection rule while still representing legitimate activity.

### Important Lesson

Before escalating an alert, an analyst should consider:

- The time of the activity.
- The source and destination.
- Whether the activity was authorized.
- Maintenance schedules and operational context.
- Supporting records from other systems.

Closing an alert with a documented reason is a legitimate investigation outcome.

---

## 6. Investigating the Grid Controller

The next alert was more serious because it concerned the Grid Training Centre and its controller.

### Initial Alert

```yaml
Alert:  Grid controller heartbeat lost
Asset:  GRID-TRAIN-01
Raised: 08:15
```

A **heartbeat** is a regular signal sent by a device or system to indicate that it is operational and reachable.

When the monitoring system stops receiving this signal, it may generate an alert indicating that the device is no longer responding.

However, the missing heartbeat alone does not explain why the controller stopped responding.

### 6.1 Analyzing the Timeline

The investigation provided the following records:

| Time | Source | Destination | Result |
|---|---|---|---|
| 08:11 | `GRID-TRAIN-01` | `updates.wareville.local` | Allowed |
| 08:12 | `TBFC-LAPTOP-07` | `GRID-TRAIN-01` | Test account sign-in |
| 08:13 | `GRID-TRAIN-01` | `10.10.24.19` | Allowed — three connections |
| 08:14 | `GRID-TRAIN-01` | `soc.wareville.local` | Controller stopped sending its heartbeat |

The approved destinations for the grid controller were:

```yaml
updates.wareville.local
soc.wareville.local
```

### 6.2 Identifying the Unusual Activity

The first connection was directed toward an approved update server.

The test account sign-in provided additional context, but it did not independently prove malicious activity.

The next connection was more concerning.

At 08:13, the grid controller communicated with:

```text
10.10.24.19
```

This IP address was not included in the approved destination list.

The connection was also repeated three times.

One minute later, the controller stopped sending its heartbeat.

### 6.3 Evidence Analysis

The investigation revealed two important observations:

1. The grid controller established repeated connections to an unapproved destination.
2. Its heartbeat stopped shortly afterwards.

The timing between these events made the activity suspicious and justified further investigation.

However, the available evidence did not establish who initiated the activity, why the connection occurred, or whether it directly caused the controller to stop responding.

### Important Lesson

A good security analyst distinguishes between:

- What the evidence demonstrates.
- What the evidence suggests.
- What remains unknown.

Suspicious activity should not automatically be described as a confirmed attack.

<p align="center">
  <img src="screenshots/p5.png" alt="Grid Controller Timeline from 08:11 to 08:14 and Escalation Decision" width="700"/>
</p>

---

## 7. Escalation and Incident Hand-off

Once suspicious activity has been identified, the analyst must decide what should happen next.

Possible actions include:

- Closing the alert when the activity is explained and expected.
- Declaring a confirmed incident when sufficient evidence supports that conclusion.
- Escalating the alert when further investigation is necessary.

In the grid controller investigation, the available evidence justified escalation.

### 7.1 Why Escalation Matters

The investigation identified an unusual network destination and a subsequent loss of heartbeat.

However, several important questions remained unanswered:

- Who initiated the connection?
- How did the connection reach the controller?
- What information or traffic was exchanged?
- Were other systems affected?
- Was the unusual activity directly responsible for the controller becoming unavailable?

Escalation allows another analyst or investigation team to continue examining these questions.

### 7.2 Writing a Hand-off

A **hand-off** is a short investigation summary that allows another analyst to continue working on a case without repeating the initial investigation.

A useful hand-off should include:

| Element | Description |
|---|---|
| Affected asset | The system involved in the investigation. |
| Observation | The relevant activity found in the records. |
| Next action | What the next analyst should do. |

### Example Hand-off Structure

```text
Affected Asset:
[System or device identifier]

Observation:
[Describe the relevant activity and supporting evidence]

Next Action:
[Recommended investigation or escalation]
```

### Observation vs Conclusion

These two concepts must remain separate.

**Observation:** A system communicated with an unapproved destination multiple times before its heartbeat stopped.

**Conclusion:** The available records do not yet establish who caused the activity or whether it directly caused the wider blackout.

A professional hand-off should report what is known without inventing an explanation.

<p align="center">
  <img src="screenshots/p6.png" alt="Case Hand-Off Complete Summary and Flag Recovery in Wareville Watch" width="700"/>
</p>

---

## 8. Key Concepts and Takeaways

| Concept | Key Takeaway |
|---|---|
| SOC | Centralizes security monitoring and incident investigation. |
| SIEM | Collects, stores, correlates, and analyzes security logs. |
| Host Logs | Record activity on individual devices and systems. |
| Network Logs | Record network communication and related activity. |
| Event | An individual occurrence. |
| Log | A stored record of activity. |
| Alert | A signal that activity requires investigation. |
| Incident | A confirmed security problem. |
| Alert Triage | Evaluating alerts using evidence and context. |
| Escalation | Passing suspicious activity to further investigation. |
| Hand-off | Documenting findings and recommended next steps. |

### What I Learned

Through this challenge, I learned that effective SOC operations depend on more than collecting alerts.

Analysts must understand normal system behaviour, examine relevant logs, correlate activities across different sources, and evaluate evidence before making decisions.

I also learned that a well-written hand-off is essential for maintaining continuity between analysts and ensuring that suspicious activity receives appropriate attention.

---

## 9. Screenshots

Screenshots documenting the investigation are stored in the `screenshots/` directory.

```text
DAY-13/
├── README.md
└── screenshots/
    ├── p1.png
    ├── p2.png
    ├── p3.png
    ├── p4.png
    ├── p5.png
    ├── p6.png
    └── p7.png
```
---

## 10. Conclusion

Day 13 provided a practical introduction to SOC operations, SIEM monitoring, and security alert investigation.

Through Wareville Watch, I explored how records from host and network sources are collected and analyzed to identify suspicious activity.

The investigation also demonstrated why context matters when reviewing alerts. While the generator activity was expected because it matched a maintenance schedule, the grid controller's repeated connections to an unapproved destination followed by a lost heartbeat required escalation.

The main lesson is that effective security analysis requires evidence-based decisions, clear documentation, and accurate communication between analysts.

**Learn. Practice. Document.**

---

*Part of my TryHackMe Advent of Cyber 2026 learning journey, DAY-13.*