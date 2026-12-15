# DNS in Detail

Learner notes from my TryHackMe journey covering how the Domain Name System (DNS) translates human-readable domain names into IP addresses, domain hierarchy rules, common DNS record types, and the step-by-step DNS resolution flow.

---

## 1. Overview

In this room, I explored how **DNS (Domain Name System)** acts as a human-friendly directory for the Internet—mapping domain names like `tryhackme.com` to IP addresses such as `104.26.10.229`—along with domain naming rules, record types (`A`, `AAAA`, `CNAME`, `MX`, `TXT`), and how recursive, root, TLD, and authoritative servers resolve queries.

### Learning Objectives

By completing this room, I learned how to:

* Explain what DNS is and why it makes internet navigation practical without memorizing numeric IP addresses.
* Break down the domain hierarchy into **TLDs** (`gTLD` and `ccTLD`), **second-level domains**, and **subdomains**, including character and length constraints.
* Identify common DNS record types (`A`, `AAAA`, `CNAME`, `MX`, `TXT`) and their roles.
* Trace how a DNS request travels from local cache and recursive resolvers through root, TLD, and authoritative nameservers using **TTL** caching.

---

## 2. What is DNS?

An **IP address** (such as `104.26.10.229`) uniquely identifies a host on the Internet using four dot-separated numbers ranging from `0` to `255`. Because remembering raw IP addresses for every service is inconvenient, **DNS** lets users type memorable domain names (like `tryhackme.com`) that resolve to the corresponding IP addresses behind the scenes.

---

## 3. Domain Hierarchy

Domain names follow a hierarchical structure from right to left (from broader/top levels down to specific subdomains):

| Level | Role & Example | Naming Rules & Limits |
|---|---|---|
| **TLD (Top-Level Domain)** | Rightmost part of a domain name (e.g., `.com` in `tryhackme.com`). Includes **gTLDs** (historically purpose-based like `.com`, `.org`, `.edu`, `.gov`, plus newer ones like `.online`, `.club`, `.website`, `.biz`) and **ccTLDs** (country/region-based like `.ca` for Canada or `.co.uk` for the UK). | Managed across over 2,000 TLDs; paired with the domain name when registered. |
| **Second-Level Domain** | Directly to the left of the TLD (e.g., `tryhackme` in `tryhackme.com`). | Up to **63 characters** (plus the TLD); characters `a–z`, `0–9`, and hyphens (`-`), with no leading, trailing, or consecutive hyphens. |
| **Subdomain** | Placed to the left of the second-level domain, separated by periods (e.g., `admin` in `admin.tryhackme.com` or `jupiter.servers` in `jupiter.servers.tryhackme.com`). | Each label is up to **63 characters** using `a–z`, `0–9`, and hyphens (`-`) with no leading, trailing, or consecutive hyphens; unlimited number of subdomains, keeping total domain length at **253 characters or less**. |

---

## 4. Common DNS Record Types

| Record Type | Purpose | Example |
|---|---|---|
| **A** | Maps a domain/hostname to an **IPv4** address. | `104.26.10.229` |
| **AAAA** | Maps a domain/hostname to an **IPv6** address. | `2606:4700:20::681a:be5` |
| **CNAME** | Maps an alias/subdomain to another **domain name**, requiring another lookup to resolve the final IP. | `store.tryhackme.com` → `shops.shopify.com` |
| **MX** | Points to mail servers handling email for the domain, including a **priority** flag to order primary and backup servers. | `alt1.aspmx.l.google.com` |
| **TXT** | Stores arbitrary text data, commonly used for email authentication/anti-spoofing (SPF, DMARC) and domain ownership verification. | `_acme-challenge.example.com TXT "token_value_here"`<br>`@ TXT "v=spf1 ip4:192.0.2.0/24 include:_spf.google.com include:amazonses.com ~all"`<br>`_dmarc.example.com TXT "v=DMARC1; p=reject; rua=mailto:dmarc-reports@example.com; adkim=s; aspf=s; pct=100"`<br>`@ TXT "MS=ms12345678"` |

---

## 5. Making a DNS Request

When a client looks up a domain name (such as `www.tryhackme.com`), resolution typically follows these steps:

1. **Local Cache Check:** The client checks its own local cache for a recent lookup first; if absent, it queries its **Recursive DNS Server** (often provided by the ISP or chosen manually).
2. **Recursive DNS Cache Check:** The recursive resolver checks its cache and returns the answer immediately if cached (common for popular sites). Otherwise, it starts a broader lookup at the **root DNS servers**.
3. **Root DNS Servers:** Act as the top of the DNS lookup chain and direct the query to the appropriate **TLD server** (for example, the `.com` TLD server for `www.tryhackme.com`).
4. **TLD Server:** Points the resolver to the domain's **authoritative DNS server** (**nameserver**), such as `kip.ns.cloudflare.com` and `uma.ns.cloudflare.com` for `tryhackme.com` (domains typically list multiple nameservers for redundancy).
5. **Authoritative DNS Server & TTL Caching:** Holds the definitive DNS records for the domain and is where record updates are made. The record is returned to the recursive resolver and client along with a **TTL (Time To Live)** value (in seconds) specifying how long the response can be cached locally before re-querying.

---

## 6. Conclusion

DNS bridges human-readable domain names and network-layer IP addresses through a structured hierarchy, specialized record types, and multi-tier caching governed by TTL values—making web and service access fast while giving defenders clear visibility into naming and infrastructure records.

**Learn. Practice. Document.**