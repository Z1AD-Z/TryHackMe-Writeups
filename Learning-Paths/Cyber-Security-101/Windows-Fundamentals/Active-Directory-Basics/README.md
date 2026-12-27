# Active Directory Basics — TryHackMe Writeup

> **Room:** Active Directory Basics
> **Domain:** `thm.local`
> **Focus:** AD architecture, OUs vs. Security Groups, Delegation, GPOs, Kerberos/NetNTLM authentication, Trees, Forests, and Trusts.

---

## 1. Core Concepts

| Term | Description |
| :--- | :--- |
| **Active Directory (AD)** | Centralized directory database storing all users, computers, groups, and resources in a Windows network. |
| **Domain Controller (DC)** | Windows Server running **AD DS** (Active Directory Domain Services). Stores `ntds.dit`, handles authentication, and distributes GPOs. |
| **Windows Domain** | Logical group of users and computers centrally administered via AD (e.g., `thm.local`). |
| **Security Principal** | Any object in AD that can be authenticated and granted permissions (Users, Machines, Security Groups). |

---

## 2. AD Objects & Default Groups

- **Users:** Represent people (employees) or services (e.g., IIS, MSSQL).
- **Machines:** Computer accounts follow the `HOSTNAME$` naming convention (e.g., `DC01$`). Passwords are ~120 random characters and rotate automatically.
- **Key Default Security Groups:**
  - `Domain Admins`: Full administrative control over the entire domain and DCs.
  - `Server Operators`: Can administer DCs (cannot modify admin group memberships).
  - `Backup Operators`: Can access any file regardless of NTFS permissions (used for backups).
  - `Account Operators`: Can create or modify non-admin accounts and groups.
  - `Domain Users` / `Domain Computers` / `Domain Controllers`.

---

## 3. OUs vs. Security Groups

| Feature | Organizational Unit (OU) | Security Group |
| :--- | :--- | :--- |
| **Purpose** | Apply **GPOs** and delegate admin rights | Grant **permissions** to resources (shares, printers) |
| **Membership** | User/computer can belong to **only 1 OU** | User/computer can belong to **multiple groups** |

- **Default Containers:** `Builtin`, `Computers`, `Users`, `Managed Service Accounts`. GPOs cannot be linked directly to these (`Domain Controllers` *is* an OU).
- **Accidental Deletion Protection:** To delete a protected OU in *Active Directory Users and Computers*, enable **View → Advanced Features**, open **Properties → Object**, and uncheck *Protect object from accidental deletion*.

---

## 4. Delegation & PowerShell Commands

Delegation allows non-Domain Admins (e.g., Helpdesk / IT Support) to perform specific tasks on an OU, such as resetting passwords.

```powershell
# Reset a user's password (as delegated user, e.g., THM\phillip)
Set-ADAccountPassword sophie -Reset -NewPassword (Read-Host -AsSecureString -Prompt 'New Password') -Verbose

# Force password change at next logon
Set-ADUser -ChangePasswordAtLogon $true -Identity sophie -Verbose
```

---

## 5. Group Policy Objects (GPOs)

- **Computer Configuration:** Applies to machine accounts (e.g., Auto Lock Screen, Password Policies).
- **User Configuration:** Applies to user accounts (e.g., Prohibit Control Panel access).
- **Security Filtering:** Restricts which users/computers receive the GPO (defaults to `Authenticated Users`).
- **Distribution:** Synced from the `SYSVOL` share (`C:\Windows\SYSVOL\sysvol\`) on each DC.

**Force sync:**

```powershell
gpupdate /force
```

---

## 6. Authentication Protocols

### Kerberos (Default)

1. **AS-REQ / AS-REP:** Client sends its username and a timestamp encrypted with a key derived from its password to the KDC. The KDC returns a **TGT** (encrypted with the `krbtgt` hash) and a Session Key.
2. **TGS-REQ / TGS-REP:** Client sends the TGT and an **SPN** (Service Principal Name) to the KDC. The KDC returns a **TGS** (encrypted with the service account's hash) and a Service Session Key.
3. **AP-REQ:** Client presents the TGS to the service, which decrypts it with its own hash and grants access according to the user's permissions.

### NetNTLM (Legacy Challenge-Response)

1. Client requests access, and the server sends a random challenge.
2. Client combines the challenge with its NTLM hash and returns a response.
3. Server forwards the challenge and response to the DC for validation (the password/hash is never sent over the network).

---

## 7. Trees, Forests & Trusts

- **Tree:** Multiple domains sharing the same root namespace (e.g., `uk.thm.local` and `us.thm.local` under `thm.local`).
- **Forest:** Multiple trees with different namespaces joined together (e.g., `thm.local` and `mht.local`).
- **Enterprise Admins:** Has admin privileges across every domain in the entire forest.

**Trust Relationships:**

- **One-way trust:** If Domain `AAA` trusts Domain `BBB`, users in `BBB` can be authorized to access resources in `AAA` (access flows opposite to the trust arrow).
- **Two-way trust:** Mutual authorization (default within trees and forests).

---

## 8. How Each Concept Maps to Real AD Attacks

| Concept from This Room | Real-World Attack / Abuse | How It Works |
| :--- | :--- | :--- |
| **`krbtgt` account & TGT** | **Golden Ticket** | An attacker who dumps the `krbtgt` hash from the DC can forge valid TGTs for *any* user (even `Domain Admins`) offline. |
| **Service Accounts & SPNs** | **Kerberoasting** | Any authenticated domain user can request a TGS for an account with an SPN. Since the TGS is encrypted with that service account's hash, attackers can crack it offline with Hashcat. |
| **NetNTLM Challenge-Response** | **LLMNR Poisoning / NTLM Relay** | Tools like Responder capture NetNTLM responses on the local network to crack offline, or the authentication is relayed to another machine without cracking. |
| **`SYSVOL` share** | **GPP Passwords / Recon** | Every domain user can read `SYSVOL`. Historically, admins saved encrypted passwords inside Group Policy Preferences (`cpassword`), and scripts/configs there can still leak credentials. |
| **Backup Operators** | **Privilege Escalation / Dumping** | Since Backup Operators can bypass NTFS permissions, an attacker in this group can copy `SAM`, `SYSTEM`, and `ntds.dit` to extract password hashes. |
| **Delegation** | **ACL / RBCD Abuse** | Misconfigured delegation or over-privileged Helpdesk accounts let attackers reset passwords or take control of higher-privileged objects/computers. |
| **Trust Relationships** | **Cross-Domain / Forest Pivoting** | Compromising a child domain (`uk.thm.local`) can often be escalated to compromise the root domain (`thm.local`) and gain `Enterprise Admins`. |