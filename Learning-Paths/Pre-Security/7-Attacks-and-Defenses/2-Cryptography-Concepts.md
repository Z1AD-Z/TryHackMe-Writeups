# Cryptography Concepts

Learner notes from my TryHackMe journey covering cryptography fundamentals, plaintext vs. ciphertext, keys and algorithms, symmetric vs. asymmetric encryption, certificates and HTTPS, and how cryptography fits into broader defense-in-depth.

---

## 1. Overview

In this room, I explored how **cryptography** protects confidentiality and integrity as data moves across untrusted networks—covering core terms (**plaintext**, **ciphertext**, **key**, **algorithm**), **symmetric encryption** (illustrated with the Caesar cipher and the key distribution problem), **asymmetric encryption** and **digital certificates**, and how real-world protocols like **HTTPS** combine both.

### Learning Objectives

By completing this room, I learned how to:

* Explain what cryptography is and why it matters for protecting confidentiality and integrity in transit.
* Distinguish **plaintext** from **ciphertext** with concrete examples.
* Define **keys** and **algorithms**, and explain why security relies on keeping keys secret rather than hiding the algorithm.
* Compare **symmetric** and **asymmetric** encryption using analogies (lockboxes vs. mailboxes) and technical trade-offs.
* Describe how asymmetric and symmetric encryption work together—alongside **Certificate Authorities (CAs)**—to secure **HTTPS** connections.

---

## 2. Core Cryptography Terms & Symmetric Encryption

Cryptography uses mathematical rules and secret keys to scramble readable data so unauthorized parties cannot read or tamper with it without authorization.

| Concept | Definition | Example / Analogy |
|---|---|---|
| **Plaintext** | Original, readable message or data. | `HELLO` or `Patient name: Alice Smith` (letter inside a box). |
| **Ciphertext** | Scrambled output that should appear like random nonsense without the key. | `KHOOR` or `Sdwlhqw qdph: Dolfh Vplwk` (locked box in transit). |
| **Key** | Secret value controlling encryption and decryption. | Metal key or shift value (e.g., `3` in a Caesar cipher). |
| **Algorithm** | Public procedure/rules defining how the key transforms data; security depends on keeping the key secret, not hiding the algorithm. | Lock mechanism or shift-by-`N` rule (real systems use strong algorithms like **AES**). |

### Caesar Cipher & Symmetric Encryption

* **Pattern:** $\text{Plaintext} + \text{Key} \xrightarrow{\text{Encryption}} \text{Ciphertext}$ and $\text{Ciphertext} + \text{Key} \xrightarrow{\text{Decryption}} \text{Plaintext}$.
* **Caesar Cipher Mechanics:** Shifts letters by a fixed key (e.g., shift `3` wraps `X → A`, `Y → B`, `Z → C`, turning `HELLO` into `KHOOR`). Easy to understand and fun in the *Secret Message Rescue* exercise, but trivial to brute-force (only 25 shifts) and never used for real security.
* **Symmetric Encryption Pros & Cons:** Uses the **same secret key** for encryption and decryption. It is **fast and efficient** for bulk data (files, disks, network streams), but suffers from the **key distribution problem**—sharing the secret key safely in the first place without sending it exposed or falling into an infinite loop of encrypting keys with more keys.

---

## 3. Asymmetric Encryption, Certificates, and HTTPS

**Asymmetric encryption** uses a mathematically linked **public key** (shareable openly) and **private key** (kept strictly secret by its owner):

* Data encrypted with a **public key** can only be decrypted by the matching **private key** (computational difficulty prevents deriving the private key from the public key on ordinary computers).
* **Mailbox Analogy:** Anyone can drop a letter into the public mail slot (public key), but only the owner with the private key can open the locked door to retrieve and read it.
* **Solving Key Distribution:** Bob keeps his private key secret and publishes his public key; Alice encrypts messages with Bob's public key, and Bob decrypts them with his private key without pre-sharing a secret over the wire.

### Symmetric vs. Asymmetric Comparison

| Feature | Symmetric Encryption | Asymmetric Encryption |
|---|---|---|
| **Keys Used** | One shared key for encryption and decryption | Two linked keys: public key and private key |
| **Key Sharing** | Both parties need the same secret key | Public key can be shared openly; private key stays secret |
| **Speed** | Very fast | Slower (used for small data / key setup) |
| **Primary Use** | Encrypting bulk data (files, session traffic) | Key exchange, authentication/signatures, digital certificates |
| **Analogy** | One key locks and unlocks a box | Street mailbox: anyone posts, only owner unlocks |

### How HTTPS Uses Both + Certificates

1. When visiting an HTTPS site (such as `https://google.com`), the browser requests the server's public key, which arrives inside a **digital certificate** stating the domain (`Issued to`), expiration window (`Valid from` / `Valid until`), and a digital signature from a **Certificate Authority (CA)** (`Issued by`).
2. The browser verifies that the certificate is signed by a trusted CA (preloaded in the browser/OS) and is valid/not expired or revoked before trusting the public key (visible via the address bar padlock / certificate viewer).
3. Both sides use asymmetric encryption to establish a shared secret safely, then switch to **fast symmetric encryption** for the rest of the session—a **hybrid approach** used across HTTPS, VPNs, and encrypted messaging.

---

## 4. Conclusion & Defense Context

Cryptography protects confidentiality and integrity, but it is one layer within a broader security posture alongside strong passwords, secure key storage, user awareness, regular updates, and monitoring/incident response—setting the stage for upcoming offensive and defensive security rooms (*Become a Hacker* and *Become a Defender*).

**Learn. Practice. Document.**