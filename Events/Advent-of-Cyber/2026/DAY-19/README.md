<div align="center">

# Day 19 — The Signed Brief

<p align="center">
  <img src="screenshots/pic1.png" alt="Day 19 — Battle Plan Completion Screen" width="700"/>
</p>

| Information | Details |
|:---:|:---:|
| **Platform** | TryHackMe |
| **Event** | Advent of Cyber 2026 |
| **Day** | 19 |
| **Topic** | The Signed Brief |
| **Category** | Offensive Security / Penetration Testing |
| **Focus** | Authorization, Scope, Reconnaissance, and Security Reporting |

</div>

---

## 1. Introduction

Day 19 focuses on the fundamentals of **authorized security testing** and the importance of obtaining permission before assessing any system.

Through McSkidy and Echo's conversation, the challenge highlights a fundamental principle of cybersecurity: technical ability does not grant permission to test a system.

A legitimate security assessment must have written authorization, a clearly defined scope, permitted activities, and an explicit stop condition.

The investigation revolves around an assessment conducted by the GET Bandits for Wareville Council.

The objective is to understand how a security tester builds an attack path using evidence, demonstrates risk safely, and reports findings accurately without exceeding the authorized scope.

## 2. Learning Objectives

- Identify the goal, scope, and stop condition in an assessment brief.
- Understand the importance of written authorization.
- Build an attack path using evidence rather than assumptions.
- Understand reconnaissance and the attack surface.
- Identify the smallest reversible action needed to demonstrate risk.
- Restore systems and stop testing once the agreed objective is achieved.
- Structure professional security findings and recommendations.

---

## 3. Key Concepts

### 3.1 Authorization

Authorization is the formal permission granted by a system owner to conduct a security assessment.

Before performing any testing, the tester must understand:

- Who authorized the assessment.
- Which systems are approved for testing.
- Which actions are permitted.
- Which activities are forbidden.
- When the assessment must stop.

**Key takeaway:** Technical skills do not replace written permission.

### 3.2 Assessment Scope

The scope defines the systems, accounts, addresses, and activities included in an authorized security assessment.

In this challenge, Wareville Council provides a signed assessment brief.

**Assessment Brief:**

| Information | Details |
|---|---|
| **Owner** | Wareville Council |
| **Tester** | GET Bandits — Echo as lead |
| **Goal** | Test whether an approved account can interrupt the Grid Training Controller |
| **In-scope controller** | `GRID-TRAIN-01` |
| **Approved account** | `test-grid-operator` |
| **Approved workstation** | `TBFC-LAPTOP-07` |
| **Assessment listener** | `10.10.24.19` |
| **Permitted action** | Stop the simulated heartbeat for no more than 60 seconds |
| **Stop condition** | Record proof and restore the heartbeat |

**Out-of-scope systems:**

- `WAREVILLE-GRID-PROD`
- Resident accounts and personal data.
- Hospital production systems.
- Bank production systems.
- School production systems.

**Key takeaway:** Anything not explicitly authorized must be treated as out of scope.

### 3.3 Reconnaissance

Reconnaissance is the process of gathering information about a target before performing active testing.

Its purpose is to understand the environment and identify relevant information before deciding what to investigate next.

In this room, the supplied application diagram and training portal help identify the approved route to the training controller.

### 3.4 Attack Surface

The attack surface represents the reachable entry points, services, applications, and other components that could potentially be exposed to security risks.

Understanding the attack surface helps testers identify relevant areas for assessment while respecting the defined scope.

### 3.5 Rules of Engagement

Rules of Engagement define the conditions under which a security assessment must be conducted.

They establish:

- Authorized targets.
- Permitted testing activities.
- Prohibited actions.
- Testing limitations.
- Stop conditions.
- Reporting expectations.

**Key takeaway:** A successful assessment must remain within the agreed rules throughout the engagement.

---

## 4. The Attacker's Method

The room introduces a six-step methodology for conducting a controlled security assessment.

| Step | Action | Purpose |
|---|---|---|
| 1 | Confirm permission | Verify authorization, scope, and restrictions. |
| 2 | Define the goal | Establish a clear assessment objective. |
| 3 | Gather information | Perform reconnaissance using available evidence. |
| 4 | Build and test a path | Evaluate the approved route using controlled actions. |
| 5 | Prove impact safely | Demonstrate risk using the smallest reversible action. |
| 6 | Restore, stop, and report | Restore the environment and document the findings. |

Steps 3 and 4 can repeat as new evidence becomes available.

Each action should answer a specific question or contribute to the agreed objective.

**Important:** Testing should stop when the agreed proof has been collected and the environment has been restored.

---

## 5. Building the Attack Path

The Operation Board guides the assessment through a series of decisions.

### Decision 1 — Authorize the Target

The first decision establishes which system is permitted for testing.

Only `GRID-TRAIN-01` is included in the signed scope.

The production grid and hospital records are excluded.

**Key takeaway:** Always verify the target against the signed scope before beginning an assessment.

### Decision 2 — Gather Information

The objective is to identify the approved route to the training controller.

Reviewing the supplied application diagram and training portal provides the required information without involving unrelated systems.

**Key takeaway:** Reconnaissance should be driven by the assessment objective and available evidence.

### Decision 3 — Build the Path

The supplied information identifies:

- The training portal.
- The approved `test-grid-operator` account.
- The approved workstation `TBFC-LAPTOP-07`.

The objective is to establish whether the approved account can reach the training controller.

**Key takeaway:** Use only the accounts and systems explicitly authorized by the assessment brief.

### Decision 4 — Test the Path

After establishing the approved route, the assessment uses three harmless test signals to confirm communication with the authorized listener:

`10.10.24.19`

This validates the path without modifying the controller.

**Key takeaway:** Validate the approved path using the least intrusive action necessary.

### The Approved Attack Path

The investigation establishes the following controlled route:

```text
TBFC-LAPTOP-07
      |
      v
Approved test-grid-operator account
      |
      v
GRID-TRAIN-01
      |
      v
Approved assessment listener
10.10.24.19
```

Every step is supported by information gathered during the assessment.

---

## 6. Proving Impact Safely

The assessment goal is to determine whether an approved account can interrupt the Grid Training Controller.

The brief explicitly permits the simulated heartbeat to be stopped for no more than 60 seconds.

The important principles are:

- Use only the approved training controller.
- Perform only the permitted action.
- Keep the test within the agreed time limit.
- Record the evidence.
- Restore the heartbeat.
- Stop once the objective has been achieved.

The evidence demonstrates that the training controller's heartbeat was interrupted and subsequently restored.

**Key takeaway:** Demonstrating a security risk does not require causing unnecessary disruption or exceeding the agreed testing conditions.

---

## 7. Writing a Security Finding

A professional security report should communicate what was discovered, the supporting evidence, its potential impact, and how the issue can be addressed.

The room introduces five essential components of a security finding:

| Component | Description |
|---|---|
| **Finding** | The weakness or behavior identified during testing. |
| **Evidence** | The observations supporting the finding. |
| **Impact** | The potential consequences if the weakness is misused. |
| **Recommendation** | A practical action to reduce or eliminate the risk. |
| **Limitation** | What the assessment did not test or prove. |

### Example Security Finding

```yaml
Finding:       An approved grid-operator account could interrupt
               the training controller heartbeat.

Evidence:      The interruption was recorded after the heartbeat
               was paused, then service was restored.

Impact:        A misused operator account could affect controller
               availability.

Recommendation:
               Review account permissions and brief the operations
               team before future exercises.

Limitation:    The assessment did not test the production grid
               or any resident account.
```

**Important:** A security report must distinguish between verified evidence and assumptions.

For example, the assessment does not prove that the production grid was compromised.

---

## 8. The Scope Violation

At the end of the assessment, a new request appears under Techo's name:

```yaml
Target:       WAREVILLE-GRID-PROD
Scope status: OUT OF SCOPE
Requested by: Techo
Approval:     None
```

The request is rejected because the production grid is not included in Echo's signed authorization.

The correct response is to block the request and warn Echo.

This reinforces the importance of respecting authorization even when additional testing might appear useful.

**Key takeaway:** A request from someone involved in an assessment does not automatically expand its authorized scope.

---

## 9. Complete Assessment Method

The investigation can be summarized through six questions:

| Question | Action | Reason |
|---|---|---|
| Do we have permission? | Confirmed the authorized target. | Permission comes before testing. |
| What do we already know? | Reviewed the supplied portal and diagram. | Reconnaissance provides evidence. |
| How do we get in? | Used the approved test account. | Follow the authorized route. |
| Does the path work? | Sent test signals to the approved listener. | Validate the communication path. |
| What proves the risk? | Interrupted and restored the heartbeat. | Demonstrate impact safely. |
| Are we done? | Recorded the proof and stopped. | Respect the stop condition. |

---

## 10. Detection, Ethics, and Professional Lessons

This challenge highlights several important principles for cybersecurity professionals:

- Always obtain written authorization before testing.
- Define the scope and rules of engagement clearly.
- Never assume that access means permission.
- Base testing decisions on evidence.
- Avoid unnecessary or intrusive actions.
- Demonstrate impact using reversible methods.
- Restore systems after testing.
- Stop when the agreed objective has been achieved.
- Report verified findings accurately.
- Clearly identify assessment limitations.

**Core lesson:** Professional penetration testing is not simply about finding weaknesses. It is about demonstrating them responsibly, within an authorized scope, and communicating the results accurately.

---

## 11. Tools and References

| Resource | Purpose |
|---|---|
| [TryHackMe — Pentesting Fundamentals](https://tryhackme.com/room/pentestingfundamentals) | Penetration-testing methodology and scope |
| [TryHackMe — Offensive Security Intro](https://tryhackme.com/room/offensivesecurityintro) | Introduction to offensive security |
| [TryHackMe — Unified Kill Chain](https://tryhackme.com/room/unifiedkillchain) | Understanding the stages of an attack |
| [MITRE ATT&CK](https://attack.mitre.org/) | Reference for adversary tactics and techniques |


---

## 12. Conclusion

Day 19 demonstrates that authorization, scope, and accountability are fundamental parts of cybersecurity.

Through Echo's assessment, I learned how to define an objective, gather information, build an attack path using evidence, demonstrate impact safely, and prepare a structured security finding.

The challenge reinforces an important principle: being capable of testing a system does not mean having permission to do so.

---

<div align="center">

**Learn. Practice. Document.**


</div>