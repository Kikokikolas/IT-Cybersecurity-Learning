# MD2PDF Lab Notes

## Challenge Description

Hello Hacker!

TopTierConversions LTD is proud to announce its latest and greatest product launch: MD2PDF.

This easy-to-use utility converts markdown files to PDF and is totally secure! Right...?

## Initial Reconnaissance

We start without a link to the web page, so we run an Nmap scan to identify open ports. Ports 22 (SSH), 80 (HTTP) and 5000 are open. Port 80 serves the public app, and port 5000 turns out to be the backend.

We enter `http://IP` in the browser and access a page where we can convert text into a PDF.

First, we look at the page source, but we do not see anything useful:

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta
      name="viewport"
      content="width=device-width, initial-scale=1, shrink-to-fit=no"
    />

    <link
      rel="stylesheet"
      href="./static/codemirror.min.css"/>

    <link
      rel="stylesheet"
      href="./static/bootstrap.min.css"/>


    <title>MD2PDF</title>
  </head>

  <body>
    <!-- Navigation -->
    <nav class="navbar navbar-expand-md navbar-dark bg-dark">
      <div class="container">
        <a class="navbar-brand" href="/"><span class="">MD2PDF</span></a>
      </div>
    </nav>

    <!-- Page Content -->
    <div class="container">
      <div class="">
        <div class="card mt-4">
          <textarea class="form-control" name="md" id="md"></textarea>
        </div>

        <div class="mt-3 d-grid gap-2 d-md-flex justify-content-md-end">
          <button id="convert" class="btn btn-primary" type="button">
            Convert to PDF
          </button>
        </div>
        <div class="mt-3">
          <div
            id="progress"
            class="progress"
            style="height: 30px; display: none"
          >
            <div
              class="progress-bar progress-bar-striped bg-success progress-bar-animated"
              role="progressbar"
              style="width: 100%"
              aria-valuenow="100"
              aria-valuemin="0"
              aria-valuemax="100"
            >
              Processing...
            </div>
          </div>
        </div>
      </div>
      <!-- /.row -->
    </div>
    <!-- /.container -->
  </body>
  <!-- jQuery CDN - Slim version (=without AJAX) -->
  <script
    src="./static/jquery-3.3.1.slim.min.js"></script>
  <!-- Bootstrap JS -->
  <script
    src="./static/bootstrap.bundle.min.js"></script>
  <!-- Custom -->
  <script
    src="./static/codemirror.min.js"></script>
  <script
    src="./static/markdown.js"></script>
  <script>
    $(document).ready(function () {
      var editor = CodeMirror.fromTextArea(document.getElementById("md"), {
        mode: "markdown",
        lineNumbers: true,
        tabSize: 2,
        lineWrapping: true,
      })
      $("#convert").click(function () {
        const data = new FormData()
        data.append("md", editor.getValue())
        $("#progress").show()

        fetch("/convert", {
          method: "POST",
          body: data,
        })
          .then((response) => response.blob())
          .then((data) => window.open(URL.createObjectURL(data)))
          .catch((error) => {
            $("#progress").hide()
            console.log(error)
          })
      })
    })
  </script>
</html>
```

## Conversion Script

This is the script that sends the Markdown to the server for conversion into a PDF.

The script sets up the markdown editor, sends its contents to the server, and opens the returned file.

```javascript
$(document).ready(function () {
  var editor = CodeMirror.fromTextArea(document.getElementById("md"), {
    mode: "markdown",
    lineNumbers: true,
    tabSize: 2,
    lineWrapping: true,
  })
})
```

It finds the `<textarea>` with `id="md"` and turns it into a CodeMirror editor.

The process goes like this:

```text
Markdown → POST /convert → server processes it → returned PDF
```

## HTML Rendering Test

To test the server, we try `<b>Hello</b>` to see whether it renders the text in bold. It does.

The server is processing HTML.

### Additional HTML and Character Encoding Observations

The `<h1>` and `<p>` tags were also rendered in the generated PDF.

The ASCII text `Paragrafo de teste` appeared normally, but the accented text `Parágrafo de teste` appeared as `ParÃ¡grafo de teste`. This suggests a character-encoding mismatch somewhere in the conversion path; the exact cause has not been confirmed.


The line `<meta charset="utf-8">` declares that the HTML page uses UTF-8, an encoding that supports characters like á, ç and à. This confirms the page's declared encoding, but it does not guarantee that the server or the PDF generator maintains UTF-8 throughout the conversion.

## Next Step: Out-of-Band SSRF Detection

Since the server renders HTML, the next question is: does the server itself
*fetch* external resources while building the PDF? Plain formatting tags
(`<b>`, `<h1>`, `<p>`) only style text, they do not force any network request.

To force a request, a resource-loading tag is needed (an embedded document,
an image, or an external stylesheet/script). The chosen tag's `src`/`href`
will point to a listener I control.

### Why run my own listener

The PDF alone does not prove the server fetched anything (an empty frame is
ambiguous: it could mean "did not try" or "tried and failed"). A controlled
listener removes the ambiguity:

```
[my listener]  <----- request -----  [MD2PDF server]
     |                                      |
  shows in log                       because the payload
  (proof + source IP)                points src at my IP
```

- If the request arrives in the log -> SSRF confirmed (out-of-band proof).
- The source IP in the log is the **lab server's** address seen from inside
  the network (my IP and the lab IP are different machines; I am learning the
  target's address, not confirming they match).

### Docker listener

A simple HTTP server that logs every request and its source IP:

```bash
docker run --rm -p 80:80 python:3-alpine python -m http.server 80
```

Each incoming request prints a line like:
`<SOURCE_IP> - - [date] "GET / HTTP/1.1" 200 -`

The `src` in the payload must use my **VPN IP** (the `tun0` interface,
check with `ip addr show tun0`), not my home/LAN IP, because the lab is only
reachable through the TryHackMe VPN.

### Chosen approach: Option A (confirm the mechanism first)

Run a listener, point a resource-loading tag at it, and watch the log to prove
the renderer makes outbound requests before pivoting to internal targets.

### TODO
- [x] Confirm tun0 IP (my VPN interface)
- [ ] Start Docker listener (see command above)
- [ ] Submit a resource-loading tag with src -> http://<MY_VPN_IP>:<PORT>/
- [ ] Check listener log for the incoming request
- [ ] Once confirmed -> pivot src to an internal target (Option B)

## HTML Tags: Formatting vs. Resource-Loading

All resource-loading tags share one idea: to render the page, the engine must
*go fetch* something located elsewhere. That fetch is a network request (or a
local file read) — which is exactly what SSRF abuses.

### Tag by tag

- `<iframe src="...">` - embeds a whole page/document inside the current one.
  The engine must fetch the `src` to draw it. The most versatile: accepts full
  pages and several URL schemes (`http://`, `file://`, `http://127.0.0.1`).
- `<img src="...">` - loads an image; the engine fetches the file to paint it.
  Simple and reliable to confirm the fetch mechanism.
- `<link href="...">` - loads an external resource, usually a CSS stylesheet.
- `<script src="...">` - loads external JS (renderer-dependent in PDF mode).
- `<object>` / `<embed>` - embed external content (PDFs, media, etc.).

### The pattern to remember

| Family | Examples | Makes a network request? |
|---|---|---|
| Text formatting only | `<b>`, `<h1>`, `<p>`, `<em>` | No |
| Loads external resource | `<iframe>`, `<img>`, `<link>`, `<script>`, `<object>` | Yes |

Any tag with a `src=` or `href=` attribute pointing outward is a potential
trigger to make the server fetch resources on my behalf.

Why `<iframe>` is the key for this lab: it accepts full pages and schemes like
`file://` and `http://127.0.0.1`, so after confirming the fetch it is the tag
that lets me read local files and reach internal services.

### Confirmation payload used (Option A)

```html
<iframe src="http://<MY_VPN_IP>:<PORT>/<identifiable-path>"></iframe>
```

Submitted via Convert, then checked the listener log for the identifiable path.
The source IP on that log line is the lab server's address (proof of SSRF).

## URL Schemes

A URL scheme is not a program that "runs" - it is a way of writing an address
that states *what kind* of resource it is and *how* to reach it. It does nothing
on its own: it is interpreted by whoever processes the URL. If the server's PDF
renderer processes it, it reads from the server's disk.

| Scheme | What it says | Who fetches |
|---|---|---|
| `http://` | "fetch this over the **network**, via HTTP" | goes to the network |
| `https://` | "same, but encrypted" | goes to the network |
| `ftp://` | "fetch via FTP" | goes to the network |
| `file://` | "read this from the **local filesystem**" | reads from disk |

Key idea: the bug is not `file://` itself. The bug is that the server accepts
*any* scheme I give it, with no validation. A safe app would allow only
`http`/`https` from trusted domains. This one restricts nothing, so it will
read its own disk via `file://`. That missing validation is the real flaw;
the scheme is just the tool that exploits it.

## Reading /etc/passwd (LFI proof-of-concept)

`file:///etc/passwd` does NOT give passwords (common myth). It is the system's
**account list** - one line per account. The classic proof-of-concept for LFI:
it always exists and is world-readable, so reading it confirms arbitrary file
read and gives useful recon.

Example line, 7 fields separated by `:` ->

```
root:x:0:0:root:/root:/bin/bash
```

| Field | Example | Meaning |
|---|---|---|
| 1 | `root` | username |
| 2 | `x` | password placeholder (real hash lives in `/etc/shadow`) |
| 3 | `0` | UID (user id; `0` = root) |
| 4 | `0` | GID (group id) |
| 5 | `root` | description / full name |
| 6 | `/root` | home directory |
| 7 | `/bin/bash` | login shell |

What it does NOT contain: passwords (only the `x` marker).

What I learn from it:
- which user accounts exist on the machine
- humans vs. services: real shells (`/bin/bash`, `/bin/sh`) = usually people;
  `/usr/sbin/nologin` or `/bin/false` = service accounts (cannot log in)
- who is privileged: UID `0` = root
- where accounts live (home directories)

### passwd vs. shadow

| File | Content | Who can read |
|---|---|---|
| `/etc/passwd` | account list (no passwords, just `x`) | everyone |
| `/etc/shadow` | password hashes | root only |

Trying to read `/etc/shadow` also tests the renderer's privilege level: if it
succeeds, the server process runs as root (misconfiguration); if "permission
denied", it runs as a normal user.

## Can the SSRF reach the database directly? No.

The iframe only speaks HTTP. Pointing it at `http://127.0.0.1:3306` sends HTTP
to a service that only understands MySQL -> mismatch, garbage or error. There is
no way to run a SQL query through an iframe: you cannot write `SELECT * FROM...`
inside a `src`. A database speaks its own protocol, not HTTP (same problem as
SSH on port 22).

Common DB ports and their protocols (none are HTTP):

| Database | Typical port | Protocol |
|---|---|---|
| MySQL / MariaDB | 3306 | MySQL protocol |
| PostgreSQL | 5432 | Postgres protocol |
| Redis | 6379 | RESP |
| MongoDB | 27017 | Mongo protocol |

### How to reach DB data instead (indirectly)

1. **Through the app** - the Flask app on :5000 is what talks to the DB. An
   internal endpoint that queries the DB will return the result as HTML. Use the
   app as the middleman -> this is why finding internal paths matters.
2. **Config files** - DB credentials often live in a config/source file, but
   `file://` is blocked on this target, so this route is closed here.
3. **Exception** - if the DB had an HTTP front-end (phpMyAdmin, Adminer,
   CouchDB, Elasticsearch - these DO speak HTTP), the iframe could reach it.
   Worth testing whether one runs on localhost.

Conclusion: talk to the DB raw via this SSRF -> no (wrong protocol). Reach DB
data through the app's internal endpoints -> yes.

## Attack Chain Summary

1. **Recon** - Nmap -> ports 22 (SSH), 80 (HTTP), 5000. Port 80 serves a
   Markdown-to-PDF converter.
2. **Read the source** - the JavaScript posts the input to `/convert`; the
   **server** is what renders it.
3. **Input test** - `<b>` and `<h1>` render in the PDF -> the server processes
   HTML, not just Markdown.
4. **Resource-loading tag** - tags like `<iframe>` force the renderer to *fetch*
   a resource.
5. **Out-of-band SSRF confirmation** - pointed `<iframe>` at my own listener;
   the request reached my log -> the server fetches on my behalf (SSRF proven).
6. **Pivot to internal** - swapped my IP for `127.0.0.1`; `http://127.0.0.1:5000`
   rendered the app -> reached the inside.
7. **`file://` attempt** - `file:///etc/passwd` returned Bad Request. The engine
   **blocks local file access**, so the LFI route is closed. (Useful signal, not
   a dead end: it told me to go via internal HTTP.)
8. **Internal path discovery** - since internal `http://` works, explored paths
   on port 5000. `/admin` returned the flag.

Root cause: the app renders attacker-controlled HTML with the **server's**
network position and privileges, and never validates what `src`/`href` may point
to. Whoever controls the HTML controls where the server fetches from.

## Remediation (how a security engineer would fix this)

Defense in depth - no single control, several layers:

### 1. Sanitize the input (don't render raw HTML)
- Treat the input as Markdown only. Render Markdown to a **safe subset** of HTML
  and **strip/escape** dangerous tags: `<iframe>`, `<img>`, `<object>`,
  `<embed>`, `<script>`, `<link>`, and any `src`/`href` to non-approved targets.
- Use an allowlist (only known-safe tags/attributes), never a blocklist.

### 2. Lock down the PDF renderer
- Disable local file access (e.g. wkhtmltopdf: `--disable-local-file-access`).
- Disable or restrict outbound requests; block non-HTTP schemes (`file://`,
  `gopher://`, `ftp://`, ...).
- Run the renderer headless with JavaScript disabled if not needed.

### 3. Network isolation (egress filtering)
- Run the renderer in a sandbox / separate network namespace with **no route**
  to `127.0.0.1`, link-local `169.254.169.254` (cloud metadata), or internal
  RFC1918 ranges. The renderer should only reach what it truly needs (ideally
  nothing).
- Validate the **resolved IP** of any allowed URL to stop DNS-rebinding.

### 4. Don't trust network position (fix the real weakness)
- `/admin` was reachable just because the request came from localhost. That is
  the deeper bug. Protect internal endpoints with **authentication/authorization**,
  not by hiding them behind a proxy. "Internal" is not a security boundary.

### 5. Least privilege
- Run the renderer as a low-privileged user, in a container, with a read-only
  filesystem, so even a successful file read exposes nothing sensitive.

Single most important fix: **never render untrusted HTML server-side.** Convert
Markdown to a sanitized HTML subset; the SSRF/LFI disappears at the source.
