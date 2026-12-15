# How Websites Work

Learner notes from my TryHackMe journey covering front-end vs. back-end website architecture, HTML structure and attributes, JavaScript interactivity and events, sensitive data exposure in client-side source code, and HTML injection risks.

---

## 1. Overview

In this room, I explored how websites are structured and rendered in the browser—covering **Front End (Client-Side)** vs. **Back End (Server-Side)** roles, **HTML**, **JavaScript**, and two foundational web security issues: **Sensitive Data Exposure** and **HTML Injection**.

### Learning Objectives

By completing this room, I learned how to:

* Distinguish between **Front End (Client-Side)** rendering and **Back End (Server-Side)** request processing.
* Identify core **HTML** document structure, tags, and attributes (`class`, `id`, `src`), and inspect page source in a browser.
* Explain how **JavaScript** adds interactivity, manipulates the DOM (`document.getElementById`), and responds to events (`onclick`, `onhover`).
* Recognize **Sensitive Data Exposure** in client-side HTML/JS source code (such as comments, credentials, or hidden links).
* Understand **HTML Injection** when unfiltered/unsanitized user input is rendered directly into the page.

---

## 2. Front End vs. Back End, HTML, and JavaScript

When visiting a website, the browser requests page data from a remote web server and renders the returned content:

* **Front End (Client-Side):** How the browser renders and displays the website to the user.
* **Back End (Server-Side):** The server that receives/processes requests and returns responses.

### Core Web Building Blocks

| Technology | Role | Key Details & Examples |
|---|---|---|
| **HTML** | Page structure and content | Built from **elements (tags)** and **attributes**. Standard structure includes `<!DOCTYPE html>` (HTML5), `<html>` (root element), `<head>` (metadata/title), `<body>` (visible content), `<h1>`, `<p>`, `<button>`, and `<img>`. Attributes modify elements—such as `class` (reusable styling, e.g., `<p class="bold-text">`), `id` (unique identifier per element for styling/JS, e.g., `<p id="example">`), and `src` (resource path, e.g., `<img src="img/cat.jpg">`). Viewable via **View Page Source** / **Show Page Source**. |
| **CSS** | Visual styling | Adds presentation and layout styling to make pages visually appealing. |
| **JavaScript (JS)** | Interactivity and dynamic behavior | Runs inline inside `<script>` tags or externally via `<script src="/path/to/file.js"></script>`. Can update page content dynamically (e.g., `document.getElementById("demo").innerHTML = "Hack the Planet";`) and trigger on events like `onclick` or `onhover` (e.g., `<button onclick='document.getElementById("demo").innerHTML = "Button Clicked";'>Click Me!</button>`). |

---

## 3. Basic Web Security Issues

### 3.1 Sensitive Data Exposure

**Sensitive Data Exposure** happens when clear-text sensitive information is left accessible to end users—often inside front-end HTML or JavaScript source code.

* **Examples:** HTML comments containing temporary login credentials, hidden links to private sections, or other secrets embedded in client-side code.
* **Security Takeaway:** Reviewing page source code early during a web application assessment helps spot exposed credentials or hidden endpoints that could be leveraged to access restricted areas.

### 3.2 HTML Injection

**HTML Injection** occurs when a web application takes user input without proper **sanitization** (filtering/removing potentially dangerous input) and embeds it directly into the page.

* **How It Happens:** If input from a field (such as a name input passed into a function like `sayHi`) is written to the page as raw HTML/JS, a user can inject tags (such as `<h1>`) or scripts and alter page appearance or behavior.
* **Broader Context:** Untrusted input affects both client-side rendering and back-end logic (such as database queries in injection flaws).
* **Security Takeaway:** Never trust user input; validate and sanitize user-supplied data (for example, stripping HTML tags) before rendering or processing it.

---

## 4. Conclusion

Understanding how HTML, CSS, and JavaScript work together on the client side alongside server-side handling makes it clear why inspecting source code and sanitizing user input are essential first steps in web application security.

**Learn. Practice. Document.**