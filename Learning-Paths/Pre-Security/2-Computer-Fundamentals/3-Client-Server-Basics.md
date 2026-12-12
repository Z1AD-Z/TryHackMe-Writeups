# Client-Server Basics

Beginner notes on how clients and servers talk over a network and how HTTP requests work.

## What I Learned

- **Client-Server Model:** Clients initiate requests (like a browser), and servers process them and return responses.
- **Core Concepts:**
  - **Protocol:** Rules and syntax for communication (such as HTTP/HTTPS).
  - **Port:** Identifies a specific service running on a server.
  - **DNS:** Translates human-readable names into IP addresses.
- **HTTP & Web Requests:**
  - HTTP(S) is stateless at the protocol level, using cookies/tokens to track sessions.
  - Common HTTP methods include `GET`, `POST`, `PUT`, `DELETE`, `PATCH`, `HEAD`, `OPTIONS`, `CONNECT`, and `TRACE`.
  - Using browser Developer Tools (**Network** tab) on `http://httpdemo.local:8080`, I inspected `GET` request details (`Scheme`, `Host`, `Filename`, `Address`, `Status` like `200 OK`) and the HTML **Response** body.

## Quick Checks

- **Identifies a specific service on a server:** Port.
- **Host in `https://www.iamlearning.thm/contact`:** `www.iamlearning.thm`.