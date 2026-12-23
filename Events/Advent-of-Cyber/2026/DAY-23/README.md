<div align="center">

# Day 23 — Cloud Security
## AWS Identity and Access Management (IAM)

<p align="center">
  <img src="screenshots/pic1.png" alt="Day 23 — IAM Home Alone Completion Screen" width="700"/>
</p>

| Information | Details |
|:---:|:---:|
| **Platform** | TryHackMe |
| **Event** | Advent of Cyber 2026 |
| **Day** | 23 |
| **Topic** | AWS IAM and Cloud Security |
| **Category** | Cloud Security / Identity and Access Management |
| **Focus** | IAM Users, Policies, Roles, S3, and Lambda |

</div>

---

## 1. Introduction

Day 23 focuses on **AWS Identity and Access Management (IAM)** and the importance of controlling access to cloud resources.

In this challenge, McSkidy and Echo investigate Techo's compromised Power Plant infrastructure, which is managed through an AWS cloud environment.

The investigation begins with an existing temporary account and explores how IAM users, policies, and roles determine which resources and actions an identity can access.

The challenge introduces AWS role assumption, trust relationships, Amazon S3, and AWS Lambda.

The objective is to understand how cloud identities and permissions work together and how incorrectly configured access controls can expose critical infrastructure.

## 2. Learning Objectives

- Understand AWS Identity and Access Management (IAM).
- Identify IAM users, policies, and roles.
- Understand how AWS permissions are assigned.
- Understand the purpose of `sts:AssumeRole`.
- Explain IAM role assumption (Switch Role).
- Understand IAM role trust relationships.
- Explore access to Amazon S3 objects.
- Understand the AWS Lambda console Test feature.
- Recognize the importance of least-privilege access.

---

## 3. Key Concepts

### 3.1 AWS Identity and Access Management (IAM)

**IAM** is an AWS service used to manage identities and control access to AWS resources.

It allows administrators to determine:

- Who can access an AWS account.
- Which resources an identity can access.
- Which actions an identity is allowed to perform.
- Under what conditions access is permitted.

IAM is a fundamental component of AWS cloud security.

### 3.2 IAM Users

An IAM user represents an identity within an AWS account.

A user can receive permissions through:

- Policies attached directly to the user.
- Policies inherited through group membership.

An IAM user should only receive the permissions necessary to perform its assigned responsibilities.

### 3.3 IAM Policies

An IAM policy is a document that defines permissions.

It specifies which actions are allowed or denied and which AWS resources those permissions apply to.

An IAM policy generally contains:

| Element | Description |
|---|---|
| `Effect` | Specifies whether an action is allowed or denied. |
| `Action` | Defines the AWS operations covered by the policy. |
| `Resource` | Identifies the AWS resources affected. |
| `Principal` | Identifies who is trusted in a resource-based or trust policy. |
| `Condition` | Defines additional requirements for access. |

**Important:** Permissions should be limited to the specific actions and resources required.

### 3.4 IAM Roles

An IAM role is an AWS identity with a set of permissions that can be assumed temporarily by an authorized user, another role, or an AWS service.

Unlike an IAM user, a role does not have its own long-term password for direct login.

Roles are commonly used to provide temporary access without sharing permanent credentials.

### 3.5 Role Assumption — `sts:AssumeRole`

AWS Security Token Service (STS) allows an authorized identity to assume an IAM role.

The role assumption process provides temporary security credentials associated with the permissions of that role.

The `sts:AssumeRole` permission allows an identity to request access to an authorized role, subject to the role's trust policy and other applicable access controls.

**Key takeaway:** Having permission to request a role does not automatically mean that every role can be assumed. The target role must also trust the requesting identity.

### 3.6 Trust Relationships

A role's trust policy defines which identities or services are allowed to assume it.

A successful role assumption depends on the relevant permissions and the role's trust relationship.

This creates two important security considerations:

- The requesting identity must be authorized to assume the role.
- The role must trust the requesting identity.

**Key takeaway:** IAM permissions and trust relationships work together to control temporary access.

---

## 4. Investigation Walkthrough

### Task 1 — Introduction

McSkidy and Echo discover that Techo has locked down the Power Plant's cloud infrastructure.

McSkidy remembers an old temporary account that might still provide a way into the AWS environment.

The investigation uses an AWS Console environment provided by TryHackMe.

<p align="center">
  <img src="screenshots/pic2.jpg" alt="TryHackMe Cloud Information — AWS Environment Ready" width="700"/>
</p>

After launching the environment, sign in to the AWS Console using the provided IAM account ID and credentials (`058264557758`)[cite: 14]:

<p align="center">
  <img src="screenshots/pic3.png" alt="AWS Console IAM User Sign-In" width="700"/>
</p>

The main objective is to examine the available permissions and identify an authorized route to the required cloud resources.

### Task 2 — IAM Enumeration

The first stage introduces AWS IAM enumeration.

The IAM Console provides an overview of:

- IAM users.
- Group memberships.
- Attached policies.
- Assigned permissions.

Listing the IAM users reveals six accounts, including `echo`, `mcskidy`, `techo`, and the active temporary account `058264557758`[cite: 13]:

<p align="center">
  <img src="screenshots/pic4.png" alt="AWS IAM Users Enumeration" width="700"/>
</p>

Inspecting the attached customer-managed policy (`TempUserPolicy`) reveals permissions to inspect and assume `PowerPlantAuditRole` via **`sts:AssumeRole`**[cite: 16]:

<p align="center">
  <img src="screenshots/pic5.png" alt="TempUserPolicy JSON showing sts:AssumeRole on PowerPlantAuditRole" width="700"/>
</p>

This permission provides the possibility of obtaining temporary access through an authorized IAM role.

**Key takeaway:** Reviewing existing identities and their permissions helps establish which access paths are available within a cloud environment.

### Task 3 — Finding a Way Through IAM Roles

The next stage focuses on understanding IAM roles and their trust relationships.

Unlike ordinary users, roles are assumed temporarily by authorized identities.

Using **Switch Role** in the AWS Console, we assume `PowerPlantAuditRole` (Display name: `AuditRole`)[cite: 19]:

<p align="center">
  <img src="screenshots/pic6.png" alt="AWS Switch Role to PowerPlantAuditRole" width="700"/>
</p>

An important distinction is that a role's permissions determine what it can do, while its trust policy determines who can assume it.

**Key takeaway:** A role can provide access to additional AWS resources, but only when the required permissions and trust relationships are correctly configured.

### Additional Learning Objective — Amazon S3

Amazon Simple Storage Service (**S3**) is an AWS object-storage service.

It stores data as objects inside buckets.

An S3 bucket can contain:

- Documents.
- Images.
- Backups.
- Application files.
- Other stored objects.

Access to S3 resources is controlled through permissions and applicable bucket policies.

With `AuditRole` active, navigate to **Amazon S3** from the AWS Services menu[cite: 18]:

<p align="center">
  <img src="screenshots/pic7.png" alt="AWS Console Services Menu — Navigating to Amazon S3" width="700"/>
</p>

Opening the `wareville-powerplant-vault-058264557758` bucket reveals four text files: `ops-access.txt`, `password.txt`, `powerplant-status.txt`, and `techo-notes.txt`[cite: 17]:

<p align="center">
  <img src="screenshots/pic8.png" alt="S3 Bucket wareville-powerplant-vault-058264557758 Objects" width="700"/>
</p>

Inspecting the downloaded objects reveals two critical pieces of information:
- `password.txt` contains `TechoWasHere99`[cite: 21]
- `ops-access.txt` identifies `PowerPlantOpsRole` as the operational role for controlling the Power Plant systems[cite: 20]

<p align="center">
  <img src="screenshots/pic9.png" alt="password.txt contents revealing TechoWasHere99" width="700"/>
</p>

<p align="center">
  <img src="screenshots/pic10.png" alt="ops-access.txt contents revealing PowerPlantOpsRole" width="700"/>
</p>

Using this discovery, we switch roles again to **`PowerPlantOpsRole`** (Display name: `OpsRole`)[cite: 24]:

<p align="center">
  <img src="screenshots/pic11.png" alt="AWS Switch Role to PowerPlantOpsRole" width="700"/>
</p>

**Key takeaway:** Cloud storage permissions must be carefully restricted because exposed objects may contain sensitive information.

### Additional Learning Objective — AWS Lambda

AWS Lambda is a serverless computing service that allows developers to run code without managing the underlying server infrastructure.

A Lambda function executes in response to an event or an invocation.

With `OpsRole` active, opening **AWS Lambda → Event Functions** reveals the `PowerPlantUnlock` function[cite: 23]:

<p align="center">
  <img src="screenshots/pic12.png" alt="AWS Lambda Event Functions listing PowerPlantUnlock" width="700"/>
</p>

The AWS Lambda Console includes a **Test** feature that allows a function to be invoked using test event data. Creating a test event named `PowerPlantTest` with the recovered JSON payload (`{"password": "TechoWasHere99"}`) allows us to invoke the function[cite: 22]:

<p align="center">
  <img src="screenshots/pic13.png" alt="Lambda Test Event Configuration with Recovered Password" width="700"/>
</p>

Executing `PowerPlantTest` succeeds, unlocking all five Power Plant components and returning the final flag: **`THM{th3_f1n4l_sh0wd0wn}`**[cite: 25].

<p align="center">
  <img src="screenshots/pic14.png" alt="Lambda Execution Results — ACCESS GRANTED and Final Flag" width="700"/>
</p>

**Key takeaway:** Lambda functions are not isolated from cloud security risks. Their execution roles and resource permissions must also follow least privilege.

---

## 5. AWS IAM Security Model

The challenge introduces several components that work together to control cloud access.

| Component | Main responsibility |
|---|---|
| IAM User | Represents an identity in an AWS account. |
| IAM Group | Organizes users and their shared permissions. |
| IAM Policy | Defines allowed and denied actions. |
| IAM Role | Provides a set of permissions that can be assumed temporarily. |
| Trust Policy | Defines which identities can assume a role. |
| AWS STS | Provides temporary security credentials. |
| Amazon S3 | Provides object storage through buckets. |
| AWS Lambda | Runs serverless functions. |

---

## 6. Important AWS Security Concepts

### Identity-Based Policies

These policies are attached to identities such as IAM users, groups, and roles.

They define which AWS actions the identity is permitted or denied to perform.

### Resource-Based Policies

These policies are attached to resources, such as S3 buckets.

They define which identities can access the resource and under what conditions.

### Temporary Credentials

Temporary credentials are issued for a limited period and are commonly used when an identity assumes a role.

They help reduce the need to distribute permanent access credentials.

### Least Privilege

The principle of least privilege means granting an identity only the permissions necessary to perform its intended tasks.

For example, an account that only needs to read specific S3 objects should not automatically receive permissions to modify or delete every object in the account.

---

## 7. Defensive Lessons

This challenge highlights several important cloud security practices:

- Review IAM users and their permissions regularly.
- Remove unused accounts and credentials.
- Avoid unnecessarily broad IAM policies.
- Restrict role assumption to trusted identities.
- Review IAM trust relationships.
- Use temporary credentials where appropriate.
- Restrict S3 access to the required buckets and objects.
- Review Lambda execution-role permissions.
- Monitor unexpected identity and permission changes.
- Apply the principle of least privilege across the AWS environment.

**Core lesson:** Cloud security is not only about protecting login credentials. It is also about controlling what each identity can access and what actions it can perform.

---

## 8. Tools and References

| Resource | Purpose |
|---|---|
| [AWS IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html) | AWS identity and access management documentation |
| [AWS STS](https://docs.aws.amazon.com/STS/latest/APIReference/welcome.html) | Temporary security credentials and role assumption |
| [AWS IAM Policies](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies.html) | Understanding IAM permissions |
| [Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html) | AWS object storage |
| [AWS Lambda](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html) | Serverless computing documentation |
| [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html) | Cloud security and architecture principles |

---

## 9. Screenshots and Evidence

Screenshots collected during the investigation are stored in the `screenshots/` directory:

```text
DAY-23/
├── README.md
└── screenshots/
    ├── pic1.png
    ├── pic2.jpg
    ├── pic3.png
    ├── pic4.png
    ├── pic5.png
    ├── pic6.png
    ├── pic7.png
    ├── pic8.png
    ├── pic9.png
    ├── pic10.png
    ├── pic11.png
    ├── pic12.png
    ├── pic13.png
    └── pic14.png
```

---

## 10. Conclusion

Day 23 demonstrates how AWS identities, permissions, and trust relationships influence access to cloud infrastructure.

Through this challenge, I explored IAM users, policies, roles, temporary credentials, and the relationship between role permissions and trust policies.

The challenge also introduces the importance of protecting resources such as Amazon S3 buckets and AWS Lambda functions.

The main lesson is that cloud security depends on controlling identities, permissions, and resource access through carefully designed access policies.

---

<div align="center">

**Learn. Practice. Document.**

</div>
