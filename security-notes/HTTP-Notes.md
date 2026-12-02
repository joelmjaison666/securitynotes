![Client/server overview](screenshot-2026-12-02-at-2-06-54-pm.png)


#HTTP #Request
![HTTP request anatomy](screenshot-2026-12-02-at-2-14-26-pm.png)
**1. URL:** where the request goes and what you're asking for. Example: `https://example.com/login`

**2. Method type:** what you want to do. The common ones:

- `GET`: fetch something (load a page)
- `POST`: send data (submit a login form)
- `PUT` / `DELETE`: update or remove something

**3. Headers:** extra info about the request, as key-value pairs. Examples: which browser you're using (`User-Agent`), what format you accept, and your cookies (`Cookie`).

**4. Body:** the actual data you're sending. A `GET` usually has no body, but a `POST` login has your username and password in it.

Here's what it looks like raw:

```
POST /login HTTP/1.1
Host: example.com
User-Agent: Chrome
Cookie: session=abc123
Content-Type: application/x-www-form-urlencoded

username=aka&password=test123
```

- The first line holds the method and path.
- The `Host`, `User-Agent`, `Cookie` and `Content-Type` lines are the headers.
- The last line, after the blank line, is the body.

#HTTP #Response

![HTTP response anatomy](screenshot-2026-12-02-at-2-17-00-pm.png)

**1. Status code:** a number saying how the request went. The ones you'll see constantly:

- `200` OK: it worked
- `301` / `302`: redirect, go somewhere else
- `400`: bad request (your request was malformed)
- `401`: not logged in
- `403`: logged in but not allowed
- `404`: page not found
- `500`: the server crashed or errored

**2. Headers:** extra info about the response, as key-value pairs. Examples: the content type (`Content-Type: text/html`), the server software (`Server: nginx`), and cookies the server wants you to store (`Set-Cookie`).

**3. Body:** the actual content you asked for, such as the HTML of the page, JSON data, or an image.

Here's what it looks like raw:

```
HTTP/1.1 200 OK
Content-Type: text/html
Set-Cookie: session=abc123
Server: nginx

<html>
  <body>Welcome, Aka!</body>
</html>
```

- The first line holds the status code.
- `Content-Type`, `Set-Cookie` and `Server` are the headers.
- Everything after the blank line is the body.

**Request vs response:** a request has a URL and method (what you want). A response has a status code (what happened). Both have headers and a body.

#HowdoesHTTPworks:
![HTTP exchange over port 80](screenshot-2026-12-02-at-2-41-57-pm.png)
This diagram shows one full HTTP exchange between your laptop (left) and a web server (right). Time flows from top to bottom.

**Step by step:**

1. **Open:** your browser opens a connection to the server. The `80` at the top right is the server's port, the default for plain HTTP.
2. **Request (blue arrow):** your browser sends `GET /`, meaning "give me the home page."
3. **Response (red arrow):** the server replies with headers plus the file, here `index.html`, whose body starts with `<html>...`.
4. **Close:** the connection is closed. The `....` at the bottom is the slide hinting that more requests would follow.

**The key idea: HTTP is stateless.** The server doesn't remember you between requests. Each request is independent, so if you load a page and then click a link, the server treats it as a brand new visitor. That's why cookies exist: the server hands you a session cookie in `Set-Cookie`, and your browser sends it back with every request so the server knows who you are.

**This version is slow.** In old HTTP 1.0, which this slide shows, every single request opens and closes a new connection. A page with 50 images means 50 open/close cycles. Later versions fixed this: HTTP/1.1 keeps the connection open for reuse, HTTP/2 sends many requests at once over one connection, and HTTP/3 does the same over a faster transport (QUIC).

**Security point:** port 80 is plain text. Anyone on the network path, like someone on public Wi-Fi, can read the request, the response, and your cookies. That's what HTTPS  fixes by encrypting the traffic, usually on port 443.

![HTTPS exchange over port 443](screenshot-2026-12-02-at-2-48-46-pm.png)
**What's different from the HTTP slide**

1. **Port 443** (top right) instead of port 80. That's the default port for HTTPS.
2. **Handshake (green double arrow):** before any request is sent, the browser and server talk to each other to agree on how to encrypt. This is the TLS handshake. The server proves its identity with a certificate, and both sides end up sharing a secret key (the key icons on each side).
3. **Padlocks on `GET /` and the response:** after the handshake, the request and the response (headers plus `index.html`) travel encrypted. Anyone watching the network sees scrambled data, not your cookies, passwords, or page content.
4. **Close:** the connection ends, same as before.

**Simple version of the handshake**

- Browser: "I want to talk securely. Here's what I support."
- Server: "Here's my certificate proving I'm really example.com."
- Browser checks the certificate against trusted authorities, then both sides agree on a shared key.
- From that point, everything is encrypted with that key.

**What HTTPS protects, and what it doesn't**

- It protects against eavesdropping and tampering on the network, like on public Wi-Fi.
- It does **not** make a website safe. A phishing site can have a valid padlock, and SQL injection or XSS work just fine over HTTPS. Encryption protects the pipe, not the application.

![HTTP 1.0 vs 1.1 connection handling](pasted-image-20261202150530.png)
**HTTP 1.0: new connection every time**

Think of calling a restaurant to order three dishes, but you have to hang up and redial after each one:

```
Open connection → GET /index.html → response → Close
Open connection → GET /img1.jpg   → response → Close
Open connection → GET /img2.jpg   → response → Close
```

Every "open" costs a round trip before any data moves. Three files means three setups.

**HTTP 1.1: one connection, reused**

Same call, but you stay on the line and order all three dishes:

```
Open connection
  GET /index.html → response
  GET /img1.jpg   → response
  GET /img2.jpg   → response
Close
```

You pay the setup cost once. That's why it's faster. This is exactly what the HTTP 1.1 diagram showed: one open, one close, several requests in between.

![Modern HTTP: HTTP/2 vs HTTP/3](pasted-image-20261202151229.png)