<div align="center">

# Day 20 — Network Reconnaissance
## A Knock Before Christmas

<p align="center">
  <img src="screenshots/pic1.png" alt="Day 20 — Casing the Joint Completion Screen" width="700"/>
</p>

| Information | Details |
|:---:|:---:|
| **Platform** | TryHackMe |
| **Event** | Advent of Cyber 2026 |
| **Day** | 20 |
| **Topic** | Network Reconnaissance |
| **Category** | Offensive Security / Network Security |
| **Focus** | Nmap, TCP/UDP Scanning, Service Detection, and Port Knocking |

</div>

---

## 1. Introduction

Day 20 focuses on **Network Reconnaissance**, an important stage of penetration testing that involves identifying accessible systems, discovering exposed services, and understanding a target's network attack surface.

In this challenge, McSkidy investigates Techo's compromised power-grid server to discover a hidden control channel used by the GET Bandits.

The investigation introduces different network reconnaissance techniques, including TCP and UDP port scanning, service version detection, banner grabbing, and port knocking.

The objective is to identify the available services, gather information about the network environment, and understand how a restricted service can become accessible through an authorized sequence.

## 2. Learning Objectives

- Understand the fundamentals of network port scanning.
- Perform basic TCP port enumeration.
- Understand the purpose of scanning all TCP ports.
- Identify services and versions running on open ports.
- Understand banner grabbing using Netcat.
- Explain the differences between TCP and UDP scanning.
- Understand how port knocking works.
- Interpret open, closed, and filtered port states.

---

## 3. Key Concepts

### 3.1 What Is Port Scanning?

Port scanning is a network reconnaissance technique used to identify accessible ports and the services associated with them.

A port acts as a communication endpoint for a network service.

For example:

| Port | Common service |
|---|---|
| 22 | SSH |
| 80 | HTTP |
| 443 | HTTPS |
| 3000 | Application-specific service |
| 8080 | Alternative HTTP / Proxy |

Port scanning helps security analysts and penetration testers understand which network services are exposed.

### 3.2 Nmap — Network Mapper

**Nmap** is a widely used network discovery and security auditing tool.

It can help identify:

- Open network ports.
- Running services.
- Service versions.
- Host availability.
- Potentially exposed network services.

A default TCP scan examines the most commonly used TCP ports, while a full-port scan covers the complete TCP port range.

**Key takeaway:** A default scan is a useful starting point, but it does not necessarily reveal every service running on a target.

### 3.3 TCP Port States

During a scan, Nmap can report different port states.

| State | Meaning |
|---|---|
| **Open** | A service is listening and accepting connections. |
| **Closed** | The port is reachable, but no service is listening. |
| **Filtered** | A firewall or network filtering mechanism prevents Nmap from determining whether the port is open or closed. |

A filtered port deserves further investigation because it may indicate a restricted service.

### 3.4 Service and Version Detection

An open port does not automatically reveal which software is running behind it.

Service and version detection help identify:

- The application or service name.
- The software version.
- Information useful for identifying outdated components.

In this challenge, the management service exposed its identity as:

**GridManager 1.6.1**

Identifying software versions is important because outdated services may contain known security weaknesses.

### 3.5 Banner Grabbing

Banner grabbing is the process of connecting to a network service and examining the information it reveals.

Services may disclose:

- Application names.
- Software versions.
- Welcome messages.
- Configuration details.
- Other useful identification information.

The challenge introduces **Netcat (`nc`)** as a tool for interacting with network services and inspecting their responses.

**Key takeaway:** Service banners can expose information that is not immediately visible through a basic port scan.

---

## 4. TCP vs UDP Scanning

TCP and UDP are two different transport-layer protocols.

### 4.1 TCP — Transmission Control Protocol

TCP is connection-oriented and establishes a connection before exchanging application data.

TCP scanning can use connection responses to determine whether a port is open, closed, or filtered.

### 4.2 UDP — User Datagram Protocol

UDP is connectionless and does not use the same connection-establishment process as TCP.

This makes UDP scanning more difficult to interpret.

When a UDP probe receives no response, the scanner may not know whether:

- The port is open but the service is silent.
- The port is filtered.
- No service is available.

Therefore, UDP scan results may be less definitive than TCP results.

### Protocol Comparison

| Feature | TCP | UDP |
|---|---|---|
| Connection | Connection-oriented | Connectionless |
| Handshake | Yes | No |
| Reliability | Provides reliable delivery | Does not guarantee delivery |
| Scanning behavior | Easier to interpret in many cases | Often less definitive |
| Common uses | HTTP, HTTPS, SSH | DNS, streaming, real-time communication |

---

## 5. Investigation Walkthrough

The investigation follows several reconnaissance stages to discover the services exposed by Techo's power-grid server.

### Task 1 — Introduction

McSkidy investigates a compromised power-grid server to identify the hidden network channel used by the GET Bandits.

The challenge requires a basic understanding of:

- Linux command-line operations.
- Network ports.
- TCP and UDP communication.
- Network reconnaissance.

### Task 2 — A Knock Before Christmas

The initial reconnaissance identifies several accessible TCP services.

**Initial findings:**

| Port | State | Service identification |
|---|---|---|
| 22/tcp | Open | SSH |
| 80/tcp | Open | HTTP |
| 3000/tcp | Open | Application-specific service |
| 8080/tcp | Open | HTTP Proxy |

A more comprehensive scan also identifies a restricted TCP service:

| Port | State | Observation |
|---|---|---|
| 1225/tcp | Filtered | Restricted control channel |

**Key takeaway:** Scanning only commonly used ports may leave additional network services undiscovered.

### Step 3 — Investigating the Operations Dashboard

The web dashboard provides information about the power-grid environment.

During the investigation, its source reveals a reference to a UDP-based grid relay service.

This demonstrates why reviewing accessible application interfaces can provide valuable reconnaissance information.

**Key takeaway:** Reconnaissance is not limited to port scanning. Application content and exposed information can reveal additional services worth investigating.

### Step 4 — Service and Version Identification

The investigation identifies the service running on the web management port.

**Verified finding:**

| Information | Result |
|---|---|
| Service | GridManager |
| Version | 1.6.1 |
| Port | 8080/tcp |

Identifying software versions helps analysts understand the technology deployed in an environment and prioritize security reviews.

**Key takeaway:** An open port tells us a service is available; version detection provides more context about what is running.

### Step 5 — Banner Grabbing

The service running on port 3000 reveals an application banner identifying itself as:

**Techo-Relay v3.1**

The banner also exposes information related to the GET Bandits' communication infrastructure and challenge evidence.

This demonstrates how network services may unintentionally disclose useful information through their responses.

**Key takeaway:** Banner information can help identify services and reveal details that deserve further security investigation.

### Step 6 — Discovering the UDP Grid Relay Beacon

The dashboard provides a clue about a UDP-based relay service.

The investigation confirms that a service responds on:

**40311/udp**

Its response identifies itself as the Grid Relay Beacon.

The service also indicates that the control channel is protected by a port-knocking mechanism.

**Key takeaway:** UDP services can expose information that would not necessarily be discovered through TCP-only enumeration.

### Step 7 — Understanding Port Knocking

**Port knocking** is a firewall technique that restricts access to a service until a specific sequence of connection attempts is detected.

The general concept is:

1. A protected service is not immediately accessible.
2. A firewall monitors connection attempts.
3. A predefined sequence is recognized.
4. A temporary access rule is applied.
5. The previously restricted service becomes accessible.

In this challenge, port knocking is used to unlock the restricted control channel on port **1225/tcp**. First, the `knockd` package is installed on the AttackBox to provide the `knock` utility[cite: 9]:

<p align="center">
  <img src="screenshots/pic2.png" alt="Installing knockd on AttackBox for Port Knocking" width="700"/>
</p>

Once installed, sending the sequence `24 12 2026` to `10.66.149.58` unlocks the hidden relay service, allowing Netcat (`nc`) to connect on port `1225` and retrieve the final flag (`THM{f0und_th3_w4y_1n}`)[cite: 8]:

<p align="center">
  <img src="screenshots/pic3.png" alt="Port knocking sequence and Netcat connection on port 1225 revealing the flag" width="700"/>
</p>

**Key takeaway:** Port knocking adds an additional network-level access condition, although it should not replace proper authentication and authorization.

---

## 6. Investigation Findings Summary

The following table summarizes the main results of the reconnaissance exercise.

| Port | Protocol | Finding |
|---|---|---|
| 22 | TCP | SSH service |
| 80 | TCP | Power Grid Operations Dashboard |
| 3000 | TCP | Techo-Relay service |
| 8080 | TCP | GridManager 1.6.1 |
| 40311 | UDP | Grid Relay Beacon |
| 1225 | TCP | Restricted control channel, unlocked via port knocking (`24 12 2026`) |

---

## 7. Important Tools and Technologies

| Tool / Technology | Purpose |
|---|---|
| **Nmap** | Network discovery and port scanning |
| **Netcat (nc)** | Network communication and banner inspection |
| **knockd / knock** | Sending port-knocking sequences |
| **TCP** | Connection-oriented transport protocol |
| **UDP** | Connectionless transport protocol |
| **Port Knocking** | Controlled access to restricted network services |
| **Linux Terminal** | Running network reconnaissance utilities |

---

## 8. Security Lessons

This challenge highlights several important network security principles:

- Keep exposed services to a minimum.
- Identify and review unexpected open ports.
- Maintain updated network services.
- Avoid disclosing unnecessary information through service banners.
- Monitor suspicious network connection patterns.
- Use appropriate firewall rules to restrict access.
- Implement strong authentication and access controls.
- Treat reconnaissance as an important part of security assessment.

**Core lesson:** Understanding what is exposed on a network is an essential first step toward identifying and reducing its attack surface.

---

## 09. Conclusion

Day 20 introduces important network reconnaissance techniques used to discover exposed services and understand a target's network environment.

Through the investigation, I explored TCP and UDP scanning, service identification, banner grabbing, and the concept of port knocking.

The challenge demonstrates that network reconnaissance requires more than identifying open ports. Understanding service behavior and interpreting the information gathered are equally important.

---

<div align="center">

**Learn. Practice. Document.**


</div>
