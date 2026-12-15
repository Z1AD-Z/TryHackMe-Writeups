# Become a Defender

Learner notes from my TryHackMe journey introducing defensive security and Blue Team operations, environment visibility and core defensive workflows, defender mindset and layered controls, and defensive career paths wrapping up the Pre Security learning path.

---

## 1. Overview

In this room, I explored **defensive security** from the **Blue Team** perspective—focusing on how defenders gain visibility into client infrastructure, organize prevention/detection/mitigation/analysis/response workflows, anticipate attack chains across interconnected systems, and apply layered protections as the concluding room of the **Pre Security** path.

### Learning Objectives

By completing this room, I learned how to:

* Understand what defenders protect, why **visibility** matters, and how defensive goals align with the **CIA Triad**.
* Map key components of a client's environment and scope.
* Apply core defensive workflows (**prevention**, **detection**, **mitigation**, **analysis**, **response and improvement**) and layered controls across common systems.
* Identify defensive career roles and next learning paths after completing the **Pre Security** path.

---

## 2. Understanding Your Environment & Core Workflows

Before protecting systems, defenders need clear **visibility** into what assets exist, how they connect, and what normal vs. suspicious behavior looks like within the organization's **scope** (the client/organization's devices, servers, and networks—not the entire internet).

### Environment Mapping & City Analogy

| Defensive Concept / Asset | Role / Purpose | City Analogy | Security Equivalent / Control |
|---|---|---|---|
| **Systems & Infrastructure** | Assets being protected | Homes, buildings, people | Client servers, data, workstations, users |
| **Visibility** | Ability to see and monitor activity | Cameras, reports, patrols | Logs, network traffic, alerts |
| **Suspicious Behavior** | Activity warranting investigation | Locked door attempts, circling cars | Repeated logins, unusual IP addresses |
| **Threat Containment** | Stopping or restricting threats | Police, blocked roads, curfews | Firewall rules, IP address blocking |
| **Employee Devices** | User endpoints accessing company resources | Homes | Antivirus, regular software updates |
| **Web Server** | Hosts websites or applications | Shop / public buildings | Allow safe traffic, secure communication |
| **Mail Server** | Sends and receives organizational email | Post office | Spam filters, attachment scanning |
| **Firewall** | Controls inbound/outbound network traffic | City gate | Access rules, blocking known bad actors |
| **Internet** | External networks outside organizational control | Outside city walls | Restrict inbound access, monitor suspicious traffic |

### Core Defensive Actions

* **Prevention:** Putting controls in place to stop attacks beforehand (firewalls, antivirus, regular patching).
* **Detection:** Monitoring systems and networks to spot suspicious or malicious activity via logs, alerts, and tools.
* **Mitigation:** Taking action during an incident to limit damage (blocking traffic, isolating affected hosts, disabling compromised accounts).
* **Analysis:** Investigating what happened, how it occurred, and which systems were impacted by reviewing logs and evidence.
* **Response and Improvement:** Recovering from incidents and strengthening defenses to lower future risk.

---

## 3. The Defender Mindset & Layered Defenses

Attackers rarely stop at a single target—they often compromise one asset (such as an employee workstation via a malicious email attachment), pivot to steal credentials or access mail/database servers, and work toward their objective.

* **Threat Anticipation:** Ask "What if?" to map realistic attacker paths across connected systems.
* **Attack Awareness:** Study common attack stages and frameworks to recognize adversary behavior early.
* **Risk Prioritization:** Focus effort on higher-value assets and higher-impact risks first.
* **Continuous Adaptation:** Keep evolving defenses as threats, tools, and vulnerabilities change.
* **Layered Defense:** Combine multiple controls across endpoints, servers, mail, and network perimeters so no single control is a sole point of failure.

---

## 4. Key Terms, Roles & Next Steps

### Key Terminology

* **Blue Team:** Security defenders responsible for protecting systems and responding to threats.
* **Client Infrastructure:** Networks, servers, devices, and applications belonging to an organization that require protection.
* **Threat:** Potential danger (such as a malicious actor or malware) capable of harming systems or data.
* **Risk:** Likelihood and potential impact of a threat successfully harming an organization.

### Career Paths & Learning Progression

* **Defensive Roles:** **Security Operations Center (SOC)** analyst, **Threat Intelligence**, and **Digital Forensics & Incident Response (DFIR)**.
* **Path Milestone:** Completing *Become a Defender* wraps up the **Pre Security** learning path (unlocking the Pre Security certificate), opening next steps in **Cyber Security 101**, **SOC Level 1**, and **Jr Penetration Tester**.

---

## 5. Conclusion

Defending an environment effectively requires seeing what you have, anticipating how attackers pivot across connected systems, and layering practical controls across every stage of an incident—a strong capstone to the **Pre Security** path.

**Learn. Practice. Document.**