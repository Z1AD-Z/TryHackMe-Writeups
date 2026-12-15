# HTTP in Detail

Learner notes from my TryHackMe journey covering HTTP vs. HTTPS, URL anatomy, HTTP requests and responses, common HTTP methods and status codes, request/response headers, and cookies.

---

## 1. Overview

In this room, I explored how web clients and servers communicate using **HTTP** and **HTTPS**—breaking down URL structure, raw request/response messages, HTTP methods, status code ranges, headers, and how **cookies** maintain state across stateless HTTP exchanges.

### Learning Objectives

By completing this room, I learned how to:

* Explain the difference between **HTTP** and **HTTPS** (encryption and server authenticity).
* Break down a **URL** into its components (`Scheme`, `User`, `Host`, `Port`, `Path`, `Query String`, and `Fragment`).
* Read and structure basic HTTP requests and responses, including headers, blank-line delimiters, and body content.
* Identify common HTTP methods (`GET`, `POST`, `PUT`, `DELETE`) and status code ranges (`1xx`–`5xx`) and codes.
* Differentiate common request and response headers and understand how `Set-Cookie` and `Cookie` work for session/state tracking.

---

## 2. HTTP vs. HTTPS & URL Structure

* **HTTP (HyperText Transfer Protocol):** A set of rules (developed between 1989 and 1991 by Tim Berners-Lee and his team) used to request and transmit web resources such as HTML, images, and videos between clients and servers.
* **HTTPS (HyperText Transfer Protocol Secure):** Encrypts HTTP traffic to prevent eavesdropping/tampering in transit and helps verify that you are communicating with the legitimate server rather than an impostor.

### Anatomy of a URL

Example full URL: `http://user:password@tryhackme.com:80/view-room?id=1#task3`

| Component | Role | Example |
|---|---|---|
| **Scheme** | Specifies the protocol used to access the resource. | `http`, `https`, `ftp` |
| **User** | Optional authentication credentials embedded in the URL. | `user:password` |
| **Host** | Target domain name or IP address of the server. | `tryhackme.com` |
| **Port** | Target port (`80` for HTTP and `443` for HTTPS by default; any port `1–65535` can be used). | `80` |
| **Path** | Location or filename of the requested resource on the server. | `/view-room` |
| **Query String** | Additional key-value parameters passed to the path, starting with `?`. | `?id=1` |
| **Fragment** | Client-side anchor referencing a specific section of the page, starting with `#`. | `#task3` |

---

## 3. Requests, Responses, and HTTP Methods

An HTTP request can be as minimal as `GET / HTTP/1.1`, while full requests include headers and end with a **blank line** signaling the end of the request.

### Example Request & Response

```http
GET / HTTP/1.1
Host: tryhackme.com
User-Agent: Mozilla/5.0 Firefox/87.0
Referer: [https://tryhackme.com/](https://tryhackme.com/)

```

```http
HTTP/1.1 200 OK
Server: nginx/1.15.8
Date: Fri, 09 Apr 2021 13:34:03 GMT
Content-Type: text/html
Content-Length: 98

<html>
<head>
    <title>TryHackMe</title>
</head>
<body>
    Welcome To TryHackMe.com
</body>
</html>
```

* **Request Structure:** Method + path + HTTP version on line 1, optional headers (such as `Host`, `User-Agent`, `Referer`), followed by a blank line terminating the request.
* **Response Structure:** HTTP version + status code/reason phrase on line 1 (e.g., `200 OK`), response headers (`Server`, `Date`, `Content-Type`, `Content-Length`), a blank line, and the response body (lines 7–14 above).

### Common HTTP Methods

| Method | Intended Action |
|---|---|
| **`GET`** | Retrieves information/resources from a web server. |
| **`POST`** | Submits data to a web server, often creating new records or resources. |
| **`PUT`** | Submits data to a web server to update existing information. |
| **`DELETE`** | Deletes information or records from a web server. |

---

## 4. HTTP Status Codes

The first line of an HTTP response includes a numeric **status code** indicating how the request was handled:

| Range | Category | Purpose |
|---|---|---|
| **`100–199`** | Informational Response | Indicates the initial part of a request was received and the client should continue (less common today). |
| **`200–299`** | Success | Indicates the client's request succeeded. |
| **`300–399`** | Redirection | Directs the client to another resource, webpage, or site. |
| **`400–499`** | Client Errors | Indicates an issue or invalid/missing element in the client's request. |
| **`500–599`** | Server Errors | Indicates a server-side failure or problem handling the request. |

### Common Status Codes

| Code | Meaning | Summary |
|---|---|---|
| **`200`** | OK | Request completed successfully. |
| **`201`** | Created | A resource (such as a user or post) was created. |
| **`301`** | Moved Permanently | Permanently redirects clients/search engines to a new URL. |
| **`302`** | Found | Temporarily redirects to another location that may change again. |
| **`400`** | Bad Request | Request was malformed or missing expected parameters. |
| **`401`** | Not Authorised | Authentication (e.g., username/password) is required to access the resource. |
| **`403`** | Forbidden | Access is denied regardless of login state. |
| **`405`** | Method Not Allowed | HTTP method is not permitted for the target resource (e.g., `GET` sent to a `POST`-only endpoint). |
| **`404`** | Page Not Found | Requested page or resource does not exist. |
| **`500`** | Internal Service Error | Server encountered an unexpected error handling the request. |
| **`503`** | Service Unavailable | Server is overloaded or down for maintenance. |

---

## 5. Headers and Cookies

### Common Request & Response Headers

| Header | Type | Purpose |
|---|---|---|
| **`Host`** | Request | Specifies which website/domain is requested on a server hosting multiple sites. |
| **`User-Agent`** | Request | Identifies client software/browser and version so the server can tailor formatting/features. |
| **`Content-Length`** | Request | States byte length of request body data (e.g., form data) so completeness can be checked. |
| **`Accept-Encoding`** | Request | Lists compression methods supported by the client for smaller transfers. |
| **`Cookie`** | Request | Sends stored cookie data back to the server to retain state across requests. |
| **`Set-Cookie`** | Response | Instructs the client to store cookie data and send it on subsequent requests. |
| **`Cache-Control`** | Response | Specifies how long the client can cache the response before re-requesting. |
| **`Content-Type`** | Response | Indicates the media/data type returned (HTML, CSS, JS, images, PDF, video, etc.). |
| **`Content-Encoding`** | Response | Indicates the compression method applied to the response payload. |

### How Cookies Work

Because **HTTP is stateless** (each request is treated independently without built-in memory of prior requests), servers use **`Set-Cookie`** and **`Cookie`** headers to remember user preferences, visit history, and authentication state—typically storing an unguessable **token** rather than a plain-text password. In browser Developer Tools, requested resources appear under the **Network** tab, and any cookies sent with a request can be inspected under its **Cookies** tab.

---

## 6. Conclusion

Understanding HTTP(S) messages, URLs, methods, status codes, headers, and cookies provides the foundation for analyzing web traffic, debugging requests and responses, and spotting authentication or access-control issues in web applications.

**Learn. Practice. Document.**