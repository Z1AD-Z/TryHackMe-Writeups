# Putting It All Together

Learner notes from my TryHackMe journey connecting DNS and HTTP(S) with supporting web infrastructure—load balancers, CDNs, databases, and WAFs—as well as how web servers handle requests, virtual hosts, static vs. dynamic content, and back-end languages.

---

## 1. Overview

In this room, I brought together how web requests flow end-to-end and examined supporting infrastructure and web server mechanics—covering **DNS + HTTP(S)** workflows, **load balancers**, **CDNs**, **databases**, **WAFs**, **web servers** (`Apache`, `Nginx`, `IIS`, `NodeJS`), **virtual hosts**, **static vs. dynamic content**, and **back-end scripting**.

### Learning Objectives

By completing this room, I learned how to:

* Trace how **DNS** resolves a domain to an IP address and **HTTP** retrieves resources (HTML, CSS, JS, images) that the browser renders.
* Explain the roles of **load balancers** (algorithms and health checks), **CDNs**, **databases**, and **WAFs** (inspection and rate limiting).
* Identify common **web server** software, default root directories, and how **virtual hosts** serve multiple domains from a single server.
* Distinguish **static** from **dynamic** content and understand why back-end code (such as PHP) executes server-side rather than appearing in client HTML source.

---

## 2. End-to-End Flow & Supporting Web Components

When requesting a webpage, the client first uses **DNS** to find the target server's IP address, then communicates over **HTTP** to fetch resources (HTML, CSS, JavaScript, images) that the browser renders. Supporting components scale, speed up, store data for, and protect that exchange:

| Component | Role | Key Details & Mechanisms |
|---|---|---|
| **Load Balancer** | Distributes traffic across multiple servers for scalability and high availability/failover. | Uses routing algorithms (such as **round-robin** across servers in turn or **weighted** routing based on current load) and runs periodic **health checks** to stop routing to unresponsive servers until they recover. |
| **CDN (Content Delivery Network)** | Offloads traffic by serving static assets (JS, CSS, images, videos) from distributed edge servers. | Routes requests to a physically nearby CDN node rather than a distant origin server. |
| **Database** | Persists and retrieves application/user data for web servers. | Ranges from simple text files to multi-server clusters; common examples include **MySQL**, **MSSQL**, **MongoDB**, and **Postgres**. |
| **WAF (Web Application Firewall)** | Sits between client requests and the web server to block attacks and abuse. | Inspects requests for common attack patterns and bot behavior, applies **rate limiting** (capping requests per IP per second), and drops suspicious traffic before it reaches the server. |

---

## 3. How Web Servers Work

A **web server** listens for incoming connections and serves content over HTTP from a configured **root directory**—commonly `/var/www/html` on Linux for **Nginx** and **Apache** (so `http://www.example.com/picture.jpg` maps to `/var/www/html/picture.jpg`), and `C:\inetpub\wwwroot` on Windows for **IIS**, alongside runtimes/servers like **NodeJS**.

### 3.1 Virtual Hosts

**Virtual hosts** (text-based configuration files) allow a single web server to host an unlimited number of domains/sites. The server inspects the requested hostname from the HTTP headers and serves the matching site's root directory (for example, routing `one.com` to `/var/www/website_one` and `two.com` to `/var/www/website_two`), falling back to a default site when no match is found.

### 3.2 Static vs. Dynamic Content & Back-End Languages

* **Static Content:** Unchanging files (images, CSS, JavaScript, static HTML) returned directly by the web server without modification.
* **Dynamic Content:** Content generated or altered per request (such as a live blog feed or search results) using server-side/back-end processing.
* **Back-End & Scripting Languages:** Languages such as **PHP**, **Python**, **Ruby**, **NodeJS**, and **Perl** run on the back end to query databases, call external APIs, and process user input. For example, requesting `http://example.com/index.php?name=adam` against:

```php
<html><body>Hello <?php echo $_GET["name"]; ?></body></html>
```

returns `<html><body>Hello adam</body></html>` to the client—without exposing the underlying PHP code in the browser source, while introducing security risks if user input is not handled safely.

---

## 4. Conclusion

Viewing a website relies on an entire chain—DNS resolution, HTTP transport, load balancing, CDN caching, databases, WAF filtering, virtual host routing, and back-end execution—each offering distinct operational advantages and potential security touchpoints.

**Learn. Practice. Document.**