# Operating System Security

Learner notes from my TryHackMe journey covering hardware vs. operating systems, the CIA triad, common OS security weaknesses, and hands-on authentication and privilege escalation practice.

## Task 1: Introduction to Operating System Security

* **Hardware & Operating Systems:**
  * **Hardware:** Physical components and peripherals such as the motherboard, CPU, RAM, storage (HDD/SSD), monitor, keyboard, and mouse.
  * **Operating System (OS):** Sits between hardware and applications (browsers, messaging apps, productivity tools), managing access and resources across desktops, servers, mobile devices, and Linux systems.
* **Security Pillars (CIA Triad):**
  * **Confidentiality:** Keeping private and sensitive data accessible only to authorized individuals.
  * **Integrity:** Ensuring stored or transmitted files and data cannot be unauthorizedly modified or tampered with.
  * **Availability:** Keeping systems and data accessible whenever authorized users need them.

## Task 2: Common Examples of OS Security

* **Authentication & Weak Passwords:**
  * Authentication relies on *something you know* (password, PIN), *something you are* (biometrics/fingerprint), or *something you have* (SMS/token).
  * Predictable passwords (common sequences, dictionary words, keyboard patterns like `qwerty` or `1q2w3e4r5t`, and minor substitutions like `LearnM00r`) are easily guessed or cracked—making unique passphrases and a password manager essential.
* **Weak File Permissions:**
  * Violating the **principle of least privilege** (granting broader access than necessary) puts confidentiality and integrity at risk when unauthorized users can read or alter sensitive files.
* **Malicious Programs:**
  * **Trojan horses** can grant unauthorized access to read or modify data (impacting confidentiality and integrity).
  * **Ransomware** encrypts files and demands payment for decryption, directly disrupting availability.
* **Hands-On Lab Walkthrough (`p17.png`–`p20.png`):**
  * Connected via SSH from the AttackBox to `sammie@10.67.181.81` (`Ubuntu 20.04.6 LTS`), then switched to `johnny` using `su - johnny`.
  * Checked command `history` in `johnny`'s session, spotting a leaked root password (`happyHack!NG`) in the shell history.
  * Escalated to `root` via `su - root` and read `/root/flag.txt` to retrieve `THM{YouGotRoot}`

<p align="center">
  <img src="screenshots/p17.png" alt="Connecting via SSH to sammie@10.67.181.81" width="700"/>
</p>

<p align="center">
  <img src="screenshots/p18.png" alt="Switching User to johnny Using su" width="700"/>
</p>

<p align="center">
  <img src="screenshots/p19.png" alt="Inspecting Command History as johnny and Finding Exposed Password" width="700"/>
</p>

<p align="center">
  <img src="screenshots/p20.png" alt="Escalating to root and Reading /root/flag.txt" width="700"/>
</p>

## Lab & Progress Notes

* **Target Host:** `10.67.181.81` (`Ubuntu 20.04.6 LTS`, kernel `5.15.0-138-generic`, `x86_64`)
* **Privilege Escalation Path:** `sammie` → `johnny` → `root` (via password found in `history`)
* **Root Flag:** `THM{YouGotRoot}`
