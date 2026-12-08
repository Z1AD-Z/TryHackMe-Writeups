# Day 07 — Home (Page) Alone: Web Application Basics

<p align="center">
  <img src="screenshots/pc4.png" alt="TryHackMe Advent of Cyber 2026 — Day 07 Completion" width="500"/>
</p>

<p align="center">
  <b>TryHackMe Advent of Cyber 2026</b><br/>
  Understanding Web Technologies, DNS Resolution, and HTTP Communication
</p>

---

## Overview

**Day 07** focuses on the fundamental technologies behind modern websites and how web browsers communicate with web servers.

Following the phishing investigation from Day 06, McSkidy turns her attention to the suspicious URL included in the malicious holiday email:

`https://tbfc-holiday-2026.thm/confirm`

The objective is to investigate how the website works, understand the technologies used to build it, and examine the communication between the browser and the malicious web server.

Through the interactive website provided by TryHackMe, I explored the three main building blocks of web pages — HTML, CSS, and JavaScript — before investigating DNS resolution, HTTP methods, request headers, and server response codes.

The challenge also introduces the GET Bandits, a duo suspected of being behind the phishing operation targeting Wareville.

### Challenge Information

| Category | Details |
|---|---|
| Platform | TryHackMe |
| Event | Advent of Cyber 2026 |
| Day | 07 |
| Challenge | Home (Page) Alone / Web Application Basics |
| Main Topics | HTML, CSS, JavaScript, DNS, HTTP, HTTPS |
| Investigation | Suspicious Website and HTTP Requests |
| Status | Completed |

---

## Learning Objectives

By completing this room, I learned how to:

- Understand the basic structure of a web page.
- Explain the roles of HTML, CSS, and JavaScript.
- Understand how browsers retrieve websites.
- Explain the purpose of DNS resolution.
- Understand the differences between HTTP and HTTPS.
- Identify common HTTP request methods, including GET and POST.
- Understand HTTP request headers and server response codes.
- Investigate a suspicious website and examine its HTTP request information.

---

## Lab Environment

The challenge uses an interactive website provided directly within the TryHackMe room.

The **View Site** interface provides three tabs:

| Tab | Purpose |
|---|---|
| The Site | Displays the phishing website as visitors would see it (a festive HR portal harvesting credentials) |
| The Code | Displays the underlying HTML/CSS/JS code behind the page |
| The Request | Displays the DNS lookup and HTTP conversation your browser had to load it |

These tabs make it possible to compare the visible website with its underlying code and the HTTP communication used to access it.

<p align="center">
  <img src="screenshots/pc1.png" alt="How Websites Really Work — Three Perspectives Overview" width="750"/>
</p>

### Investigated URL

```text
[https://tbfc-holiday-2026.thm/confirm](https://tbfc-holiday-2026.thm/confirm)
```

The URL can be separated into three main components:

| Component | Value | Description |
|---|---|---|
| Protocol | `https` | Secure Hypertext Transfer Protocol |
| Domain | `tbfc-holiday-2026.thm` | Hostname of the website |
| Path | `/confirm` | Requested resource on the server |

---

# Task 1 — Introduction

The first task introduces the challenge scenario and its objectives.

McSkidy suspects that the suspicious website used in the phishing campaign contains important information about the attackers and their activities.

After reviewing the introduction and connection requirements, I completed the introductory task using the **Check** button.

**Status:** Completed.

---

# Task 2 — How a Web Page Is Made

## 1. The Bait Behind the Holidays

The suspicious website was included in the phishing email investigated during Day 06.

The attackers used the promise of a fully paid December holiday to encourage Wareville residents to visit the following URL:

```text
[https://tbfc-holiday-2026.thm/confirm](https://tbfc-holiday-2026.thm/confirm)
```

The website was designed to collect information from its visitors.

When users clicked the confirmation button, the information they entered could be transmitted to the website operators.

The collected information included details about:

- Full name and department/team.
- Systems and applications used daily.
- Current system password (under the guise of "account verification").
- Security tools installed on their systems.

This information could help attackers understand Wareville's environment and prepare further attacks.

<p align="center">
  <img src="screenshots/pc2.png" alt="TBFC Holiday Gift Portal Phishing Page" width="750"/>
</p>

## 2. What the Browser Really Sees

To investigate the website, I opened the **View Site** interface.

The first tab displayed the website as it appeared to visitors, while the second tab exposed the code used by the browser to construct the page.

A web browser interprets three main technologies to display and operate a modern website:

1. HTML
2. CSS
3. JavaScript

Each technology has a different responsibility.

## 3. HTML — HyperText Markup Language

**HTML** defines the structure and content of a web page.

It uses elements and tags to organize information and tell the browser what each part of the page represents.

Common HTML tags include:

| Tag | Purpose |
|---|---|
| `<html>` | Defines the HTML document |
| `<head>` | Contains document information and linked resources |
| `<body>` | Contains the visible page content |
| `<h1>` / `<h2>` | Defines headings |
| `<p>` | Defines a paragraph |
| `<img>` | Embeds an image |
| `<a>` | Creates a hyperlink |
| `<button>` | Creates an interactive button |

During the task, I tested building a basic HTML page locally (`~/webpage.html`) to observe how browsers render tags like `<img>`, `<h2>`, and `<p>`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <title>AoC Website</title>
</head>
<body>
    <img src="[https://tryhackme.com/img/favicon.png](https://tryhackme.com/img/favicon.png)" width="100px">
    <h2>Welcome to Wareville!</h2>
    <p>
    This town is home to the places that keep the Christmas running:
    the town hall, harbour, power grid, TBFC office, and more.
    Don't forget to visit The Rusty Packet, our local pub!
    </p>
</body>
</html>
```

<p align="center">
  <img src="screenshots/pc3.png" alt="Creating and Inspecting a Basic HTML Page" width="750"/>
</p>

The browser reads the HTML document and uses its elements to construct the structure of the page.

**Key Point:** HTML defines the structure of a web page.

## 4. CSS — Cascading Style Sheets

**CSS** controls the visual presentation of HTML elements.

It determines how the page looks by defining properties such as:

- Colors.
- Fonts.
- Text sizes.
- Backgrounds.
- Spacing.
- Alignment.
- Layout.

For example:

```css
h1 {
    color: #1a4731;
}

body {
    background-color: #f9f4e8;
    font-family: Arial;
}
```

CSS rules can be included inside a `<style>` element or loaded from an external stylesheet.

During the investigation, I inspected the website's code to identify its background color.

**Background Color Identified:**

```text
#f9f4e8
```

**Key Point:** CSS controls the appearance and visual presentation of a web page.

## 5. JavaScript — Interactivity and Functionality

**JavaScript** is a programming language used to make web pages interactive.

Unlike HTML, which defines structure, and CSS, which controls appearance, JavaScript enables dynamic behavior.

Examples include:

- Animations.
- Form validation.
- Interactive buttons.
- Pop-ups and notifications.
- Dynamic content updates.
- Processing user interactions.

A simple JavaScript example:

```javascript
function showMessage() {
    alert("Welcome to the website!");
}
```

This function displays a message when it is called.

Modern web applications rely heavily on JavaScript to provide interactive functionality.

**Key Point:** JavaScript adds interactivity and dynamic behavior to web pages.

## 6. Comparing HTML, CSS, and JavaScript

| Technology | Main Responsibility | Example |
|---|---|---|
| HTML | Structure | Headings, paragraphs, buttons |
| CSS | Presentation | Colors, fonts, backgrounds |
| JavaScript | Behavior | Animations, events, interactivity |

Together, these three technologies form the foundation of modern web development.

### Task 2 — Challenge Questions

| # | Question | Answer |
|---|---|---|
| 1 | What language defines the structure of web pages and uses tags like `<p>`? | **HTML** |
| 2 | What is the hex value of the page's background? | **#f9f4e8** |
| 3 | What language can be used for web page animation and interactivity? | **JavaScript** |

---

# Task 3 — Get Bandits and Their Site

## 1. Meet the GET Bandits

The investigation introduces the **GET Bandits**, a duo consisting of Echo and Techo.

They are suspected of being behind the malicious email and the website used in the Wareville phishing operation.

Their website provides an opportunity to investigate how browsers communicate with web servers and how information can be collected through HTTP requests.

## 2. Understanding DNS Resolution

Before a browser can retrieve a web page, it needs to locate the server hosting that website.

This is where **DNS (Domain Name System)** comes into play.

DNS translates human-readable domain names into IP addresses that computers use to identify network destinations.

For example:

```text
Domain: tbfc-holiday-2026.thm
IP Address: 10.10.87.42
```

Instead of requiring users to remember numerical IP addresses, DNS allows them to access websites using readable domain names.

### DNS Resolution Process

When a user opens a website, the following process takes place:

1. The user enters a URL into the browser.
2. The browser identifies the domain name.
3. DNS resolves the domain into an IP address.
4. The browser connects to the destination server.
5. The browser sends an HTTP request for the requested resource.
6. The server processes the request and returns an HTTP response.
7. The browser processes the returned content and displays the web page.

**Key Point:** DNS translates domain names into IP addresses so that browsers can locate web servers.

## 3. Understanding HTTP and HTTPS

**HTTP (Hypertext Transfer Protocol)** is the communication protocol used by web browsers and web servers to exchange information.

When a browser requests a page, the server processes the request and returns a response containing the requested content and relevant response information.

### HTTP vs HTTPS

| Protocol | Description |
|---|---|
| HTTP | Transfers data between browsers and servers without transport encryption |
| HTTPS | Uses TLS to encrypt communication between browsers and servers |

HTTPS helps protect information exchanged between a browser and a server against interception and modification during transmission.

However, HTTPS does not automatically mean that a website is legitimate or trustworthy.

A phishing website can also use HTTPS.

**Security Note:** Always examine the domain name and the legitimacy of a website, even when it uses HTTPS.

## 4. Understanding HTTP Request Methods

HTTP methods indicate the type of operation a client wants the server to perform.

The challenge introduces several common methods.

| Method | Purpose | Example |
|---|---|---|
| GET | Retrieves a resource from a server | Opening a web page |
| POST | Sends data to a server | Submitting a form |
| DELETE | Requests deletion of a resource | Deleting a comment |

### GET Requests

A **GET** request is commonly used when a browser requests a web page or another resource.

For example:

```http
GET /confirm HTTP/1.1
Host: tbfc-holiday-2026.thm
```

In the Wareville scenario, opening the phishing website causes the browser to request the `/confirm` resource.

### POST Requests

A **POST** request is commonly used to submit information to a server.

For example, when a victim enters information into a form and clicks the confirmation button, the browser may send that information through a POST request (`<form method="POST" action="/submit">`).

This is particularly relevant to the investigated phishing website because the attackers intended to collect information from visitors.

### GET vs POST

| GET | POST |
|---|---|
| Commonly retrieves resources | Commonly submits data |
| Parameters may appear in the URL | Data is commonly included in the request body |
| Used when opening a page | Used when submitting a form |

**Important:** POST is not automatically secure. HTTPS is needed to encrypt the communication in transit.

## 5. Understanding HTTP Headers

HTTP headers provide additional information about a request or response.

They help the client and server understand the context of the communication.

One important request header is:

### User-Agent

The `User-Agent` header identifies information about the client making the request, such as its browser and operating system.

Example:

```http
User-Agent: Mozilla/5.0 (...)
```

Web servers and security monitoring systems can use this information to identify client software and investigate unusual activity.

During the challenge, I inspected the **The Request** tab to identify the exact User-Agent value provided by the browser.

**Observed User-Agent:**


## 6. Understanding HTTP Status Codes

After processing a request, the server returns an HTTP response containing a status code.

The status code indicates the outcome of the request.

Some common examples include:

| Status Code | Meaning | Description |
|---|---|---|
| 200 | OK | The request was successful |
| 301 | Moved Permanently | The resource has moved permanently |
| 302 | Found | Temporary redirection |
| 400 | Bad Request | The request could not be processed |
| 401 | Unauthorized | Authentication is required |
| 403 | Forbidden | Access is denied |
| 404 | Not Found | The requested resource was not found |
| 500 | Internal Server Error | The server encountered an error |

During the investigation, I inspected the server response in the **The Request** tab.

**Observed HTTP Status Code:**

---

## Investigation Results

The following table summarizes the main technical information collected during the challenge.

| Investigation Item | Result |
|---|---|
| Suspicious URL | `https://tbfc-holiday-2026.thm/confirm` |
| Domain Name | `tbfc-holiday-2026.thm` |
| IP Address | `10.10.87.42` |
| Page Structure | HTML |
| Page Styling | CSS |
| Page Interactivity | JavaScript |
| Background Color | `#f9f4e8` |
| Browser User-Agent | `Mozilla/5.0` |
| HTTP Response Status | `200 OK` |

---

## Challenge Questions and Answers

### Task 2 — How a Web Page Is Made

| # | Question | Answer |
|---|---|---|
| 1 | What language defines the structure of web pages and uses tags like `<p>`? | **HTML** |
| 2 | What is the hex value of the page's background? | **#f9f4e8** |
| 3 | What language can be used for web page animation and interactivity? | **JavaScript** |

### Task 3 — Get Bandits and Their Site

| # | Question | Answer |
|---|---|---|
| 1 | What is the IP address of the malicious `tbfc-holiday-2026.thm` domain? | **10.10.87.42** |
| 2 | What User-Agent header did the browser provide? | **[INSERT EXACT USER-AGENT VALUE]** |
| 3 | What status code did the web server return? | **[INSERT VERIFIED STATUS CODE]** |

---

## Key Takeaways

Day 07 provided a practical introduction to web technologies and the communication mechanisms behind websites.

The main lessons learned include:

1. **HTML:** Understanding how web pages are structured using elements and tags.
2. **CSS:** Learning how visual properties and styles control a website's appearance.
3. **JavaScript:** Understanding how websites implement dynamic behavior and interactivity.
4. **DNS Resolution:** Learning how domain names are translated into IP addresses.
5. **HTTP and HTTPS:** Understanding how browsers communicate with web servers and why encrypted communication matters.
6. **HTTP Methods:** Differentiating between GET, POST, and DELETE requests.
7. **HTTP Headers:** Understanding how information such as the User-Agent identifies the client.
8. **HTTP Status Codes:** Learning how server responses indicate the outcome of a request.
9. **Web Investigation:** Recognizing how inspecting a website's code and HTTP requests can help reveal useful information during a security investigation.

---

## Conclusion

Day 07 demonstrated how modern websites work, from the technologies used to build their pages to the protocols responsible for browser-server communication.

By investigating the suspicious Wareville holiday website, I explored HTML, CSS, JavaScript, DNS resolution, HTTP methods, request headers, and server response codes.

The challenge reinforced the importance of understanding web fundamentals when investigating suspicious URLs and potential phishing infrastructure.

**A website should never be judged only by what appears on the screen. Understanding its code, domain, requests, and responses can reveal much more about how it operates.**

---

## References

- [TryHackMe — Advent of Cyber 2026](https://tryhackme.com/adventofcyber26)
- [MDN Web Docs — HTML](https://developer.mozilla.org/en-US/docs/Web/HTML)
- [MDN Web Docs — CSS](https://developer.mozilla.org/en-US/docs/Web/CSS)
- [MDN Web Docs — JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
- [MDN Web Docs — HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP)
- [Cloudflare — What is DNS?](https://www.cloudflare.com/learning/dns/what-is-dns/)

---

<p align="center">
  <b>Learn. Practice. Document.</b><br/>
  TryHackMe Advent of Cyber 2026 — Day 07
</p>