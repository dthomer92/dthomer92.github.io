---
layout: post
title: "TryHackMe: MD2PDF"
categories: [tryhackme]
platform: TryHackMe
difficulty: Easy
tools: [nmap, Gobuster]
summary: "A Markdown-to-PDF web app renders input server-side, so an iframe pointed at a localhost-only admin page turns it into an SSRF and leaks the flag."
published: true
---

> Room: [MD2PDF](https://tryhackme.com/room/md2pdf). Try it yourself first. Spoilers below. The target IP is shown as `TARGET` and the flag is redacted.

## Summary
MD2PDF is a web app that converts Markdown you submit into a PDF. Because the conversion happens **on the server**, anything the rendered page references gets fetched by the server, not by my browser. That makes it a server-side request forgery (SSRF) primitive. Enumeration turned up an `/admin` page that only answers to localhost, and feeding the converter an `<iframe>` pointed at that page made the server fetch it and bake the flag into my PDF.

## Recon
Started with a port scan of the target:

```
nmap -Pn -p- --min-rate 1000 -T4 TARGET      # all ports
nmap -Pn -sC -sV -p 22,80,5000 TARGET        # services on the open ones
```

Three ports open:

```
PORT     STATE SERVICE
22/tcp   open  ssh
80/tcp   open  http
5000/tcp open  http   (nmap labelled it "upnp"; it's a web app)
```

Ports 80 and 5000 both serve the same app, titled **MD2PDF**.

## Enumeration
The site is a single page: a Markdown editor with a **Convert to PDF** button.

![The MD2PDF converter page](/assets/img/md2pdf/converter.png)

Nothing on the page itself stood out, so I confirmed the basic behaviour first — typed some Markdown and got a PDF back:

```markdown
# Heading 1
## Heading 2
```

![Markdown on the left, the generated PDF on the right](/assets/img/md2pdf/convert-demo.png)

That renders cleanly, which tells me the server takes my input and builds a document from it. So I tested whether the renderer would fetch a resource for me, using an iframe pointed at one of the app's own static files:

```html
<iframe src="http://127.0.0.1:5000/static/bootstrap.min.css"></iframe>
```

The PDF came back with an embedded object rather than an error, a sign the server-side renderer was willing to load a URL I gave it. That's the SSRF foothold, but a stylesheet has nothing useful to show, so I needed to find something worth pointing it at.

I ran a directory brute-force against the app:

```
gobuster dir -u http://TARGET:5000/ -w /usr/share/wordlists/dirb/common.txt -t 40 -o scans/gobuster-5000.txt
```

One hit, and it's the interesting kind — a `403`, not a `404`:

```
admin                (Status: 403) [Size: 166]
```

Requesting `/admin` directly spells out exactly why:

```
HTTP/1.1 403 FORBIDDEN

<h1>Forbidden</h1>
<p>This page can only be seen internally (localhost:5000)</p>
```

The page exists; it's just gated to requests coming from localhost.

## Exploitation
The converter already fetches URLs for me, and it runs on the server, so its requests *originate from localhost*. That's exactly what `/admin` wants to see. I pointed the iframe at the admin page instead of the stylesheet:

```html
<iframe src="http://localhost:5000/admin"></iframe>
```

Converting that made the server request `/admin` from itself, pass the localhost check, and render the admin page into my PDF — flag included.

## Problems I hit
I didn't walk straight to the answer. A few dead ends along the way, and what each taught me:

- **I reached for local file read first.** My first instinct was to read a file off the box with an iframe pointed at `file:///etc/passwd`. The renderer errored or refused to load it, so `file://` was a dead end here. SSRF over `http://` to internal services turned out to be the way in, not local file inclusion.
- **A "bad URL" error was a client-side check.** Some URLs came back as `400 bad URL` in the browser. Sending the same request through Burp Repeater showed the server itself accepted them — the validation was front-end JavaScript, not the server. The PDF metadata in those responses also named the renderer (`wkhtmltopdf`), which explained its behaviour.
- **I tried to force a JavaScript payload** to pull a file into the document before stepping back. It didn't land, and I was starting to brute-force payloads instead of understanding the target.
- **Enumeration was what actually unblocked me.** Once I stopped poking at the converter and ran `gobuster`, `/admin` showed up immediately and the 403 message handed me the plan. The lesson: when an exploit idea stalls, go back to mapping the target.

## Defender's view
- **Treat server-side rendering as an outbound request.** Any feature that fetches or renders user-supplied content (HTML to PDF, URL previews, webhooks) can be aimed at internal targets. The renderer here will happily request `localhost` and internal-only services.
- **"Internal only" by source IP isn't access control.** Gating `/admin` on the request coming from localhost fails the moment something *on* the host (the PDF renderer) can be driven to make the request. Put real authentication on admin functionality.
- **Lock down the renderer.** Disable local file access and block internal/loopback addresses in the converter, allow-list what it may fetch, or render in an isolated network namespace with no route to internal services.
- **Don't expose the dev server.** A Flask/`werkzeug` app on port 5000 next to the real site suggests a development server in production; that's extra attack surface.

## Lessons learned
- A `403` is often more interesting than a `404` — it says "this exists, you just can't have it," which is a pointer to something worth reaching another way.
- The giveaway for SSRF was *where* the work happens: the server builds the PDF, so the server makes the requests. Testing with a harmless internal URL first confirmed the primitive before I had a target.
- Simple enumeration (`gobuster`) was the bridge between "this looks like SSRF" and "here's the internal page to hit."

---

*Note: this is a learning room. I used an AI assistant for hints on the SSRF angle and some command syntax; the recon and exploitation were hands-on. Noting it for transparency.*
