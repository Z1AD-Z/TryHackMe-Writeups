# Day 06 — hLLM Alone

<p align="center">
  <img src="screenshots/pc7.png" alt="TryHackMe Advent of Cyber 2026 — Day 06 Completion" width="500"/>
</p>

<p align="center">
  <b>TryHackMe Advent of Cyber 2026</b><br/>
  Understanding Large Language Models and Their Applications in Cybersecurity
</p>

---

## Overview

**Day 06 — hLLM Alone** explores how Large Language Models (LLMs) generate text and how these models can support cybersecurity operations.

In this challenge, McSkidy investigates how attackers used AI-generated, highly personalized phishing emails to deceive the residents of Wareville. The investigation introduces the technology behind LLMs and demonstrates how AI assistants can support security analysts in phishing detection and security research.

The room provides hands-on experience with two AI agents:

- **ELF (Everyday Language Friend):** Used to explore LLMs, understand text generation, and investigate next-token prediction.
- **AIDE (AI Investigation and Detection Engine):** Used to analyse suspicious emails and support security research.

### Challenge Information

| Category | Details |
|---|---|
| Platform | TryHackMe |
| Event | Advent of Cyber 2026 |
| Day | 06 |
| Challenge | hLLM Alone |
| Main Topics | LLMs, AI, Phishing Analysis, Security Research |
| Difficulty | As assigned by TryHackMe |
| Status | Completed |

---

## Learning Objectives

By completing this room, I learned how to:

- Explain how Large Language Models generate text.
- Understand next-token prediction and tokenization.
- Identify the role of the Transformer architecture in modern LLMs.
- Define AI hallucinations and understand their limitations.
- Use an AI agent to analyse suspicious emails.
- Apply multi-stage prompting to conduct security research.
- Understand the importance of validating AI-generated information.

---

## Lab Environment

Unlike traditional cybersecurity rooms, this challenge uses an integrated AI agent environment.

| Component | Requirement |
|---|---|
| AttackBox | Not required |
| Virtual Machine | Not required |
| AI Agent | Required |
| Credentials | Not required |
| Split Screen | Available |

Two AI agents are provided within the room:

| Agent | Full Name | Purpose |
|---|---|---|
| ELF | Everyday Language Friend | Exploring LLM behaviour and text generation |
| AIDE | AI Investigation and Detection Engine | Phishing email analysis and security research |

Both agents are accessed through the **Open Agent** panel.

---

## Task 1 — Introduction

The first task introduces the challenge and its environment.

After reviewing the introductory information and connection requirements, I used the **Check Now** button to complete the task and proceed.

**Status:** Completed.

---

## Task 2 — The Machine Behind the Message

This task explores the technology behind AI-generated messages and explains how LLMs can generate convincing, personalized content at scale.

**Status:** Completed.

### 1. Understanding Large Language Models

A Large Language Model (LLM) is an AI model trained on large amounts of text to recognize patterns and generate human-like language.

LLMs can produce text for various purposes, including:

- Writing and summarizing documents.
- Answering questions.
- Generating emails and other content.
- Supporting research and information analysis.

In the Wareville scenario, attackers exploited this capability to generate highly personalized phishing emails using information about individual employees.

### 2. Next-Token Prediction

LLMs generate text through a process known as **next-token prediction**.

A token is a unit of text processed by the model. It can represent a complete word, part of a word, or even a punctuation mark.

The generation process works as follows:

1. The model receives an input prompt.
2. It processes the existing context.
3. It predicts a likely next token.
4. The selected token is added to the generated text.
5. The process repeats until the response is complete.

This allows an LLM to generate coherent sentences and paragraphs one token at a time.

### 3. The Transformer Architecture

Modern LLMs commonly use the **Transformer architecture**.

One of its key mechanisms is attention, which allows the model to consider relationships between tokens in the input context.

In autoregressive language models, causal attention helps the model use previous tokens when predicting the next one.

This contributes to generating text that remains contextually consistent throughout a response.

### 4. Working with ELF

ELF stands for **Everyday Language Friend**.

It is the AI agent used during this task to explore how LLMs work.

The first practical exercise was to ask ELF:

```text
Write a short out-of-office message for the Christmas period.
```

ELF generated a structured message demonstrating how an LLM can produce natural-sounding text through next-token prediction.

<p align="center">
  <img src="screenshots/pc1.png" alt="ELF Out-of-Office Prompt and Response" width="750"/>
</p>

I then explored the mechanism further by asking:

```text
How does next-token prediction work?
```

<p align="center">
  <img src="screenshots/pc2.png" alt="ELF Next-Token Prediction Explanation and Challenge Answer" width="750"/>
</p>

### 5. Understanding AI Hallucinations

An important limitation of LLMs is **hallucination**.

An AI hallucination occurs when a model generates information that sounds plausible or convincing but is incorrect, misleading, or fabricated.

Examples include:

- Non-existent telephone numbers.
- Incorrect statistics.
- Fabricated references.
- Policies or information that do not actually exist.

This highlights an important principle:

**Fluent and confident AI-generated text does not necessarily mean accurate information.**

### Task 2 — Key Concepts

| Concept | Description |
|---|---|
| LLM | Large Language Model |
| Token | A unit of text processed by a language model |
| Next-Token Prediction | Predicting the next token based on existing context |
| Transformer | Neural network architecture used by many modern LLMs |
| Hallucination | Generating convincing but incorrect information |
| ELF | Everyday Language Friend |

---

## Task 3 — Helping McSkidy with LLMs

The final task demonstrates how LLMs can assist security teams with practical investigation and research activities.

For this task, I switched from ELF to **AIDE (AI Investigation and Detection Engine)**.

<p align="center">
  <img src="screenshots/pc3.png" alt="Opening AIDE Agent for Email Analysis" width="750"/>
</p>

Two main exercises were performed.

### 1. LLM for Email Analysis

The first exercise focused on analysing a suspicious email that convinced Wareville residents to leave town for a supposedly fully paid December holiday.

The email contained the following information:

**Sender:**
```text
townhall@warevile.thm
```

**Recipient:**
```text
sarah@wareville.thm
```

**Subject:**
```text
🎄 You've Earned It: A Fully Paid December Off!
```

**Email Body:**

```text
Dear Sarah,

We are thrilled to share some wonderful news with you.

In recognition of everything the team has achieved this year,
Wareville is giving you the entire December off, fully paid!

To confirm your holiday and collect your end-of-year gift,
please click the link below before this Friday:

[https://tbfc-holiday-2026.thm/confirm](https://tbfc-holiday-2026.thm/confirm)

Warmest wishes and a wonderful December,

Wareville Townhall, Human Resources Team
```

#### Analysis Procedure

I first provided AIDE with the following instruction:

```text
I will send you an email. Analyse whether it is phishing and explain why.
```

After AIDE confirmed that it was ready, I submitted the complete email for analysis.

<p align="center">
  <img src="screenshots/pc4.png" alt="AIDE Phishing Analysis Setup and Response" width="750"/>
</p>

The investigation focused on identifying suspicious characteristics and understanding why the message should not be trusted.

#### Suspicious Indicators

The following indicators can be identified from the supplied email:

| Indicator | Observation |
|---|---|
| Sender domain | `warevile.thm` (typosquatting) differs from the recipient's `wareville.thm` domain |
| Unexpected offer | An unusually generous offer of an entire month of paid leave |
| Urgency | A deadline is used to encourage a quick response |
| Suspicious link | The recipient is asked to visit an unfamiliar domain (`https://tbfc-holiday-2026.thm/confirm`) |
| Requested action | The recipient is encouraged to confirm the offer and collect a gift |

These characteristics are consistent with common social engineering and phishing techniques.

**Key Observation:** A personalized message can still be malicious. Sender details, links, unexpected offers, and urgency should always be examined before taking action.

### 2. LLM for Security Research

The second exercise demonstrated how an LLM can support security research by breaking down a broad subject into smaller, more specific questions.

McSkidy needed to understand how to protect Wareville Harbour against potential attacks.

Rather than immediately requesting a complete security plan, I followed a multi-stage prompting approach.

#### Stage 1 — Understand the Environment

```text
What is Wareville Harbour?
```

The objective was to understand the harbour and its general operations.

<p align="center">
  <img src="screenshots/pc5.png" alt="Multi-Stage Prompting with AIDE on Wareville Harbour" width="750"/>
</p>

#### Stage 2 — Identify Critical Services

```text
What services are most critical to protect there?
```

This step focused on identifying important services and potential priorities for protection.

#### Stage 3 — Investigate Potential Threats

```text
How can attackers exploit each of these services?
```

The final step explored possible attack scenarios and helped identify areas requiring security attention.

Digging deeper into securing the lighthouse sensor revealed the security configuration values and challenge flag (`THM{lighthouse_secured!}`).

<p align="center">
  <img src="screenshots/pc6.png" alt="Lighthouse Sensor Security Configuration and Flag" width="750"/>
</p>

#### Why Multi-Stage Prompting Matters

Breaking a broad research question into smaller steps helps establish context, identify relevant information, and evaluate the model's responses more effectively.

It also makes it easier to identify unsupported assumptions and potential hallucinations.

**Important:** AI-generated security recommendations must be independently reviewed and validated before implementation.

---

## How Does AIDE Work?

The room also introduces how AI assistants can obtain information and support investigation tasks.

LLMs are trained using large collections of data and can generate responses based on patterns learned during training.

Depending on their configuration, AI assistants may also use external search tools or connected applications to retrieve additional information.

Examples of applications that can be integrated into AI workflows include:

- Google Drive
- Gmail
- Microsoft Teams

This makes it possible for an AI assistant to support research using both general knowledge and information retrieved from connected sources.

However, retrieved information and generated responses still require appropriate verification.

---

## Challenge Questions and Answers

### Task 2 — The Machine Behind the Message

| # | Question | Answer |
|---|---|---|
| 1 | What does an LLM predict at each step to generate its output? | Next token |
| 2 | What do we call it when an LLM produces something that sounds correct but is actually wrong? | `hallucination` |
| 3 | What specific phrase does ELF use at the end of its explanation of next-token prediction? | `one token at a time` |

### Task 3 — Helping McSkidy with LLMs

| # | Challenge Question | Answer |
|---|---|---|
| 1 | What technique is used when an attacker registers a lookalike domain like `warevile.thm`? | `Typosquatting` |
| 2 | What flag did you get after learning how to secure the lighthouse sensor? | `THM{lighthouse_secured!}` |


---

## Key Takeaways

This challenge provided practical exposure to the capabilities and limitations of Large Language Models in cybersecurity.

The main lessons learned include:

1. **LLM text generation:** Understanding how next-token prediction enables models to generate human-like text.
2. **Transformer architecture:** Learning about the architecture behind many modern language models.
3. **AI hallucinations:** Recognizing that generated information can sound convincing without being accurate.
4. **Phishing analysis:** Using an AI assistant to examine suspicious emails and identify potential indicators of malicious activity.
5. **Security research:** Applying multi-stage prompting to investigate unfamiliar environments and potential security risks.
6. **Human oversight:** Understanding why AI should support security analysts rather than replace critical thinking and verification.

---

## Conclusion

Day 06 demonstrated how Large Language Models can be used in everyday tasks and cybersecurity operations.

Through ELF, I explored how LLMs generate text, the role of next-token prediction, and the limitations associated with AI hallucinations.

Through AIDE, I applied these concepts to phishing email analysis and security research using a structured prompting approach.

The challenge reinforced an important cybersecurity principle:

**AI can make security investigations more efficient, but human judgment and verification remain essential.**

---

## References

- [TryHackMe — Advent of Cyber 2026](https://tryhackme.com/adventofcyber26)
- [OpenAI — ChatGPT](https://chatgpt.com/)
- [Anthropic — Claude](https://claude.ai/)
- [Google — Gemini](https://gemini.google.com/)

---

<p align="center">
  <b>Learn. Practice. Document.</b><br/>
  TryHackMe Advent of Cyber 2026 — Day 06
</p>