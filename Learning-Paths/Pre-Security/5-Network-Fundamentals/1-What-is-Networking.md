# What is Networking?

Learner notes from my TryHackMe journey covering networking fundamentals, the structure of the Internet, private vs. public networks, IP addressing (IPv4 and IPv6), and MAC addresses.

---

## 1. Overview

In this room, I explored how computing devices connect and communicate across local and global networks, how the Internet links smaller networks together, and how devices are identified using IP and MAC addresses.

### Learning Objectives

By completing this room, I learned how to:

* Define what a network is in computing and recognize everyday networking examples.
* Understand how the Internet connects private networks into a global public network.
* Distinguish between IP addresses (IPv4/IPv6, private/public) and MAC addresses.
* Understand MAC address spoofing and how MAC-based access control works in public Wi-Fi scenarios.

---

## 2. What is Networking?

* **Core Concept:** A network consists of connected entities sharing data or resources—in computing, anywhere from **2 devices to billions** (laptops, smartphones, security cameras, traffic systems, and industrial sensors).
* **Cybersecurity Relevance:** Because modern infrastructure and everyday devices rely on interconnected networks, understanding how devices communicate and follow rules (protocols) is foundational to cybersecurity.

---

## 3. What is the Internet?

* **Structure:** The Internet is a massive network composed of countless smaller **private networks** interconnected through **public networks**.
* **Historical Milestones:**
  * **Late 1960s (ARPANET):** Funded by the U.S. Department of Defense; the earliest documented operational network.
  * **1989 (World Wide Web):** Invented by **Tim Berners-Lee**, turning the Internet into a global repository for storing and sharing information.

---

## 4. Identifying Devices on a Network

Devices rely on two primary identifiers to communicate reliably: an **IP address** (changeable, like a name) and a **MAC address** (hardware-tied, like a fingerprint).

### 4.1 IP Addresses (Private vs. Public & IPv4 vs. IPv6)

* **IP Address:** A numerical identifier divided into **four octets** (in IPv4) that uniquely identifies a host on a network at a given time (no two active devices on the same network can share an IP simultaneously).
* **Private vs. Public IP Addresses:**
  * **Private IP:** Identifies a device internally within a local/private network so local devices can communicate directly.
  * **Public IP:** Assigned by an Internet Service Provider (ISP) to identify the network when communicating across the Internet.

| Device Name | IP Address | IP Address Type |
|---|---|---|
| `DESKTOP-KJE57FD` | `192.168.1.77` | Private |
| `DESKTOP-KJE57FD` | `86.157.52.21` | Public |
| `CMNatic-PC` | `192.168.1.74` | Private |
| `CMNatic-PC` | `86.157.52.21` | Public |

* **IPv4 vs. IPv6:**
  * **IPv4:** Uses $2^{32}$ addresses (~4.29 billion), leading to address exhaustion as connected devices grew into the tens of billions.
  * **IPv6:** Uses $2^{128}$ addresses (340+ trillion-trillion-trillion) and modern methodologies to resolve IPv4 scarcity and improve routing efficiency.

### 4.2 MAC Addresses & Spoofing

* **MAC (Media Access Control) Address:** A 12-character hexadecimal identifier burned into a device's physical network interface card (NIC) at the factory, written in pairs separated by colons (e.g., `a4:c3:f0:85:ac:2d`).
  * **First 6 characters:** Identify the hardware manufacturer (OUI).
  * **Last 6 characters:** Unique device serial identifier.
* **MAC Spoofing:** A device can mimic another device's MAC address in software. Networks or firewalls that rely solely on MAC address allowlists (such as hotel or café captive portals) can be bypassed if an unauthorized device spoofs an approved MAC address.
* **Interactive Lab (Hotel Wi-Fi Simulation):**
  * Initially, the router drops Bob's packets (unpaid) while forwarding Alice's packets (paid) to the TryHackMe website.
  * Updating Bob's MAC address to match Alice's MAC address bypasses the router's MAC filter, allowing Bob's traffic through.

---

## 5. Conclusion

Networking connects devices across private and public boundaries using layered identifiers—**IP addresses** for logical network routing and **MAC addresses** for physical interface identification—while highlighting why trusting MAC addresses alone introduces security weaknesses like MAC spoofing.

**Learn. Practice. Document.**