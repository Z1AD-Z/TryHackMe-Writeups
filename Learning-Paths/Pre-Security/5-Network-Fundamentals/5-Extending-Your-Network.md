# Extending Your Network

Learner notes from my TryHackMe journey covering port forwarding, stateful and stateless firewalls, VPN fundamentals and protocols, and LAN networking devices (routers, Layer 2/3 switches, and VLANs).

---

## 1. Overview

In this room, I explored how networks are safely connected, exposed, and segmented—covering **port forwarding**, **firewalls**, **Virtual Private Networks (VPNs)**, and **routers, switches, and VLANs**.


### Learning Objectives

By completing this room, I learned how to:

* Explain how **port forwarding** exposes internal services to external networks and how it differs from firewall filtering.
* Compare **stateful** and **stateless** firewalls and the packet attributes used to permit or deny traffic.
* Understand **VPN** tunnels, privacy/anonymity benefits, and protocols (`PPP`, `PPTP`, and `IPSec`).
* Distinguish between **routers** (Layer 3), **Layer 2 switches**, **Layer 3 switches**, and **VLANs**.

---

## 2. Introduction to Port Forwarding

Without port forwarding, an internal service—such as a web server at `192.168.1.10` listening on port `80`—is accessible only to hosts on the same local network (**intranet**).

* **How It Works:** Configured on the network's **router**, port forwarding maps an external port on the network's public IP address (e.g., `82.62.51.70`) to an internal host and port so external users on the Internet can reach that specific service.
* **Port Forwarding vs. Firewalls:** Port forwarding opens/routes specific ports to an internal host, whereas a **firewall** inspects traffic and decides whether packets are permitted to traverse those ports.

---

## 3. Firewalls 101

A **firewall** acts as border security for a network, inspecting packets to permit or deny inbound and outbound traffic based on rules such as:

* **Source address:** Where the traffic originates.
* **Destination address:** Where the traffic is headed.
* **Port:** Which service port is targeted (e.g., port `80`).
* **Protocol:** Which transport protocol is used (`TCP`, `UDP`, or both).

Firewalls range from dedicated enterprise hardware and home routers to host/network software such as **Snort**, and fall into two primary inspection categories:

| Firewall Category | How It Works | Trade-Offs & Use Cases |
|---|---|---|
| **Stateful** | Tracks the full state of a connection rather than isolated packets, dynamically evaluating device behavior across the session. | Consumes more system resources; can block an entire offending host if a connection turns bad. |
| **Stateless** | Evaluates each individual packet independently against a static rule set. | Very lightweight and fast; only as effective as exact configured rules, making it well-suited for handling high-volume floods (such as DDoS traffic). |

---

## 4. VPN Basics

A **Virtual Private Network (VPN)** creates an encrypted communication path (**tunnel**) over the Internet so devices on separate networks—such as two branch offices or a remote learner connecting to TryHackMe's lab network—can communicate as if they were on the same private network.

### 4.1 Key Benefits

* **Connecting Geographically Separate Networks:** Lets remote offices or users securely reach internal servers and resources across locations.
* **Privacy:** Encrypts traffic between endpoints to protect against sniffing, especially on untrusted public Wi-Fi.
* **Anonymity:** Hides traffic contents from ISPs and intermediaries (though actual anonymity still depends on whether the VPN provider logs user activity).
* **TryHackMe Lab Access:** Connects learners to vulnerable target machines without exposing those machines directly to the public Internet or triggering ISP abuse alerts.

### 4.2 VPN Technologies

| Technology | Role & Characteristics |
|---|---|
| **PPP** *(Point-to-Point Protocol)* | Handles authentication and encryption using a private key and public certificate (similar to SSH); non-routable on its own and used underneath PPTP. |
| **PPTP** *(Point-to-Point Tunneling Protocol)* | Encapsulates PPP traffic so it can traverse external networks; easy to set up and widely supported, but offers weak encryption compared to modern alternatives. |
| **IPSec** *(Internet Protocol Security)* | Encrypts traffic directly within the IP framework; harder to configure, but delivers strong encryption and broad device support. |

---

## 5. LAN Networking Devices & VLANs

### 5.1 Routers (Layer 3)

* **Role:** Connect separate networks and forward packets between them (**routing**) at **Layer 3** of the OSI model, often providing a web or console interface for configuring port forwarding and firewall rules.
* **Path Selection:** When multiple paths exist between networks, routing protocols choose the best path based on metrics such as shortest path, reliability, and link medium speed (e.g., copper vs. fiber).

### 5.2 Switches (Layer 2 & Layer 3) and VLANs

* **Layer 2 Switch:** Connects multiple devices (typically 3 to 63 Ethernet ports) and forwards frames strictly within the local network using destination **MAC addresses**.
* **Layer 3 Switch:** Performs Layer 2 frame switching while also supporting Layer 3 IP routing between subnets (such as `192.168.1.1` and `192.168.2.1`).
* **VLAN (Virtual Local Area Network):** Logically segments devices connected to the same physical switch into isolated virtual networks. For example, **Sales** and **Accounting** can share the same switch and both reach the Internet while being prevented from communicating directly with one another, improving internal network security.

---

## 6. Conclusion

Port forwarding, firewalls, VPNs, routers, Layer 2/3 switches, and VLANs work together to control both **external connectivity** (safely exposing services or tunneling remote access) and **internal segmentation** across modern networks.

**Learn. Practice. Document.**