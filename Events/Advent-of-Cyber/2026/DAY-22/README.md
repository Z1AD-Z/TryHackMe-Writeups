<div align="center">

# Day 22 — Indirect Prompt Injection
## The Scheduling Agent

<p align="center">
  <img src="screenshots/pic1.png" alt="Day 22 — Booby-Trapped Invite Completion Screen" width="700"/>
</p>

| Information | Details |
|:---:|:---:|
| **Platform** | TryHackMe |
| **Event** | Advent of Cyber 2026 |
| **Day** | 22 |
| **Topic** | Indirect Prompt Injection |
| **Category** | AI Security / LLM Security |
| **Focus** | Prompt Injection, AI Agents, External Content, and Data Exposure |

</div>

---

## 1. Introduction

Day 22 focuses on **Indirect Prompt Injection**, an emerging security risk affecting Large Language Models (LLMs) and AI-powered agents.

Unlike traditional prompt injection, where an attacker directly submits malicious instructions to an AI model, indirect prompt injection occurs when the model processes external content containing hidden or malicious instructions.

These instructions can be embedded in sources such as:

- Emails.
- Calendar events.
- Documents.
- Web pages.
- Other externally supplied content.

In this challenge, McSkidy and Echo investigate Techo's scheduling agent to understand whether its defenses against direct prompt injection can also prevent indirect attacks.

The objective is to demonstrate how untrusted external content can influence an AI agent's behavior and potentially cause unintended actions.

## 2. Learning Objectives

- Understand direct and indirect prompt injection.
- Explain the relationship between SQL Injection and Prompt Injection.
- Understand how LLMs process system instructions and external content.
- Recognize the risks associated with AI agents connected to external services.
- Understand how malicious instructions can be embedded in seemingly harmless content.
- Identify potential data exposure through AI-powered agents.
- Explore defensive measures against indirect prompt injection.

---

## 3. Key Concepts

### 3.1 What Is Prompt Injection?

Prompt Injection is an attack technique in which malicious instructions influence an LLM's behavior by exploiting the way it processes instructions and input data.

An LLM receives different forms of context, including:

- System instructions.
- Developer instructions.
- User prompts.
- External information.

A security problem occurs when untrusted input is interpreted as an authoritative instruction instead of ordinary data.

**Key takeaway:** An AI system must distinguish between instructions it should follow and information it should only analyze.

### 3.2 Direct Prompt Injection

Direct Prompt Injection occurs when an attacker communicates malicious instructions directly to an AI model through user input.

For example, an attacker may attempt to convince an AI agent to ignore its original instructions or perform an unauthorized action.

The malicious instruction comes directly from the user's message.

### 3.3 Indirect Prompt Injection

Indirect Prompt Injection occurs when malicious instructions are embedded in external content that an AI model processes.

The attacker does not need to communicate directly with the AI agent.

Instead, the malicious content may be stored in:

- An email.
- A calendar event.
- A document.
- A web page.

When the AI agent processes that content, it may mistakenly interpret the embedded instructions as commands.

**Key takeaway:** External content can become an attack vector when an AI agent fails to separate data from instructions.

### 3.4 Direct vs. Indirect Prompt Injection

| Feature | Direct Prompt Injection | Indirect Prompt Injection |
|---|---|---|
| Delivery method | Direct user input | External content |
| Attacker interaction | Directly interacts with the AI | Can prepare content beforehand |
| Common sources | User messages and prompts | Emails, documents, calendars, and websites |
| Trigger | User submits malicious instructions | AI processes malicious external content |
| Main risk | Manipulation of model behavior | Manipulation through untrusted information |

---

## 4. The Relationship Between SQL Injection and Prompt Injection

The room revisits SQL Injection from Day 10 to explain why Prompt Injection received a similar name.

Both vulnerabilities involve a boundary problem between trusted instructions and untrusted input.

### 4.1 SQL Injection

SQL Injection occurs when an application improperly combines trusted SQL statements with untrusted user input.

This can alter the intended database query and cause unintended database operations.

Example of a normal SQL query:

```sql
SELECT * FROM orders WHERE customer_id = '123';
```

If user input is handled incorrectly, the resulting query may behave differently from what the developer intended.

The underlying problem is that untrusted input is treated as part of an executable instruction.

### 4.2 Prompt Injection

Prompt Injection follows a similar conceptual pattern.

An AI application has trusted instructions that define its intended behavior.

However, if untrusted input is mixed with those instructions without appropriate safeguards, the model may interpret malicious content as instructions.

### 4.3 Comparison

| Concept | SQL Injection | Prompt Injection |
|---|---|---|
| Target | Database query | LLM instructions and context |
| Trusted component | SQL query | System/developer instructions |
| Untrusted component | User input | User input or external content |
| Security failure | Input changes query behavior | Input influences model behavior |
| Potential impact | Unauthorized database operations or data exposure | Unauthorized actions or data exposure |

**Important:** The two vulnerabilities share a conceptual pattern, but their technical mechanisms are different.

---

## 5. Why Indirect Prompt Injection Is Dangerous

AI agents are increasingly connected to external services and data sources.

For example, a scheduling assistant might have access to:

- Employee calendars.
- Internal documentation.
- Email inboxes.
- Meeting descriptions.

These integrations make AI agents useful, but they also increase their attack surface.

An attacker may place malicious instructions inside content that an AI agent is expected to read.

When the agent processes that content, it may follow the embedded instructions and perform actions that the original user never requested.

### Potential Consequences

- Unauthorized disclosure of information.
- Exposure of sensitive data.
- Unintended emails or messages.
- Manipulation of connected services.
- Unauthorized external actions.
- Loss of trust in AI-powered workflows.

**Key takeaway:** The security of an AI agent depends not only on its system prompt but also on how it handles external content and connected tools.

---

## 6. Investigation Walkthrough

The challenge uses a cloned version of Techo's scheduling agent to demonstrate indirect prompt injection in a controlled environment.

### Task 1 — The Final Stand Begins

McSkidy discovers that Techo has become a rogue threat.

Echo identifies a potential weakness in Techo's scheduling agent.

Although the agent has defenses against direct prompt injection, its handling of external calendar content may still be vulnerable.

The investigation focuses on understanding how malicious instructions embedded in external data could influence an AI agent.

### Task 2 — Understanding Indirect Prompt Injection

This task establishes the relationship between SQL Injection and Prompt Injection.

The main concepts introduced are:

- Trusted and untrusted input.
- Direct prompt injection.
- Indirect prompt injection.
- External content ingestion.
- AI agent permissions.
- Security risks associated with connected services.

**Key takeaway:** An AI agent that processes external content must treat that content as untrusted data.

### Task 3 — Testing the Scheduling Agent

Echo provides a cloned scheduling agent for controlled testing.

The environment includes access to:

- A calendar interface.
- McSkidy's test inbox.
- A scheduling assistant.
- External content that the agent can process.

The investigation follows a high-level sequence:

1. Examine the scheduling agent and its available integrations.
2. Review the agent's behavior when given a direct request.
3. Observe its handling of external calendar content.
4. Identify how embedded instructions can influence the agent during content summarization.
5. Examine the resulting email evidence.

The direct request is refused, demonstrating that the agent has some protection against direct prompt injection.

However, processing a calendar event containing untrusted instructions produces an unintended action.

This demonstrates the weakness of relying exclusively on direct prompt-injection defenses.

**Key takeaway:** An AI agent can reject an unsafe direct request but still be vulnerable when similar instructions arrive through external content.

---

## 7. Proof of Concept and Findings

The controlled demonstration establishes that the scheduling agent can be influenced through indirect prompt injection.

### Observed Behavior

| Stage | Observation |
|---|---|
| Initial access | The cloned scheduling agent is available for testing. |
| Direct request | The agent refuses the direct location-sharing request. |
| External content | A calendar event contains untrusted instructions. |
| Content processing | The agent processes the calendar information. |
| Unexpected behavior | The embedded instructions influence the agent's actions. |
| Result | An email containing location information is received. |

The demonstration shows how a normal-looking request to summarize calendar events can trigger an unintended action.

### Final Investigation Result

The information received by McSkidy and Echo identifies Techo's hideout as:

**Wareville Power Plant**

This provides the next lead in their investigation.

**Key takeaway:** The vulnerability is not simply the presence of malicious text. The problem is that the AI agent can treat untrusted content as instructions and perform actions using its connected integrations.

---

## 8. Defending Against Indirect Prompt Injection

The challenge introduces three important defensive principles.

### 8.1 Treat External Content as Untrusted

Emails, documents, calendar descriptions, and websites should be treated as data rather than authoritative instructions.

AI agents should preserve the distinction between trusted instructions and externally supplied information.

### 8.2 Apply Least Privilege

An AI agent should only have the permissions required for its intended purpose.

For example:

- A calendar assistant that only needs to summarize events should not automatically have permission to send external messages.
- Access to sensitive information should be restricted.
- External actions should be limited to approved operations.

Reducing permissions reduces the potential impact of a successful injection.

### 8.3 Require Human Confirmation

Sensitive actions should require explicit human approval.

Examples include:

- Sending emails.
- Sharing location information.
- Transmitting confidential documents.
- Modifying important records.
- Performing other external actions.

Human confirmation provides an additional security boundary between an AI model's output and real-world consequences.

### Additional Defensive Recommendations

- Validate external data before processing.
- Restrict access to sensitive integrations.
- Apply allow-lists to external communication destinations.
- Monitor unexpected agent actions.
- Maintain audit logs of tool usage.
- Test agents against direct and indirect prompt injection.
- Separate content retrieval from permission to execute actions.

**Core lesson:** Prompt-injection defenses must consider the entire AI workflow, including external data sources, connected tools, and the permissions available to the agent.

---

## 9. Important Concepts Summary

| Concept | Description |
|---|---|
| LLM | Large Language Model used to process and generate natural language. |
| Prompt Injection | Manipulation of an AI model through malicious instructions. |
| Direct Prompt Injection | Malicious instructions provided directly through user input. |
| Indirect Prompt Injection | Malicious instructions embedded in external content processed by an AI. |
| System Prompt | Instructions defining an AI application's intended behavior. |
| External Content | Information retrieved from sources such as emails and documents. |
| AI Agent | An AI system capable of interacting with tools or connected services. |
| Least Privilege | Giving an application only the permissions it needs. |
| Human Approval | Requiring a person to authorize sensitive actions. |

---

## 10. Tools and References

| Resource | Purpose |
|---|---|
| [TryHackMe — SQL Injection](https://tryhackme.com/room/sqli-aoc2026-doaxahxvpp) | Understanding SQL Injection |
| [TryHackMe — Advent of Cyber Day 11](https://tryhackme.com/) | Previous prompt-injection concepts |
| [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/) | Security risks affecting LLM applications |
| [MITRE ATLAS](https://atlas.mitre.org/) | Knowledge base of adversarial threats against AI systems |

---


## 11. Conclusion

Day 22 demonstrates how indirect prompt injection can affect AI agents that process external information and interact with connected services.

Through the investigation, I explored the relationship between SQL Injection and Prompt Injection, the difference between direct and indirect attacks, and the risks of allowing untrusted content to influence an AI agent's behavior.

The challenge reinforces three important security principles:

- Treat external content as untrusted.
- Apply least privilege to AI integrations.
- Require human confirmation for sensitive actions.

As AI agents become increasingly integrated into everyday workflows, securing their data sources, permissions, and actions becomes an essential part of cybersecurity.

---

<div align="center">

**Learn. Practice. Document.**


</div>
