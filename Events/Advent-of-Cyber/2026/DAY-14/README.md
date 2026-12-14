# Day 14 — Malware: Information Stealers

<p align="center">
  <img src="screenshots/pic1.png" alt="Day 14 — The Pickpocket Completion Screen" width="700"/>
</p>


> **Event:** TryHackMe Advent of Cyber 2026
> **Room:** Malware
> **Category:** Defensive Security / Malware Analysis
> **Focus:** Information Stealers, Credential Theft, Password Security
> **Status:** Completed

---

## 1. Overview

Day 14 focuses on **malware**, with particular attention to Information Stealers and how they compromise sensitive information stored on computers.

During McSkidy's investigation of the GET Bandits' activities in Wareville, she discovers a small malicious program that silently extracts saved passwords from web browsers.

The attack demonstrates how malware can operate without obvious signs of infection, collect sensitive information, and give attackers access to victims' online accounts.

The challenge explores common malware types, infection methods, browser password storage, and practical security habits that help protect credentials.

### Learning Objectives

By completing this room, I learned how to:

- Understand what malware is and recognize common misconceptions.
- Identify the main types of malware and their differences.
- Explain how information stealers collect sensitive information.
- Understand the risks of storing passwords in web browsers.
- Recognize how attackers distribute malicious software.
- Understand the role of password managers and Multi-Factor Authentication (MFA).
- Apply safer software downloading and credential management practices.

---

## 2. What Is Malware?

**Malware** is short for *malicious software*.

It refers to software intentionally designed to perform harmful activities against a computer, its user, or its information.

Unlike legitimate applications, malware is created to operate against the interests of its victims.

Some malware displays obvious symptoms, while other types are designed to remain hidden and operate silently in the background.

### Common Malware Misconceptions

Several misconceptions can make users less cautious.

| Myth | Reality |
|---|---|
| I would notice if my computer were infected. | Some malware operates silently without obvious symptoms. |
| Malware only comes from suspicious websites. | It can also arrive through attachments, advertisements, fake downloads, and compromised websites. |
| Antivirus makes me completely safe. | Antivirus helps detect threats, but it cannot guarantee protection against every attack. |
| Only large companies are targeted. | Individuals are also targeted because their accounts and personal information are valuable. |

Security awareness and good computing habits are important parts of malware prevention.

---

## 3. Main Types of Malware

Malware is a broad category that includes different types of malicious programs.

| Type | Description | Everyday Analogy |
|---|---|---|
| Virus | Attaches itself to files or programs and spreads when infected content is executed. | An infection spreading through contact. |
| Worm | Replicates and spreads across systems or networks without requiring the user to execute each new copy. | A weed spreading on its own. |
| Trojan | Disguises itself as legitimate software to trick users into running it. | A gift box containing something harmful. |
| Ransomware | Encrypts or restricts access to files and demands payment. | A burglar changing your locks and demanding money for the key. |
| Spyware | Secretly monitors user activity and collects information. | Someone secretly watching your activities. |
| Information Stealer | Collects sensitive information such as saved credentials and browser data. | A pickpocket stealing valuable information. |
| Adware | Displays unwanted advertisements and may track browsing activity. | Unwanted advertisements appearing everywhere. |

### Information Stealers

An **Information Stealer**, often called an *Info Stealer*, is malware designed to collect sensitive information from an infected system.

Depending on its capabilities, it may target:

- Saved browser passwords.
- Authentication information.
- Browser cookies and session data.
- Personal information.
- Other sensitive files and application data.

In this challenge, the information stealer specifically targets passwords saved in web browsers.

---

## 4. How Information Stealers Reach Victims

An information stealer generally needs to execute on a victim's device before it can collect information.

Attackers therefore use different techniques to convince users to download and run malicious software.

### Common Infection Methods

**1. Cracked or Pirated Software**

Attackers disguise malware inside modified versions of paid applications, games, or activation tools.

Users searching for free versions may unknowingly install malicious programs.

**2. Fake Downloads**

A fraudulent website may imitate a legitimate software provider and distribute an installer containing malware.

**3. Malicious Advertisements and Search Results**

Some advertisements and search results redirect users to fake download pages.

**4. Email Attachments and Links**

Malicious attachments and deceptive links can trick users into downloading or executing harmful files.

### Information Stealer Attack Flow

```text
User downloads malicious software
              |
              v
      Malware is executed
              |
              v
  Browser data is accessed
              |
              v
 Sensitive information collected
              |
              v
 Data transmitted to attacker
              |
              v
 Attacker attempts account access
```

**Key lesson:** Software should never be trusted simply because it is offered for free or appears legitimate.

Always consider where it comes from and whether the source is trustworthy.

---

## 5. Why Browser-Saved Passwords Are a Target

Modern web browsers offer password-saving features to make authentication more convenient.

When a user chooses to save a password, the browser stores the credential so it can be filled in automatically later.

These credentials are generally protected through encryption and operating-system security mechanisms.

However, malware running with the victim's user privileges may be able to access browser profile data or use available decryption mechanisms to retrieve saved credentials.

### Why This Is a Security Risk

If an information stealer successfully accesses the saved credentials, an attacker may obtain access to several online accounts.

A single compromised computer can therefore expose multiple accounts.

### Browser Storage vs Password Manager

A password manager provides a dedicated vault for storing credentials.

Access to the vault is protected by a master password or another authentication mechanism, depending on the product.

| Browser Password Storage | Password Manager |
|---|---|
| Integrated into the web browser. | Dedicated credential-management application. |
| Convenient automatic password filling. | Centralized password storage and management. |
| Can be targeted by malware running in the user's context. | Uses a separate vault and additional access controls. |
| Security depends on browser and operating-system protections. | Security depends on vault encryption, authentication, and configuration. |

A password manager significantly improves credential management, but it is not immune to malware.

For example, malware may attempt to capture a master password as it is entered or steal active authentication sessions.

The goal is to make credential theft more difficult and reduce the impact of a compromised device.

---

## 6. Habits That Help Prevent Information Theft

The challenge highlights three important security habits.

### 6.1 Use a Password Manager

A password manager stores passwords in a protected vault.

Instead of saving every credential directly in the browser, users can manage their passwords through a dedicated application.

Benefits include:

- Centralized password management.
- Strong and unique passwords for different accounts.
- Reduced dependence on browser password storage.
- Protection through a master password and vault security mechanisms.

After moving credentials into a password manager, remove unnecessary saved passwords from the browser.

**Important:** Keep the password manager locked when it is not being used, and protect its master password carefully.

### 6.2 Enable Multi-Factor Authentication (MFA)

**Multi-Factor Authentication (MFA)** adds an additional verification step when accessing an account.

It requires more than one factor of authentication.

Examples include:

- Something you know, such as a password.
- Something you have, such as a security key or authentication device.
- Something you are, such as a biometric characteristic.

Even when an attacker obtains a password, MFA can prevent unauthorized access if the additional authentication factor remains secure.

However, sophisticated malware may also attempt to steal session cookies or authentication tokens.

MFA should therefore be combined with other security measures rather than treated as complete protection.

### 6.3 Download Software Carefully

Download software only from trusted sources.

Recommended habits:

- Use official websites and legitimate application stores.
- Avoid cracked software and unauthorized activation tools.
- Verify the source of installers before executing them.
- Be cautious with unexpected email attachments.
- Avoid suspicious advertisements and download links.
- Keep operating systems and applications updated.

These habits reduce the likelihood of accidentally executing malicious software.

---

## 7. Practical Lab: Information Stealer Demonstration

The challenge provides a controlled practice environment containing fictional user credentials.

A safe stand-in program is used to demonstrate how an information stealer can collect browser-saved passwords.

### Lab Environment

The recovered practice tool is located in:

```text
~/recovered-tool
```

It contains:

| File | Purpose |
|---|---|
| `peek-passwords.sh` | Demonstration script used in the exercise. |
| `peek-passwords.py` | Helper script used by the demonstration. |

The environment uses fictional credentials and does not target real browser accounts.

### Demonstration Objectives

The exercise demonstrates two scenarios:

**Scenario 1 — Browser Passwords**

The stand-in information stealer accesses the practice browser data and displays the stored usernames and passwords.

This illustrates how credentials stored in browser profiles can become a target.

**Scenario 2 — Password Manager Vault**

The exercise then demonstrates the difference between browser-saved credentials and a password manager protected by a master password.

The demonstration tool cannot retrieve the protected vault contents without the required authentication.

### Observations

The practical exercise highlights several important points:

- Information stealers can collect sensitive information without obvious symptoms.
- Browser-stored credentials are an attractive target.
- A protected password manager vault provides an additional security barrier.
- Authentication secrets should not be exposed unnecessarily.
- Malware prevention is more effective than relying on a single security tool.

---

## 8. Key Concepts and Takeaways

| Concept | Key Takeaway |
|---|---|
| Malware | Software intentionally designed to perform harmful activities. |
| Virus | Malware that attaches itself to files or programs. |
| Worm | Malware capable of spreading independently. |
| Trojan | Malicious software disguised as legitimate software. |
| Ransomware | Malware that restricts access to data and demands payment. |
| Spyware | Malware that secretly monitors activity and collects information. |
| Information Stealer | Malware that collects sensitive data such as credentials. |
| Password Manager | Application that stores credentials in a protected vault. |
| MFA | Authentication requiring additional verification factors. |
| Social Engineering | Manipulating users into performing actions that benefit an attacker. |

### What I Learned

Through this challenge, I learned that malware does not always need to damage a system or display suspicious behaviour to be dangerous.

Information stealers can operate quietly, collect browser data, and compromise multiple accounts through stolen credentials.

I also learned that credential protection requires multiple layers of security.

Using a password manager, enabling MFA, and downloading software from trusted sources can significantly reduce the risk of information theft.

---

## 9. Screenshots

Screenshots documenting the practical demonstration and investigation are stored in the `screenshots/` directory.

```text
DAY-14/
├── README.md
└── screenshots/
    └── pic1.png
```
---

## 10. Conclusion

Day 14 provided an introduction to malware awareness, with a particular focus on Information Stealers and credential theft.

Through the investigation of the GET Bandits' activities in Wareville, I explored how malicious software can access browser-stored credentials and why users should be careful when downloading and executing applications.

The practical demonstration also highlighted the importance of password managers and additional authentication mechanisms.

The main lesson is that protecting credentials requires more than a strong password. Safe downloading practices, dedicated password management, and Multi-Factor Authentication all contribute to a stronger security posture.

**Learn. Practice. Document.**

---


