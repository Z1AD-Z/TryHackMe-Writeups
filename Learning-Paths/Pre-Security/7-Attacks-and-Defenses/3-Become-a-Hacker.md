# Become a Hacker

Learner notes from my TryHackMe journey introducing offensive security and ethical hacking, core terminology, directory enumeration with Gobuster, password dictionary attacks with Hydra, chaining weaknesses, and offensive career paths.

---

## 1. Overview

In this room, I moved from foundational concepts into an attacker's mindset within a safe, authorized assessment scenario—covering **offensive security** principles, key terminology (**scope**, **vulnerability**, **exploit**, **enumeration**, **credentials**, **authentication**, **dictionary attack**), manual and automated discovery with **Gobuster**, credential testing with **Hydra**, and potential career paths.

### Learning Objectives

By completing this room, I learned how to:

* Explain what **offensive security** and **ethical hacking** (penetration testing) are and how authorized testing improves security posture.
* Define core offensive security terms and distinguish between **penetration testing** and **red teaming**.
* Enumerate hidden web paths manually and with **Gobuster**, then test weak credentials manually and with **Hydra**.
* Understand how **chaining weaknesses** turns small exposures into higher-impact access and identify next learning paths and roles.

---

## 2. Offensive Security Concepts & Terminology

Ethical hacking tests systems methodically within strict **permission** and **scope** to uncover weaknesses before malicious actors exploit them—asking what is exposed, what can be accessed, and what assumptions a system makes.

| Term | Definition |
|---|---|
| **Red Teaming** | Structured, authorized adversary simulation testing defense effectiveness and finding vulnerabilities within a defined scope. |
| **Penetration Test** | Structured security assessment where an authorized tester identifies and exploits vulnerabilities within a defined scope to assess real-world risk. |
| **Scope** | Explicit boundaries defining permitted systems, applications, and actions—and what is off-limits. |
| **Vulnerability** | Weakness or flaw in a system, application, or configuration that an attacker can abuse. |
| **Exploit** | Technique or method taking advantage of a vulnerability to achieve a specific outcome (such as accessing restricted data or functionality). |
| **Enumeration** | Collecting details about a system, users, and services to locate weak points. |
| **Credentials** | Login details (such as usernames and passwords) used to gain access. |
| **Authentication** | Verification step checking whether a user or entity is genuinely who they claim to be during login. |
| **Dictionary Attack** | Testing a predefined wordlist of candidate passwords or usernames to guess valid credentials. |

---

## 3. Hands-On: Finding & Exploiting Weaknesses

In Mike's pre-launch web application assessment (`http://www.onlineshop.thm/`), discovery and credential testing demonstrated how small weaknesses chain together:

1. **Manual Path Discovery:** Testing candidate paths (`sitemap`, `mail`, `register`, `login`, `admin`) against `http://www.onlineshop.thm/` distinguishes existing endpoints from non-existent paths returning `Error 404`, uncovering hidden pages such as a login endpoint.
2. **Automated Directory Enumeration (`Gobuster`):** Scaling path discovery across large wordlists via:

   ```cmd
   gobuster dir --url [http://www.onlineshop.thm/](http://www.onlineshop.thm/) -w /usr/share/wordlists/dirbuster/directory-list.txt
   ```

   * `dir`: directory and file enumeration mode.
   * `--url`: target base URL.
   * `-w`: wordlist path used to guess routes.

3. **Chaining Weaknesses & Credential Testing (`Hydra`):** Exposing a hidden login page becomes significantly riskier when paired with weak passwords. Starting with a short password list against `admin` (`abc123`, `123456`, `password`, `qwerty`, `654321`) and scaling up with **Hydra**:

   ```cmd
   hydra -l admin -P passlist.txt www.onlineshop.thm http-post-form "/login:username=^USER^&password=^PASS^:F=incorrect" -V
   ```

   * `-l admin`: target single username `admin`.
   * `-P passlist.txt`: password list to test.
   * `http-post-form`: targets an HTTP POST login form, matching `F=incorrect` to detect failed attempts.
   * `-V`: verbose output showing tested pairs.

4. **Impact of Gaining Access:** Valid credentials can expose **sensitive functionality**, **user data**, **administrative features**, and **further attack opportunities** deeper in the application—reinforcing why testers probe assumptions and chain minor flaws safely.

---

## 4. Next Steps & Career Paths

Consistent daily practice on TryHackMe helps build practical skills across offense and defense:

* **Offensive & Security Roles:** **Penetration Tester / Ethical Hacker**, **Vulnerability Researcher**, and **Red Team Operator**.
* **Suggested Next Rooms & Paths:** *Become a Defender*, **Cyber Security 101**, **Jr Penetration Tester**, and **SOC Level 1**.

---

## 5. Conclusion

Thinking methodically like an attacker—enumerating hidden paths, testing authentication weaknesses, and chaining small exposures—reveals real-world risk early so defenders can harden applications before launch.

**Learn. Practice. Document.**