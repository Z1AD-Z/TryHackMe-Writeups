# Day 12 — Race Conditions

<p align="center">
  <img src="screenshots/pic6.png" alt="Day 12 Completion Screen" width="700"/>
</p>

> **Event:** TryHackMe Advent of Cyber 2026
> **Room:** Race Conditions
> **Category:** Web Security
> **Status:** Completed

---

## 1. Overview

Day 12 covers **race conditions**, a concurrency flaw where multiple requests check and modify shared state at the same time before state updates are finalized. In the Wareville Incident Review Portal, concurrent requests against Report `#12` exposed how missing concurrency controls can allow duplicate investigation tokens to be issued.

### What I Practiced

* How race conditions arise from timing gaps during concurrent state changes
* Identifying state-changing HTTP requests (`POST /api/reports/12/issue-token`)
* Testing sequential vs. concurrent request behavior conceptually
* Why backend state enforcement is essential alongside AI-assisted recommendations
* Core defenses such as atomic operations, database locking, constraints, and idempotency

---

## 2. Walkthrough & Observations

### Portal & Sequential Testing

Opened the portal at `http://10.64.134.248` and reviewed high-risk **Report #12** (`Unprocessed`) along with the AI Incident Reviewer (`assist-only`, which recommends actions rather than enforcing rules).

<p align="center">
  <img src="screenshots/pic1.png" alt="Wareville Incident Review Portal Report #12" width="700"/>
</p>

<p align="center">
  <img src="screenshots/pic2.png" alt="High Risk Recommendation and Initial Token State" width="700"/>
</p>

Issuing a single token sequentially worked as expected (`Token issued: Yes`, one token `INV-12-TV9PA4` recorded, and repeat sequential attempts were rejected).

<p align="center">
  <img src="screenshots/pic3.png" alt="Single Token Issued Sequentially" width="700"/>
</p>

### Concurrent Request Testing & Impact

Sequential checks alone do not expose timing flaws because each request finishes its check-and-update cycle before the next starts. Sending simultaneous requests tests whether multiple requests pass the validation check before the backend marks the report as processed.

<p align="center">
  <img src="screenshots/pic4.png" alt="Running Concurrent Request Test Script" width="700"/>
</p>

When concurrent requests overlapped the check-and-update window, **Token History** recorded duplicate tokens (`10 tokens` under Report `12`) and revealed the room flag.

<p align="center">
  <img src="screenshots/pic5.png" alt="Duplicate Tokens Detected in Token History" width="700"/>
</p>


---

## 3. Root Cause & Prevention

A race condition happens here because checking for an existing token and recording the new token are not coordinated as a single indivisible step.

* **Atomic operations & transactions:** Perform validation and state updates together so concurrent requests cannot slip between them.
* **Database locking & uniqueness constraints:** Serialize access to the report record and enforce a one-token-per-report rule at the data layer.
* **Idempotency controls:** Ensure duplicate or retried requests for the same operation do not create extra resources.

---

## 4. Quick Recap

| Question | Answer |
|---|---|
| Flaw when concurrent requests access shared state simultaneously? | Race Condition |
| What makes a race condition possible? | timing |
| Expected tokens per report? | One |
| Token issuance HTTP method? | `POST` |
| Is the AI reviewer responsible for enforcement? | No — the backend must enforce security rules |
| Flag | `THM{one_token_too_many}` |

---

<p align="center">
  <b>Learn. Practice. Document.</b><br/>
  TryHackMe Advent of Cyber 2026 — Day 12
</p>
