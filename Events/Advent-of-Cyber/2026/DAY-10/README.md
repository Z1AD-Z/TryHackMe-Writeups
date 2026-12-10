# Day 10 — Let Myself In: SQL Injection: Authentication Bypass

<p align="center">
  <img src="screenshots/pc5.png" alt="TryHackMe Advent of Cyber 2026 — Day 10 Completion" width="500"/>
</p>

<p align="center">
  <b>TryHackMe Advent of Cyber 2026</b><br/>
  Understanding SQL Injection and Bypassing Authentication Mechanisms
</p>

---

## Overview

**Day 10** focuses on **SQL Injection (SQLi)**, a critical web application vulnerability that occurs when user input is improperly handled and interpreted as part of a SQL database query.

In this challenge, McSkidy investigates the **Bank of Wareville Admin Portal** after detecting suspicious activity associated with the GET Bandits.

The attackers have managed to bypass the portal's authentication mechanism without using valid credentials and have left behind files containing information about their activities.

To investigate the incident, McSkidy attempts to reproduce the authentication bypass by exploiting the vulnerable login mechanism.

Using the SQL Injection technique, I explored how specially crafted input can manipulate a database query, bypass password verification, and provide unauthorized access to an administrative dashboard.

The challenge also demonstrates how parameterized queries, also known as prepared statements, prevent SQL injection by ensuring that user input is treated as data rather than executable SQL code.

### Challenge Information

| Category | Details |
|---|---|
| Platform | TryHackMe |
| Event | Advent of Cyber 2026 |
| Day | 10 |
| Challenge | Let Myself In / SQL Injection: Authentication Bypass |
| Target | Bank of Wareville Admin Portal |
| Main Topic | SQL Injection (SQLi) |
| Attack Technique | Authentication Bypass |
| Main Concepts | SQL Queries, Tautologies, SQL Comments, Prepared Statements |
| Main Tool | Web Browser |
| Status | Completed |

---

## Learning Objectives

By completing this room, I learned how to:

- Understand authentication bypass vulnerabilities.
- Explain how SQL Injection works.
- Identify weaknesses in dynamically constructed SQL queries.
- Understand how user input can modify SQL query logic.
- Use a basic SQL Injection payload to bypass authentication.
- Understand tautologies and their role in SQL Injection.
- Recognize the purpose of SQL comments.
- Understand how parameterized queries prevent SQL Injection.
- Identify the security risks associated with improperly handled database input.

---

## Lab Environment

Unlike some previous challenges, this room does not require a separate AttackBox or virtual machine.

The investigation is performed directly through the interactive website provided by TryHackMe.

| Component | Purpose |
|---|---|
| TryHackMe Platform | Hosts the challenge environment |
| Web Browser | Accesses the Bank of Wareville portal |
| Query Preview | Displays the SQL query generated from user input |
| Admin Dashboard | Displays the challenge flag and Operation Files |

### Accessing the Target

The target website is accessible through the green **View Site** button at the top of Task 2.

After opening it, the Bank of Wareville login portal appears in the split-screen interface.

An important feature of this environment is the **Query Preview** panel, which displays how the application constructs its SQL query using the submitted username and password.

This feature helps identify how user input affects the database query.

---

# Task 1 — Introduction

The first task introduces the incident involving the Bank of Wareville Admin Portal.

McSkidy has identified the GET Bandits as the group responsible for several suspicious activities across Wareville.

The latest alert indicates that the attackers have successfully bypassed the Bank of Wareville's authentication mechanism.

After gaining access, they left files inside the administrative dashboard containing information about their activities and the endpoints they have targeted.

McSkidy decides to investigate the same vulnerability to retrieve the attackers' information.

### Lab Setup

1. Reviewed the challenge introduction and learning objectives.
2. Opened the Task 2 interface.
3. Clicked the green **View Site** button.
4. Accessed the Bank of Wareville login portal.

The environment was ready for the SQL Injection investigation.

**Status:** Completed.

---

# Task 2 — Breaking In

## 1. Understanding Authentication Bypass

An **authentication bypass** occurs when an attacker gains access to an application or protected resource without successfully providing valid authentication credentials.

Authentication mechanisms are designed to verify a user's identity before granting access to restricted areas.

However, implementation weaknesses can allow attackers to circumvent these mechanisms.

Some common authentication bypass techniques include:

| Technique | Description |
|---|---|
| Default Credentials | Using unchanged default usernames and passwords |
| Weak Credentials | Exploiting easily guessed passwords |
| Logic Flaws | Taking advantage of incorrect authentication or access-control logic |
| Session Manipulation | Exploiting weaknesses in session or authentication tokens |
| SQL Injection | Manipulating database queries to bypass authentication checks |

In this challenge, the focus is on SQL Injection.

### Why Are Login Pages Important Targets?

Authentication pages are particularly attractive targets because they protect access to sensitive application functionality.

A successful authentication bypass may provide access to:

- Administrative dashboards.
- Customer information.
- Internal application data.
- Database records.
- Sensitive application files.

In the Bank of Wareville scenario, bypassing the login page provides access to an administrative dashboard containing the GET Bandits' Operation Files.

---

## 2. Understanding SQL Injection

**SQL Injection (SQLi)** is a web application vulnerability that occurs when an application incorporates untrusted user input into SQL queries without properly separating data from executable SQL instructions.

Most web applications use databases to store information such as:

- Usernames.
- Password information.
- Customer records.
- Account details.
- Application settings.

Applications communicate with these databases using **SQL (Structured Query Language)**.

When a user attempts to log in, the application usually sends a query to verify the submitted credentials.

### Example of a Login Query

A simplified SQL authentication query may look like this:

```sql
SELECT * FROM users
WHERE username = 'mcskidy'
AND password = 'letmein';
```

The database searches for a record where both conditions are satisfied:

- The username matches `mcskidy`.
- The password matches `letmein`.

If a matching record is returned, the application may authenticate the user.

### Where Does the Vulnerability Occur?

The problem occurs when the application directly inserts user input into a SQL query.

If the input is not handled safely, an attacker may provide SQL syntax instead of ordinary data.

This can change the original query's logic and produce unexpected results.

That is the fundamental idea behind SQL Injection.

---

## 3. Understanding the SQL Injection Payload

The challenge introduces the following SQL Injection payload:

```sql
' OR 1=1 --
```

This payload takes advantage of three SQL elements:

| Element | Purpose |
|---|---|
| `'` | Closes the existing SQL string |
| `OR 1=1` | Adds a condition that is always true |
| `--` | Starts a SQL comment, ignoring the remaining query text on that line |

### Understanding Tautologies

A **tautology** is a logical expression that is always true.

For example:

```sql
1=1
```

The result is always true because one is equal to one.

Another example:

```sql
5=5
```

This is also always true.

When the `OR` operator is used with a condition that is always true, the overall condition becomes true regardless of the other condition's result.

For example:

```sql
username = 'unknown' OR 1=1
```

Even if the username does not exist, the second condition remains true.

This is the key principle used in the authentication bypass demonstrated in this challenge.

### Understanding SQL Comments

The `--` sequence introduces a single-line SQL comment in the syntax used by the challenge.

Anything following the comment marker on that line is ignored by the database parser.

This is important because it can prevent the remaining password condition from being evaluated as part of the original query.

**Important:** SQL comment syntax can vary between database systems. In MySQL, the `--` comment marker requires whitespace or a control character after the two dashes.

---

## 4. Analysing the Vulnerable Query

The challenge presents a vulnerable login mechanism that constructs a SQL query using the supplied username and password.

### Original Query

For example, the application generates:

```sql
SELECT * FROM users WHERE username = '' AND password = '';
```

The query checks whether the submitted username and password match a database record.

However, if the application directly inserts user input into the query, the input can change its structure.

### Modified Query

When the SQL Injection payload is submitted in the username field, the resulting query becomes:

```sql
SELECT * FROM users WHERE username = '' OR 1=1 -- ' AND password = '';
```

### Breaking Down the Modified Query

**1. Closing the original string**

```sql
'
```

The quotation mark closes the string originally opened by the application's query.

**2. Injecting an always-true condition**

```sql
OR 1=1
```

The expression `1=1` is always true.

As a result, the query's filtering logic is altered.

**3. Commenting out the remaining query**

```sql
--
```

The comment marker causes the remaining SQL text on the same line to be ignored.

This includes the original password condition in the vulnerable query shown above.

### Result

Instead of performing the intended username and password verification, the manipulated query returns database records without requiring valid credentials.

The application interprets the returned result as a successful authentication.

This creates an authentication bypass.

---

## 5. Accessing the Bank of Wareville Admin Portal

The next step was to investigate the actual login portal provided by the challenge.

One particularly useful feature was the **Query Preview** panel, which displayed the live SQL query (`SELECT * FROM users WHERE username = '' AND password = '';`) as input was typed.

<p align="center">
  <img src="screenshots/pc1.png" alt="Bank of Wareville Admin Portal Login and Query Preview" width="750"/>
</p>

### Investigation Procedure

1. Opened the Bank of Wareville login portal using **View Site**.
2. Inspected the username and password fields.
3. Examined the **Query Preview** panel to observe how input was concatenated directly inside single quotes.
4. Entered the SQL Injection payload (`' OR 1=1 --`) into the username field to close the string, append the `OR 1=1` tautology, and comment out the password check.
5. Submitted the form to bypass authentication and enter the admin dashboard.

### SQL Injection Payload

```sql
' OR 1=1 --
```

**Finding:** The Bank of Wareville portal was vulnerable to SQL Injection because user input could alter the logic of the SQL authentication query.

---

## 6. Accessing the Admin Dashboard

After successfully bypassing the login mechanism, McSkidy gains access to the **Bank of Wareville Admin Dashboard**.

The dashboard displays a confirmation banner (*"Authentication bypassed! You're in, McSkidy."*), the captured challenge flag, and the GET Bandits' Operation Files.

<p align="center">
  <img src="screenshots/pc2.png" alt="Bank of Wareville Admin Dashboard and Captured Flag" width="750"/>
</p>

### Challenge Flag

The flag displayed on the administrative dashboard confirms that the authentication bypass was successful:

```text
THM{SN34K3D_P45T_TH3_FR0NT_D00R}
```

### GET Bandits' Operation Files

The dashboard also provides access to files containing information about the GET Bandits' activities, revealing logs of endpoints and Town Hall records linked to the TBFC portals that the attackers had been targeting across Wareville.

### Operation Files — Investigation Notes

| Item | Finding |
|---|---|
| Location | Bank of Wareville Admin Dashboard |
| Contents | GET Bandits' operational records and targeted TBFC/Town Hall endpoints |
| Purpose | Identify targeted endpoints and anticipate where the attackers will strike next |
| Investigation Status | Accessed and recovered through the dashboard |

---

## 7. How the Bank Should Have Built It

After demonstrating the vulnerability, the challenge explains how developers can prevent SQL Injection using **parameterized queries** (also spelled **parameterised queries**), also known as **prepared statements**.

<p align="center">
  <img src="screenshots/pc3.png" alt="Comparison of Vulnerable Query Concatenation vs Secure Parameterised Queries" width="750"/>
</p>

The vulnerable implementation directly incorporates user input into the SQL query, whereas the secure implementation separates the SQL structure from the values supplied by the user.

### Vulnerable Query Construction

A vulnerable application constructs a query through direct string concatenation:

```python
query = "SELECT * FROM users WHERE username = '" + username + "' AND password = '" + password + "'"
cursor.execute(query)
```

This approach is dangerous because user input is inserted directly into the SQL statement.

An attacker may provide input containing SQL syntax that changes the query's intended behavior.

### Secure Approach — Parameterized Queries

With parameterized queries, the SQL statement uses placeholders (`%s` or `?`) for user-supplied values:

```python
query = "SELECT * FROM users WHERE username = %s AND password = %s"
cursor.execute(query, (username, password))
```

The application supplies the actual values separately through the database driver's parameter-binding mechanism.

### Why Are Parameterized Queries Effective?

Parameterized queries ensure that user input is interpreted strictly as data rather than executable SQL instructions.

For example, the following input:

```text
' OR 1=1 --
```

is treated as an ordinary literal username string instead of being executed as part of the SQL command.

This prevents the input from changing the intended structure of the statement.

### Comparison

| Vulnerable Queries | Parameterized Queries |
|---|---|
| User input is directly combined with SQL syntax | User input is supplied separately |
| Input may modify query logic | Input is treated strictly as data |
| Vulnerable to SQL Injection when improperly constructed | Prevents SQL Injection when used consistently |
| Relies on unsafe string concatenation | Separates SQL instructions from user values |

**Key Point:** Parameterized queries are one of the most important defenses against SQL Injection.

They should be used consistently for database operations involving untrusted input.

---

## 8. Security Recommendations

The challenge demonstrates the importance of implementing secure database interactions and protecting authentication mechanisms.

### 1. Use Parameterized Queries

Avoid building SQL statements by directly concatenating user input.

Use prepared statements and parameter binding for database operations.

### 2. Validate User Input

Validate input according to the expected data type, format, and business requirements.

Input validation is useful for enforcing application rules, but it should not replace parameterized queries.

### 3. Apply Least Privilege to Database Accounts

Database accounts should only have the permissions required to perform their intended operations.

An application account should not receive unnecessary administrative privileges.

### 4. Implement Secure Authentication

Authentication logic should be designed to handle invalid input safely and prevent unexpected query behavior.

Passwords should be stored using secure password-hashing algorithms rather than plaintext.

### 5. Avoid Exposing Internal SQL Queries

Detailed SQL query information should not be displayed to ordinary users in production environments.

Error messages should avoid exposing database structure, query details, or sensitive implementation information.

### 6. Monitor Suspicious Activity

Security monitoring should identify unusual authentication attempts, unexpected query patterns, and repeated failed login requests.

---

# Investigation Summary

The investigation demonstrated how a vulnerable authentication mechanism could be exploited through SQL Injection.

The process can be summarized as follows:

1. Open the Bank of Wareville Admin Portal.
2. Inspect the login page and **Query Preview** panel.
3. Understand how username and password values are concatenated into the SQL query.
4. Identify the possibility of manipulating the query through user input.
5. Use the `' OR 1=1 --` payload in the vulnerable login form.
6. Observe how the query logic changes.
7. Submit the input and successfully bypass authentication.
8. Access the administrative dashboard.
9. Retrieve the challenge flag (`THM{SN34K3D_P45T_TH3_FR0NT_D00R}`).
10. Inspect the GET Bandits' Operation Files.
11. Examine how parameterized queries prevent SQL Injection.

### Main Findings

| Finding | Description | Security Impact |
|---|---|---|
| Vulnerable Login | User input is inserted directly into a SQL query | Allows SQL Injection |
| Tautology | `1=1` always evaluates to true | Alters query logic |
| SQL Comment | `--` comments out the remaining line | Removes the password condition |
| Authentication Bypass | Login succeeds without valid credentials | Unauthorized access |
| Exposed Dashboard | Administrative resources become accessible | Information disclosure of Operation Files |
| Parameterized Queries | Separate SQL instructions from user values | Prevents SQL Injection |

---

## Challenge Questions and Answers

### Task 1 — Introduction

| # | Question | Answer |
|---|---|---|
| 1 | Let's track the GET Bandits! | Introduction completed |

### Task 2 — Breaking In

| # | Question | Answer |
|---|---|---|
| 1 | What type of vulnerability allows an attacker to manipulate SQL queries through user input? | **SQL Injection (SQLi)** |
| 2 | What is the flag displayed on the admin dashboard after successfully bypassing the login? | `THM{SN34K3D_P45T_TH3_FR0NT_D00R}` |
| 3 | What type of SQL query defence treats user input as data rather than executable code? | `Parameterised Queries` |
| 4 | In SQL, what is the name for the `--` sequence that tells the database to ignore the rest of a line? | `Comment` |

<p align="center">
  <img src="screenshots/pc4.png" alt="Verifying Day 10 Challenge Answers on TryHackMe" width="750"/>
</p>

---

## Key Takeaways

Day 10 provided practical experience with SQL Injection and demonstrated how improper handling of user input can compromise an application's authentication mechanism.

The main lessons learned include:

1. **SQL Injection:** Understanding how untrusted input can modify the logic of database queries.
2. **Authentication Bypass:** Learning how vulnerable login mechanisms can allow unauthorized access without valid credentials.
3. **Tautologies:** Understanding why expressions such as `1=1` always evaluate to true.
4. **SQL Comments:** Learning how `--` can cause the remaining SQL text on a line to be ignored.
5. **Query Analysis:** Using a Query Preview panel to understand how user input affects the SQL statement.
6. **Prepared Statements:** Understanding how parameterized queries separate SQL instructions from user-supplied values.
7. **Database Security:** Recognizing the importance of secure query construction and appropriate database permissions.

---

## Conclusion

Day 10 demonstrated how a single SQL Injection vulnerability can compromise an application's authentication mechanism.

By manipulating the SQL query through user input, it was possible to bypass the Bank of Wareville's login page without providing valid credentials and access the administrative dashboard.

The investigation also demonstrated why parameterized queries are essential for secure database interactions.

The challenge reinforced an important security principle:

**Never trust user input as executable SQL code. Separate database instructions from user-supplied data using parameterized queries and secure database practices.**

---

## References

- [TryHackMe — Advent of Cyber 2026](https://tryhackme.com/adventofcyber26)
- [OWASP — SQL Injection](https://owasp.org/www-community/attacks/SQL_Injection)
- [OWASP — SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)
- [OWASP — Authentication Failures](https://owasp.org/Top10/A07_2021-Identification_and_Authentication_Failures/)
- [SQL Language Documentation](https://www.postgresql.org/docs/current/sql.html)

---

<p align="center">
  <b>Learn. Practice. Document.</b><br/>
  TryHackMe Advent of Cyber 2026 — Day 10
</p>