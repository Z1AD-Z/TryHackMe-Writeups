# The CIA Triad

Learner notes from my TryHackMe journey introducing the foundational pillars of cyber security—**Confidentiality**, **Integrity**, and **Availability**—and how security professionals apply the CIA Triad mindset to evaluate incidents.

---

## 1. Overview

In this room, I transitioned from core IT and networking fundamentals into cyber security by examining **what** security actually protects: the conditions required to keep digital data trustworthy, private, and accessible through the **CIA Triad** (**Confidentiality**, **Integrity**, and **Availability**).

### Learning Objectives

By completing this room, I learned how to:

* Understand the core pillars of cyber security.
* Define **Confidentiality**, **Integrity**, and **Availability** and explain why each matters.
* Recognize which pillar of the CIA Triad is preserved or compromised across real-world and digital scenarios.
* Apply the CIA Triad as a security mindset when assessing incidents and choosing protective controls.

---

## 2. Understanding the CIA Triad

Cyber security is not merely deploying tools or blocking attacks—it is maintaining three core conditions for digital information:

| Pillar | Core Principle | Real-World & Digital Examples | Common Mitigations & Controls |
|---|---|---|---|
| **Confidentiality** | Ensures sensitive data is accessed only by **authorized individuals**. | **Breach:** Eavesdropping on a private conversation; credentials intercepted over public coffee-shop Wi-Fi; Gmail credentials left on a sticky note; a personal document exposed publicly online.<br>**Maintained:** Internal company documents accessible only to employees who need them for work. | Encryption, access controls, and secure/private communication channels. |
| **Integrity** | Ensures data is **not modified without authorization** so it remains accurate and trustworthy. | **Breach:** Altering an exam grade before submission; intercepting and changing a bank transfer's destination account; altering locked student attendance records; modifying an order price before checkout.<br>**Maintained:** Data updated only through authorized approval. | Verification records, locking/approval workflows, and integrity checks. |
| **Availability** | Ensures data and services remain **accessible to authorized users when needed**. | **Breach:** Bank closed due to a power outage; flooding a website with excessive requests until it crashes (denial of service); a software installation disrupting critical services; a company website going offline during business hours.<br>**Maintained:** Backup power generators; traffic load management and request thresholds; all systems remaining accessible to employees during working hours. | Redundancy/backup power, load management, and traffic rate thresholds. |

---

## 3. The Security Mindset & Hands-on Exercise

Beyond definitions, the **CIA Triad** serves as an analytical framework for triaging and explaining security incidents by asking three core questions:

1. **Confidentiality:** Was sensitive data exposed to unauthorized individuals?
2. **Integrity:** Was data modified without permission?
3. **Availability:** Were systems or services unavailable to users when needed?

### Hands-on Scenario: Incident Classification

* **Objective:** Review nine different security incidents from a cyber security workshop engagement exercise and classify each incident under the primary CIA Triad pillar it affects most (**Confidentiality**, **Integrity**, or **Availability**).
* **Takeaway:** Mapping each incident to its primary impacted pillar clarifies the business/user impact and guides the appropriate defensive response.

---

## 4. Conclusion

Every defensive control and attack scenario in cyber security ties back to **Confidentiality**, **Integrity**, and **Availability**. Using the CIA Triad to evaluate what went wrong—and what needs protection—turns abstract threats into clear security priorities.

**Learn. Practice. Document.**