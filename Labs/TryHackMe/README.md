# TryHackMe Labs

Index of the TryHackMe rooms I have completed, grouped by vulnerability class and
the branch of security each one exercises. Each folder has its own `Anotations.md`
with the full walkthrough.

| Lab | Vulnerability / technique | Key tools | Branch |
|---|---|---|---|
| [Compiled](Compiled/) | Reverse engineering a compiled binary to read its logic and recover the flag | Ghidra | Reverse Engineering (low-level) |
| [Neighbour](Neighbour/) | Broken access control — changing the URL/parameter to reach the admin area | browser | Web — access control |
| [TakeOver](TakeOver/) | Subdomain enumeration -> secret subdomain leaked in the SSL certificate (SAN) -> subdomain takeover (unclaimed S3 bucket) | ffuf, curl, openssl | Web recon / DNS |
| [W1seGuy](W1seGuy/) | Cryptography — brute-forcing a repeating XOR key | netcat, scripting | Cryptography + networking |
| [MD2PDF](MD2PDF/) | SSRF / LFI via server-side HTML-to-PDF rendering -> reached an internal `/admin` endpoint | Docker listener, iframe payloads | Web — SSRF |

## Concepts picked up across these labs

- **Reverse engineering** — reading decompiled code (Ghidra) to understand a binary without the source.
- **Broken access control** — the app trusts the client; changing the request reaches things you shouldn't.
- **Subdomain enumeration & takeover** — subdomains can live on different servers; SSL certificates (the SAN field) leak hidden subdomains; a subdomain pointing at an unclaimed external service can be hijacked.
- **SNI vs Host** — in HTTPS the hostname is sent twice: SNI during the TLS handshake (to pick the certificate) and the Host header in the HTTP request (to pick the site). They must match, or the server answers `421 Misdirected Request`.
- **XOR / symmetric crypto** — a short repeating key can be brute-forced or recovered.
- **SSRF / LFI** — when a server fetches attacker-controlled URLs, it can be used as a proxy into internal services the attacker can't reach directly.

## Tool quick reference

- **curl** — HTTP(S)-aware client. Use for web content and APIs; it handles TLS, headers, redirects.
- **netcat (nc)** — raw TCP/UDP pipe. Use for custom TCP services, reverse shells, banner grabbing; you speak the protocol yourself.
- **ffuf** — fuzzer for directories and subdomains (via the Host header).
- **openssl s_client** — inspect a server's SSL certificate (subject, SAN, issuer, expiry).
- **Ghidra** — reverse-engineer / decompile binaries.
