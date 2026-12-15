# OSI Model

Learner notes from my TryHackMe journey covering the seven-layer Open Systems Interconnection (OSI) model, encapsulation, and the roles of Layers 1 through 7.

---

## 1. Overview

The **OSI (Open Systems Interconnection) model** is a seven-layer networking framework (ordered from Layer 7 down to Layer 1) that standardizes how networked devices send, receive, and interpret data regardless of differing hardware designs or software implementations. As data passes through each layer, layer-specific processes occur and information is added in a process called **encapsulation**.

### Learning Objectives

By completing this room, I learned how to:

* Explain what the OSI model is, why standardization matters, and how encapsulation works across layers.
* Identify the core responsibilities of Layer 1 (Physical), Layer 2 (Data Link), Layer 4 (Transport), Layer 5 (Session), Layer 6 (Presentation), and Layer 7 (Application).
* Compare **TCP** and **UDP** at the Transport layer, including reliability trade-offs and typical use cases.


---

## 2. OSI Layers Covered

### 2.1 Layer 1 — Physical

* **Focus:** Physical networking hardware and raw signal transmission.
* **How It Works:** Transfers binary data (`1`s and `0`s) via physical media and signals—such as electrical signals over Ethernet cables connecting devices.

### 2.2 Layer 2 — Data Link

* **Focus:** Physical addressing and framing data for local transmission.
* **How It Works:** Takes packets from the Network layer (carrying the remote target's IP address) and attaches the receiving endpoint's physical **MAC (Media Access Control) address** burned into its **Network Interface Card (NIC)** at the factory. While MAC addresses cannot be changed permanently, they can be spoofed, and physical addressing directs delivery across the link while formatting data appropriately for transmission.

### 2.3 Layer 4 — Transport

Layer 4 governs end-to-end data delivery using either **TCP** or **UDP**, depending on application requirements:

| Protocol | Advantages | Disadvantages | Typical Use Cases |
|---|---|---|---|
| **TCP** *(Transmission Control Protocol)* | Guarantees accuracy and ordering via error checking and reassembly; synchronizes endpoints to help prevent flooding. | Maintains a connection while sending/receiving; missing chunks block usability of the affected data; slow links can bottleneck; slower due to reliability overhead. | File sharing, web browsing, email (where complete, accurate data is required). |
| **UDP** *(User Datagram Protocol)* | Much faster with minimal overhead; leaves send-rate control flexible for application developers. | No delivery guarantee, error checking, or device synchronization; unstable links degrade quality without a reserved connection. | Device discovery (ARP, DHCP) and streaming (e.g., video where occasional lost packets appear as brief pixelation). |

### 2.4 Layer 5 — Session

* **Focus:** Establishing, maintaining, and closing communication sessions.
* **How It Works:** Operates after Presentation-layer formatting to open and keep a session alive while the connection is active, close idle or lost connections, and isolate traffic strictly within unique sessions. Sessions can also use **checkpoints** so only newer data needs retransmission if data is lost, saving bandwidth.

### 2.5 Layer 6 — Presentation

* **Focus:** Data translation, standardization, and security formatting.
* **How It Works:** Translates data between the Application layer and lower layers so different software implementations (such as distinct email clients) can exchange and display content consistently. Security mechanisms such as encryption (for example, HTTPS on secure websites) also occur at this layer.

### 2.6 Layer 7 — Application

* **Focus:** User-facing network rules, protocols, and interfaces.
* **How It Works:** Defines how users and applications interact with transmitted/received data through GUIs or protocols—including web browsers, email clients, file transfer tools like **FileZilla**, and **DNS** (translating domain names into IP addresses).

---

## 3. Conclusion

The OSI model breaks network communication into clear layers—from physical signals and MAC addressing up through transport reliability, session management, data translation/encryption, and application protocols—making troubleshooting and protocol analysis far more structured.

**Learn. Practice. Document.**