# Wireshark Traffic Analysis: DNS, TCP Handshake, and Plaintext HTTP

Captured and analyzed my own web traffic on macOS using Wireshark 4.6.4
while visiting neverssl.com, a site that deliberately uses plain HTTP.

## 1. DNS Resolution
My Mac sent A and AAAA queries for the site's hostname and received the
server address 34.223.124.45 (IPv4), along with an IPv6 address.
Evidence: 08-dns.png

## 2. TCP Three-Way Handshake
Filter used: `tcp.stream eq 47`
Sequence: SYN, SYN-ACK, ACK to the server on port 80.
The first SYN was retransmitted three times (about 3 seconds) before the
server replied, which explains why the page loaded slowly.
Evidence: 09-tcp-handshake.png, 10-failed-handshake.png

## 3. Plaintext HTTP
Using Follow HTTP Stream, I could read the full conversation, including
the GET request, Host header, browser User-Agent, the 301 redirect,
and the 200 OK response, all in cleartext.
Evidence: 11-http-plaintext.png

## Why This Matters
HTTP sends everything unencrypted. Anyone on the same network, such as
public Wi-Fi, could read this traffic. If a login form used HTTP, the
username and password would be visible too. HTTPS encrypts this traffic
with TLS, which is why modern sites use it.

## Skills Demonstrated
Packet capture, display filters, protocol analysis (DNS, TCP, HTTP),
TCP stream reconstruction, and network troubleshooting.

## Files
- `neverssl-capture.pcapng`: filtered capture (open in Wireshark)
