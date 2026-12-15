# Intro to LAN

Learner notes from my TryHackMe journey covering Local Area Network (LAN) topologies, switches and routers, subnetting fundamentals, ARP, and DHCP.

---

## 1. Overview

In this room, I explored how local networks are structured and how devices discover and communicate with one another across a LAN—covering **LAN topologies**, **switches and routers**, **subnetting**, **ARP**, and **DHCP**.

### Learning Objectives

By completing this room, I learned how to:

* Compare **Star**, **Bus**, and **Ring** topologies along with their trade-offs, failure points, and scalability.
* Explain how **switches** (unicast forwarding via port mapping) and **routers** (inter-network routing and path redundancy) operate.
* Understand **subnetting** concepts, subnet masks, network addresses, host addresses, and default gateways.
* Trace how **ARP** resolves IP addresses to MAC addresses using request/reply messages and caches.
* Follow the **DHCP** four-step lease process (`Discover`, `Offer`, `Request`, `ACK`).

---

## 2. Introducing LAN Topologies & Core Networking Devices

A network **topology** describes the layout or design of how devices are connected within a network.

### 2.1 LAN Topologies Comparison

| Topology | How It Works | Strengths | Weaknesses / Failure Points |
|---|---|---|---|
| **Star** | Devices connect individually to a central device (such as a switch or hub). | Most common today; scalable as new devices are added; central hardware is typically robust. | Higher cost due to cabling and dedicated hardware; more maintenance and troubleshooting complexity as it scales; central device failure disconnects attached nodes. |
| **Bus** | Devices connect along a single shared **backbone cable**. | Easy and cost-effective to set up with minimal cabling/hardware. | Prone to bottlenecks when multiple devices transmit simultaneously; harder fault isolation; single point of failure if the backbone cable breaks. |
| **Ring (Token)** | Devices link directly in a loop, forwarding traffic around the ring (prioritizing their own outgoing data before forwarding others'). | Less prone to traffic bottlenecks; single-direction flow simplifies fault location. | Traversing multiple hops can be inefficient; a broken cable or failed device can disrupt the entire ring. |

### 2.2 Switches vs. Routers

* **Switch:** Aggregates Ethernet devices via ports (such as 4, 8, 16, 24, 32, or 64 ports) and tracks which device is on which port. Unlike a hub/repeater (which broadcasts out every port), a switch forwards packets only to the intended port, reducing unnecessary traffic.
* **Router:** Connects separate networks and forwards data between them (**routing**). Connecting switches and routers across multiple paths adds **redundancy** (reliability) so traffic can fail over if one path drops, even if a backup path takes slightly longer.

---

## 3. A Primer on Subnetting

**Subnetting** divides a larger network into smaller sub-networks (subnets)—similar to segmenting a network by organizational function (such as Accounting, Finance, or Human Resources) or isolating an internal staff network from a public café hotspot for **efficiency**, **security**, and **control**.

Like an IPv4 address, a **subnet mask** is a 32-bit (4-octet) value with octets ranging from `0` to `255`.

| IP Role | Purpose | Example (using `192.168.1.0` subnet) |
|---|---|---|
| **Network Address** | Identifies the start/existence of the subnet itself. | `192.168.1.0` |
| **Host Address** | Uniquely identifies an individual device within that subnet. | `192.168.1.100` |
| **Default Gateway** | The interface/device that routes traffic destined outside the local subnet (commonly `.1` or `.254`). | `192.168.1.254` |

---

## 4. ARP (Address Resolution Protocol)

Devices use both **IP addresses** and **MAC addresses**, and **ARP** maps an IP address to its corresponding MAC address on a local network:

1. **ARP Request:** Broadcast across the local network asking which host owns a target IP address and what its MAC address is.
2. **ARP Reply:** Sent back by the device owning that IP address with its MAC address.
3. **ARP Cache:** Each host maintains a local table/cache of observed IP-to-MAC mappings so it does not have to broadcast a request for every subsequent packet.

---

## 5. DHCP (Dynamic Host Configuration Protocol)

Rather than configuring IP addresses manually on every host, a **DHCP** server automatically assigns network configuration using a four-step exchange:

1. **DHCP Discover:** A newly connected client without a static IP broadcasts to locate available DHCP servers on the network.
2. **DHCP Offer:** The DHCP server responds with an available IP address offer.
3. **DHCP Request:** The client replies to confirm it wants the offered IP address.
4. **DHCP ACK:** The DHCP server acknowledges the lease completion, allowing the client to begin using the IP address.

---

## 6. Conclusion

Understanding LAN topologies, switch vs. router roles, subnetting boundaries, ARP resolution, and DHCP lease assignment builds the practical foundation for troubleshooting local networks and spotting misconfigurations or spoofing risks.

**Learn. Practice. Document.**