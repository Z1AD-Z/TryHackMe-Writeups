# Day 15 — Network Traffic Analysis with Wireshark

<p align="center">
  <img src="screenshots/pic1.png" alt="Day 15 — Who Turned Out the Lights? Completion Screen" width="700"/>
</p>

> **Event:** TryHackMe Advent of Cyber 2026
> **Room:** Network Traffic Analysis
> **Category:** Defensive Security / Network Analysis
> **Tools:** Wireshark
> **Focus:** Packet Analysis, PCAP Investigation, HTTP, Network Forensics
> **Status:** Completed

---

## 1. Overview

Day 15 focuses on **Network Traffic Analysis** and how security analysts use Wireshark to investigate suspicious network communications.

During the investigation of the Wareville blackout, McSkidy discovers a packet capture containing network activity recorded shortly before the town lost power.

The objective is to examine this captured traffic, identify the communications associated with the GET Bandits, and follow the evidence to understand how the attack was carried out.

Using Wireshark, I explored how to inspect packets, apply display filters, follow HTTP conversations, and examine request headers.

### Learning Objectives

By completing this room, I learned how to:

- Explain what network packets and packet captures are.
- Understand source and destination IP addresses.
- Recognize common network protocols such as HTTP, DNS, and TCP.
- Open and navigate packet captures using Wireshark.
- Read the packet list and packet details panes.
- Apply Wireshark display filters to isolate relevant traffic.
- Follow HTTP streams to reconstruct conversations.
- Inspect User-Agent and Authorization headers.
- Understand Base64 encoding and why it is not encryption.
- Investigate suspicious communications using packet-level evidence.

### Prerequisites

No advanced networking knowledge or command-line experience is required.

The investigation is performed through Wireshark's graphical interface.

---

## 2. Understanding Network Traffic

Network traffic refers to the data exchanged between devices over a network.

Whenever two computers communicate, information is transmitted through small units called **packets**.

### 2.1 What Is a Packet?

A packet is a formatted unit of data transmitted across a network.

A useful analogy is an envelope containing a message.

Like an envelope, a network packet contains information about where it came from and where it is going, together with the data being transmitted.

A large file or web page is usually divided into multiple packets before transmission and reassembled at the destination.

This is important during network investigations because communications between an attacker and a target system can leave traces in captured packets.

### 2.2 IP Addresses

An IP address identifies a device or network interface within an IP network.

It helps determine where network traffic originates and where it is being sent.

For example:

```text
10.87.45.2
```

When investigating a packet, two important fields are:

| Field | Description |
|---|---|
| Source IP | The IP address that sent the packet. |
| Destination IP | The IP address receiving the packet. |

Identifying these addresses helps analysts understand which systems are communicating.

### 2.3 Network Protocols

Devices use protocols to communicate according to agreed rules and formats.

Some important protocols include:

| Protocol | Purpose |
|---|---|
| HTTP | Transfers web requests and responses. |
| DNS | Resolves domain names into IP addresses. |
| TCP | Provides reliable, connection-oriented data transmission. |

Wireshark identifies the protocols associated with captured packets and displays them in the packet list.

This makes it easier to identify the type of communication without manually examining raw packet data.

### 2.4 What Is a PCAP?

A **packet capture**, commonly called a PCAP, is a file containing packets recorded from a network interface or monitoring point during a particular period.

It provides a record of observed network communications that analysts can investigate later.

Packet captures are useful for:

- Investigating suspicious connections.
- Identifying communicating systems.
- Inspecting network protocols.
- Reconstructing conversations.
- Detecting unusual communication patterns.
- Supporting incident response and forensic investigations.

The capture used in this challenge contains network activity recorded shortly before Wareville's blackout.

---

## 3. Getting Started with Wireshark

### 3.1 Introduction to Wireshark

**Wireshark** is a network protocol analyzer used to capture and inspect network traffic.

It allows analysts to examine individual packets, identify protocols, inspect communication details, and reconstruct network conversations.

It is widely used in:

- Network troubleshooting.
- Security monitoring.
- Incident response.
- Network forensics.
- Protocol analysis.

### 3.2 Opening the Training Capture

The first practical exercise uses a training packet capture.

The file is located inside the `artefacts` directory:

```text
training.pcapng
```

Open the file using Wireshark.

Once loaded, the interface displays three main sections.

### 3.3 The Three Main Panes

| Pane | Description |
|---|---|
| Packet List | Displays captured packets, usually one row per packet. |
| Packet Details | Shows the protocol layers and decoded information for the selected packet. |
| Packet Bytes | Displays the raw hexadecimal and ASCII representation of the packet data. |

The packet list is where most of the initial investigation takes place.

Selecting a packet allows the analyst to inspect its protocol information in the packet details pane.

The packet bytes pane provides a lower-level view when examining raw packet contents is necessary.

### 3.4 Understanding Packet List Columns

The packet list contains several useful columns:

| Column | Description |
|---|---|
| No. | Packet number within the capture. |
| Time | Time associated with the captured packet. |
| Source | Sender's IP address. |
| Destination | Receiver's IP address. |
| Protocol | Protocol identified by Wireshark. |
| Info | A short summary of the packet's activity. |

These columns provide an initial overview of communications before examining individual packets.

---

## 4. Filtering Network Traffic

A packet capture can contain thousands of packets.

Inspecting every packet manually would be inefficient, especially when most of the traffic is unrelated to the investigation.

Wireshark provides **display filters** that allow analysts to focus on specific protocols, addresses, and requests.

### 4.1 Filtering HTTP Traffic

To display only HTTP packets, enter the following expression in the display filter bar:

```text
http
```

Press Enter to apply it.

A valid display filter is indicated by a green background.

The packet list is then reduced to HTTP traffic.

This allows analysts to focus on web requests and responses without being distracted by unrelated protocols.

### 4.2 Filtering Specific HTTP Requests

Wireshark also supports more specific filters.

For example:

```text
http.request.uri == "/login"
```

This filter displays HTTP requests whose URI is exactly `/login`.

It is useful when investigating authentication activity.

### Difference Between Display Filters and Capture Filters

| Display Filter | Capture Filter |
|---|---|
| Applied to packets after they have been captured or loaded. | Determines which packets are captured in the first place. |
| Does not delete packets from the original capture. | Can prevent unrelated packets from being recorded. |
| Used to narrow down an existing investigation. | Used when collecting traffic. |

In this challenge, the filters are used to investigate an already existing packet capture.

---

## 5. Following an HTTP Stream

A single packet often represents only part of a communication.

For example, an HTTP request and its corresponding response may be represented by multiple packets.

Wireshark provides **Follow HTTP Stream** to reconstruct the conversation into readable text.

### How to Follow an HTTP Stream

1. Apply the `http` display filter.
2. Select an HTTP request in the packet list.
3. Right-click the selected packet.
4. Choose **Follow**.
5. Select **HTTP Stream**.

Wireshark opens a new window containing the reconstructed HTTP conversation.

Depending on the communication, it can display:

- HTTP requests.
- HTTP responses.
- Request headers.
- Response headers.
- Transmitted application data.

This feature is useful because it allows analysts to examine the full exchange instead of interpreting individual packets separately.

### Reading the HTTP Response

HTTP responses may contain HTML content.

For example:

```html
<title>Example Page</title>
```

The title identifies the page name and can provide useful information during an investigation.

---

## 6. Analyzing HTTP Headers

HTTP messages contain headers that provide additional information about a request or response.

Two important headers explored in this challenge are `User-Agent` and `Authorization`.

### 6.1 User-Agent Header

The `User-Agent` header identifies the client software making an HTTP request.

A normal browser might send a value similar to:

```http
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36
```

This information can help analysts identify the software responsible for a request.

During an investigation, an unusual or unexpected User-Agent value may help distinguish suspicious traffic from normal browser activity.

However, User-Agent values can be modified or spoofed, so they should not be treated as definitive proof of an attacker's identity.

### 6.2 Authorization Header

The `Authorization` header carries authentication information used by a client when accessing a protected resource.

In the training exercise, the header contains Base64-encoded credentials.

To inspect it:

1. Apply the following display filter:

```text
http.request.uri == "/login"
```

2. Locate the successful login request.
3. Select the packet.
4. Expand **Hypertext Transfer Protocol** in the packet details pane.
5. Locate and expand the `Authorization` header.
6. Inspect the decoded credentials displayed by Wireshark.

This demonstrates how authentication information can be exposed through captured HTTP traffic.

---

## 7. Understanding Base64 Encoding

Base64 is an encoding scheme used to represent binary data using printable characters.

It is frequently used to transport data in contexts such as HTTP headers.

An important distinction:

**Base64 is not encryption.**

It does not protect information using a secret key and does not provide confidentiality.

If someone obtains a Base64-encoded value, it can be decoded without knowing a password or encryption key.

### Encoding vs Encryption

| Encoding | Encryption |
|---|---|
| Changes the representation of data. | Protects information using cryptographic algorithms. |
| Does not require a secret key. | Uses cryptographic keys. |
| Can be reversed without authentication. | Requires the appropriate decryption key. |
| Base64 is an example. | AES is an example. |

### Security Implication

Credentials transmitted over unencrypted HTTP may be visible to anyone who can capture and inspect the relevant network traffic.

HTTPS protects HTTP communications using TLS encryption, making application content unreadable to a passive observer who does not possess the necessary decryption material.

Therefore, sensitive authentication information should never be transmitted over unencrypted HTTP.

---

## 8. Practical Investigation: The Wareville Blackout

The final practical exercise investigates the packet capture recorded before Wareville lost power.

### 8.1 Opening the Blackout Capture

The investigation file is:

```text
blackout.pcapng
```

It is located inside the `artefacts` directory.

Open it using Wireshark.

The interface and investigation workflow remain the same as the training capture.

### 8.2 Investigation Methodology

The following workflow provides a structured approach to investigating the captured traffic:

**Step 1 — Identify Relevant Protocols**

Apply the HTTP display filter:

```text
http
```

Review the available HTTP requests and responses.

**Step 2 — Examine Suspicious Requests**

Inspect the packet list for unusual HTTP requests, destinations, or communication patterns.

**Step 3 — Follow Relevant Conversations**

Use:

```text
Right-click packet → Follow → HTTP Stream
```

Examine the reconstructed conversation to understand what was transmitted.

**Step 4 — Inspect Request Headers**

Review important headers, including:

- `User-Agent`
- `Authorization`

Look for unusual client information and authentication activity.

**Step 5 — Correlate the Evidence**

Compare the source and destination IP addresses, request details, headers, and repeated communication patterns.

Do not rely on a single indicator when drawing conclusions.

### 8.3 Investigation Findings

Findings verified directly from `blackout.pcapng` (`tcp.stream eq 12`):

| Evidence | Finding |
|---|---|
| Suspicious source IP | `10.10.4.x` (internal client initiating check-ins) |
| Destination IP / Host | `203.0.113.66:8080` |
| Relevant HTTP request | `GET /checkin?id=6 HTTP/1.1` |
| User-Agent | `GET-Bandits/1.0` |
| Server response | `HTTP/1.0 200 OK` (`BaseHTTP/0.6 Python/3.12.3`) |
| Recovered flag | `THM{gr1d_g03s_d4rk_1n_w4r3v1ll3}` |
| Final investigation result | Confirmed command-and-control check-in traffic linked to the GET Bandits |

<p align="center">
  <img src="screenshots/pic2.png" alt="Wireshark Follow HTTP Stream (tcp.stream eq 12) in blackout.pcapng Showing GET-Bandits User-Agent and Flag" width="700"/>
</p>

---

## 9. Key Concepts and Takeaways

| Concept | Key Takeaway |
|---|---|
| Packet | A formatted unit of data transmitted across a network. |
| IP Address | Identifies a device or network interface. |
| Source IP | Identifies where a packet originated. |
| Destination IP | Identifies where a packet is going. |
| HTTP | Protocol used for web communication. |
| DNS | Resolves domain names into IP addresses. |
| TCP | Provides reliable, connection-oriented communication. |
| PCAP | A file containing captured network packets. |
| Wireshark | Tool used to analyze network protocols and packets. |
| Display Filter | Narrows down the packets shown in Wireshark. |
| Follow HTTP Stream | Reconstructs an HTTP conversation. |
| User-Agent | Identifies the client software making a request. |
| Authorization | HTTP header carrying authentication information. |
| Base64 | Encoding scheme that does not provide encryption. |

### What I Learned

Through this challenge, I learned how packet captures provide valuable evidence for investigating network activity.

I also gained practical experience using Wireshark to filter HTTP traffic, inspect packet details, reconstruct conversations, and examine authentication-related headers.

One important lesson is that network communications can expose sensitive information when they are not properly protected.

Understanding packet-level activity is therefore an essential skill for security analysts, especially when investigating suspicious communications and responding to security incidents.

---

## 10. Screenshots

Screenshots documenting the Wireshark investigation and room completion are stored in the `screenshots/` directory.

```text
DAY-15/
├── README.md
└── screenshots/
    ├── pic1.png
    └── pic2.png
```

---

## 11. Conclusion

Day 15 provided a practical introduction to network traffic analysis using Wireshark.

Starting with basic packet concepts, I explored how to open packet captures, identify protocols, filter HTTP traffic, follow conversations, and inspect request headers.

The challenge demonstrated how packet-level evidence can reveal important details about network communications and support security investigations.

The main lesson is that network traffic contains valuable information. Knowing how to capture, filter, and interpret it is an essential part of network defense and digital forensics.

**Learn. Practice. Document.**

---

