# Ten network tools in CobaltC

Each tool is one standalone `.cb` file with its build line and usage in the header comment. All ten compile cleanly, `cobc -v` reports "lowered pathless and decided" for each, and the 32 unit tests across nine of the files pass (`nc` has none; it was checked from the shell). The files are formatted with `cobfmt`.

The protocols are written here, on the standard library's sockets, not taken from its HTTP client or server. The standard library is used as the independent judge in tests where it can be, and each tool was also checked against an outside program.

| File | What it is | How it was checked |
|---|---|---|
| `ipcalc.cb` | Subnet calculator for IPv4 and IPv6: describes a block, splits it, turns a range into the fewest CIDR blocks, merges a list of blocks | unit tests, including 300 random merges compared address by address with a brute-force map |
| `dnsq.cb` | DNS lookup that builds and decodes the packets itself (UDP, TCP fallback, EDNS0, compressed names); `--trace` resolves from the root servers down | hand-built packets, truncated and random input, a loopback responder; live answers match `dig` |
| `portscan.cb` | Parallel TCP connect scanner with banner grabbing | loopback listeners of three kinds plus a closed port; all 65,535 local ports in 1.0 s |
| `nc.cb` | Netcat: TCP and UDP, connect and listen, hex dump of the traffic | a 3 MB random file moved in both directions, to and from the system's `nc`, byte-identical |
| `httpd.cb` | Static file server: keep-alive, byte ranges, 304 by ETag or date, directory listings, refusal of paths that leave the directory | end-to-end test with the standard library's client and hand-written requests; `curl`; `ab` (25,000 requests, none failed) |
| `hbench.cb` | HTTP load generator with a latency histogram and percentiles | percentiles within 3.2% of exact ones on 100,000 values; responses with all three kinds of body; rate agrees with `ab` |
| `wschat.cb` | WebSocket (RFC 6455) chat server with a browser page, and a terminal client | the RFC's own key and frame examples; a room test with fragments, pings and rule-breakers; Python's `websockets` library as a client |
| `socks5.cb` | SOCKS5 proxy (RFC 1928) with optional login (RFC 1929) | a megabyte each way through it; `curl --socks5-hostname` over HTTP and HTTPS |
| `tlsprobe.cb` | TLS inspector: what was negotiated, the certificate chain decoded, days left; `--probe` tries every key-exchange group and cipher suite | subject, issuer, serial, dates and fingerprint match `openssl x509` on the same certificate |
| `sntp.cb` | NTP client that combines several servers with Marzullo's algorithm, and a small NTP server | Marzullo against brute force on 500 random cases; client against its own server; a Python client against the server |

## Measured on this machine (4 cores, loopback)

- `httpd` serving a 20 KiB file to `ab` with 50 kept-alive connections: about 16,700 requests/s. `hbench` measured the same server at about 16,300 requests/s.
- `httpd` with a new connection per request: about 5,600 requests/s.
- `portscan -p all -j 256` against localhost: 65,535 ports in 1.0 s.
- `dnsq --trace www.wikipedia.org`: 6 queries from the root, about 1 s.
- `sntp` against six public servers: all six agreed; this clock was about 1 ms from their time.

## Limits worth knowing

- `tlsprobe` speaks TLS 1.3 only, because the standard library does. A server that offers only TLS 1.2 is reported as a failed handshake, with a note saying so. A chain that does not verify is reported with the reason, but its certificates cannot be shown, since the library gives no stream for one.
- `hbench` measures plain `http://` only, and sends only GET.
- `httpd` serves GET and HEAD only, one byte range per request, and no compression.
- `socks5` offers CONNECT only (no BIND, no UDP ASSOCIATE). It refuses to listen beyond loopback without a login unless `--open` is given.
- `wschat` writes to every member under one lock, with a 2-second write timeout, so one stalled client can hold the room up for up to 2 seconds before it is dropped. I did not open the chat page in a browser; the socket behind it was tested with three clients.
- `nc` serves one connection per run. At a terminal it ends when the peer closes; with a file or pipe as input it keeps sending.
- `sntp` reads the wall clock to about a millisecond's edge and never sets it.
- `dnsq --trace` uses IPv4 name servers only and does not validate DNSSEC.
- Servers use a thread per connection (capped at 256 or 512), not an event loop.

## A compiler bug found on the way

`f()?[i]` called `f` twice. `cobc-bug-found.txt` has a 30-line reproduction and how it showed up in `socks5.cb`. It is fixed as of compiler commit ac6716d (2026-12-13), and `socks5.cb` no longer works around it.

## Running everything

```
for f in *.cb; do cobc -o "${f%.cb}" "$f"; done
for f in *.cb; do grep -q '^unittest' "$f" && cobc --unittest --run "$f"; done
```

The loopback tests bind port 0, so they do not collide with anything running. `dnsq`, `tlsprobe` and `sntp` need the internet for their live modes; their unit tests do not.
