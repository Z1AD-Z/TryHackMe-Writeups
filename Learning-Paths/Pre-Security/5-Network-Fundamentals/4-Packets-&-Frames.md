# Packets & Frames

Learner notes from my TryHackMe journey covering Layer 2 frames vs. Layer 3 packets, IP/TCP/UDP headers, encapsulation and decapsulation, the TCP three-way handshake and connection teardown, and stateless UDP communication.

---

## 1. Overview

In this room, I explored how data is broken into smaller units for efficient network transport and how **packets** and **frames** differ across OSI/TCP-IP layers—focusing on **IP headers**, **TCP** (connection setup, sequence/acknowledgement numbers, and teardown), and **UDP** (stateless, low-overhead delivery).


### Learning Objectives

By completing this room, I learned how to:

* Distinguish between **packets** (Layer 3 / Internet) and **frames** (Layer 2 / Data Link) and understand encapsulation and decapsulation.
* Identify key IP, TCP, and UDP header fields and their roles in routing, integrity, and port addressing.
* Trace the **TCP three-way handshake** (`SYN`, `SYN/ACK`, `ACK`), sequence number increments, and connection closure (`FIN` / `RST`).
* Compare **TCP** and **UDP** trade-offs and see how stateless UDP behaves without acknowledgements.

---

## 2. Packets vs. Frames & Encapsulation

Splitting data into smaller units—such as breaking a large file or image into multiple packets and reassembling them at the destination—reduces network bottlenecks compared to sending large blocks all at once.

* **Packet (Layer 3 — Network / Internet):** Contains network-layer addressing and control information (such as an IP header) along with the payload.
* **Frame (Layer 2 — Data Link):** Encapsulates the packet and adds link-layer details such as **MAC addresses**—like a postal envelope carrying an inner letter, where stripping/opening outer layers as data moves or arrives is **encapsulation** (and its reverse, **decapsulation**).

### Notable IP Packet Headers

| Header | Purpose |
|---|---|
| **Time to Live (TTL)** | Sets an expiry timer so undeliverable packets do not loop or clog the network indefinitely. |
| **Checksum** | Supports integrity checking; if data changes in transit, the calculated value mismatches and indicates corruption. |
| **Source Address** | IP address of the sending device so responses/data know where to return. |
| **Destination Address** | IP address of the target/next-hop destination. |

---

## 3. TCP/IP (The Three-Way Handshake & Teardown)

The **TCP/IP model** maps networking into four layers: **Application**, **Transport**, **Internet**, and **Network Interface**, adding headers during encapsulation and removing them during decapsulation.

**TCP (Transmission Control Protocol)** is **connection-based**: a client and server establish a connection first so TCP can guarantee integrity, ordering, and flow synchronization—at the cost of higher overhead and slower speed than UDP, plus holding resources until closed.

### Key TCP Headers

| Header | Purpose |
|---|---|
| **Source Port** | Ephemeral/randomly chosen port (from unused ports in `0–65535`) on the sender. |
| **Destination Port** | Service/application port on the remote host (e.g., port `80` for HTTP), not chosen at random. |
| **Source IP / Destination IP** | Sender and target IP addresses. |
| **Sequence Number** | Initial random number assigned to transmitted data so segments can be reordered by incrementing (`+ 1`). |
| **Acknowledgement Number** | Tracks received data and advances the sequence count (typically sequence number `+ 1`). |
| **Checksum** | Mathematical integrity check to detect corrupted TCP data. |
| **Data** | Payload bytes being transmitted. |
| **Flag** | Controls connection state and behavior during handshakes and teardown. |

### Handshake, Data Transfer, and Closing Messages

| Stage / Flag | Role in TCP Communication |
|---|---|
| **SYN** | Initial client packet sent to start a connection and synchronize sequence numbers. |
| **SYN/ACK** | Server response acknowledging the client's `SYN` and supplying its own synchronization sequence. |
| **ACK** | Acknowledges received packets/sequences from either client or server. |
| **DATA** | Carries application payload bytes once the connection is established. |
| **FIN** | Cleanly initiates and completes closing an active TCP connection to free resources. |
| **RST** | Abruptly terminates communication (last resort when an error, fault, or resource issue occurs). |

### Sequence Number Progression Example

1. **Client → Server (`SYN`):** Client sends its Initial Sequence Number (ISN), e.g., `0`.
2. **Server → Client (`SYN/ACK`):** Server sends its ISN (e.g., `5,000`) and acknowledges the client's `0`.
3. **Client → Server (`ACK`):** Client acknowledges `5,000` and increments its sequence (`ISN + 1`: `0 + 1 = 1`, continuing `1 + 1 = 2`, `2 + 1 = 3` as subsequent segments advance).

---

## 4. UDP/IP

**UDP (User Datagram Protocol)** is **stateless**: there is no three-way handshake, no connection reservation, no delivery guarantee, and no acknowledgement per packet. It is much faster and simpler than TCP, making it well-suited for latency-sensitive or loss-tolerant traffic (such as video streaming or voice chat) while leaving send-rate control to the application.

### Shared Header Fields Covered

| Header | Purpose |
|---|---|
| **Time to Live (TTL)** | Limits packet lifetime so lost/undeliverable packets expire rather than looping. |
| **Source Address / Destination Address** | Sender and receiver IP addresses. |
| **Source Port / Destination Port** | Sender port (randomly selected unused port from `0–65535`) and destination service port (e.g., `80`). |
| **Data** | Payload bytes carried by the datagram. |

---

## 5. Conclusion

Comparing **packets vs. frames** and **TCP vs. UDP** clarifies how networks balance reliability, ordering, and speed—using connection-oriented TCP with sequence tracking and handshakes for integrity-critical traffic, and stateless UDP for fast, lightweight delivery.

**Learn. Practice. Document.**