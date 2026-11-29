---
name: c-http-and-websocket-servers
description: >-
  Guides building high-performance, standards-compliant HTTP/1.1 and WebSocket
  servers in C based on RFC 9110 (HTTP Semantics), RFC 9112 (HTTP/1.1), RFC
  9931 (Optimistic Upgrade Security), RFC 6455/7936/8307/8441 (WebSockets), and
  Beej's Guide to Network Programming: zero-allocation state-machine HTTP
  parsing, request-smuggling and response-splitting defenses, non-blocking
  poll/epoll/kqueue event loops, partial-send buffering, and WebSocket
  handshakes and binary frame codecs. Use when writing C web servers, HTTP
  parsers, reverse proxies, or WebSocket endpoints.
---

# C HTTP/1.1 & WebSocket Servers (RFC 9110/9112/9931, RFC 6455, Beej)

Event-driven C web server architecture, wire-level HTTP/1.1 parsing, smuggling defenses, and WebSocket framing synthesized from **RFC 9110**, **RFC 9112**, **RFC 9931 (2026)**, **RFC 6455 / 7936 / 8307 / 8441**, and **Beej's Guide to Network Programming**.

## Core Server & Protocol Rules

### 1. Non-Blocking Event-Loop Architecture (Beej §7.2–7.4)
- **One thread per core, non-blocking `O_NONBLOCK` sockets:** Multiplex thousands of concurrent connections with `poll()` (portable POSIX) or `kqueue` (macOS/BSD) / `epoll` (Linux) instead of spawning a thread per client.
- **State machine per connection:** Because `recv()` may split an HTTP header mid-token (or deliver two pipelined requests in one read!), accumulate bytes in a bounded per-connection buffer and advance a stateful parser (`CONN_READING_HEADERS` -> `CONN_READING_BODY` -> `CONN_WRITING` -> `CONN_WEBSOCKET`).
- **Partial `send()` & `POLLOUT` discipline (Beej §7.4):** `send()`/`write()` on non-blocking sockets returns fewer bytes than requested whenever the kernel send buffer fills. Track `write_offset`, **enable `POLLOUT` only while unsent bytes remain**, and clear `POLLOUT` as soon as the buffer drains (leaving `POLLOUT` armed on an idle socket causes a 100% CPU busy-spin!).
- **Slowloris & resource bounds:** Enforce hard caps on header byte size (e.g., 8–16 KB), header line count, body size (`413 Content Too Large`), URI length (`414 URI Too Long`), and idle/header-read deadlines (`408 Request Timeout`).

### 2. HTTP/1.1 Wire Parsing & Request-Smuggling Defenses (RFC 9110 & RFC 9112)
- **Strict header syntax (RFC 9112 §5):**
  - **Reject whitespace between `field-name` and `:`** (`Host : example.com` -> `400 Bad Request` + close!).
  - **Reject obsolete line folding (`obs-fold`):** Leading `SP`/`HTAB` continuation lines on headers must be rejected (`400`) in servers/proxies.
  - **Require exactly one valid `Host` header** in every HTTP/1.1 request (`400` if missing, duplicated, or malformed — RFC 9112 §3.2).
- **Anti-Request-Smuggling Body Framing (RFC 9112 §6.3):**
  1. **Reject any request containing BOTH `Transfer-Encoding` and `Content-Length`** with `400 Bad Request` and close the socket immediately!
  2. If `Transfer-Encoding` is present on a request and `chunked` is **not** the final encoding, respond `400 Bad Request` and **close the connection** (never determine request length by EOF).
  3. Reject multiple `Content-Length` headers or comma-lists unless identical; parse strictly as non-negative decimal without sign (`+`/`-`) or trailing junk, checking overflow.
- **Anti-Response-Splitting (RFC 9110 §5.5 / RFC 9112 §11.1):** Reject any outgoing header value containing raw `\r` (`0x0D`), `\n` (`0x0A`), or `\0` (`0x00`).
- **Path traversal defense:** URL-decode once, reject embedded `%00`, normalize `.`/`..` segments (or resolve via `openat` + `O_NOFOLLOW`), and ensure `HEAD` returns the exact headers of `GET` with zero body bytes (RFC 9110 §9.3.2).

### 3. Protocol Transitions (`Upgrade` / `CONNECT` — RFC 9931, March 2026)
- **Failed `CONNECT` MUST close the socket (RFC 9931 §8):** When a proxy/server rejects an HTTP/1.1 `CONNECT` request (even `407`), **always close the underlying TCP connection** without reading another request—otherwise optimistic client tunnel bytes get parsed as a smuggled second HTTP request!
- **Safe `Upgrade` (`101 Switching Protocols`):** Only honor non-HTTP upgrades (like `websocket`) on `GET` requests with no content (RFC 9931 §7.1). Clients must never send upgraded HTTP/1.1 protocol data optimistically before receiving `101` (`connect-udp` optimistic datagrams are forbidden on HTTP/1.x per RFC 9931 §6.3).

### 4. WebSocket Handshake & Binary Framing (RFC 6455, 7936, 8307, 8441)
- **HTTP/1.1 Handshake (RFC 6455 §4.2):** Verify `GET`, `HTTP/1.1+`, `Upgrade: websocket` (case-insensitive), `Connection` containing `Upgrade`, `Sec-WebSocket-Version: 13`, and 16-byte Base64 `Sec-WebSocket-Key`. Validate `Origin` to block Cross-Site WebSocket Hijacking (CSWSH). Compute `Sec-WebSocket-Accept = Base64(SHA1(key + "258EAFA5-E914-47DA-95CA-C5AB0DC85B11"))`.
  - *RFC Updates:* Support `/.well-known/` URIs on `ws`/`wss` (RFC 8307), validate negotiated `Sec-WebSocket-Protocol` tokens strictly against known server subprotocols (RFC 7936), and for HTTP/2 servers advertise `SETTINGS_ENABLE_CONNECT_PROTOCOL = 1` to accept single-stream Extended `CONNECT` with `:protocol = websocket` (RFC 8441).
- **Strict Frame Rules (RFC 6455 §5):**
  - **Masking:** Every client-to-server frame **MUST** have `MASK == 1` (if `0`, close immediately with `1002 Protocol Error`!). Every server-to-client frame **MUST** have `MASK == 0`.
  - **Control frames (`0x8` Close, `0x9` Ping, `0xA` Pong):** Must have `FIN == 1` (never fragmented!) and payload `<= 125` bytes; may arrive *in the middle* of a fragmented data message!
  - **Reserved bits & 64-bit length:** Reject non-zero `RSV1..3` unless an extension (e.g., `permessage-deflate`) was negotiated; in 64-bit extended length (`len == 127`), the MSB **must be `0`**. Validate UTF-8 on `0x1` text frames (`1007` on invalid UTF-8).

## Verification Workflow

```sh
# Compile parser/server with ASan + UBSan and fuzz edge-case wire inputs
cc -std=c11 -D_POSIX_C_SOURCE=200809L -O2 -Wall -Wextra -Wpedantic -Wconversion \
   -fsanitize=address,undefined -g http_server.c -o http_server
```

Test smuggling & framing edge cases explicitly with `nc` / raw byte buffers (`Transfer-Encoding` + `Content-Length`, `Field : val`, partial 1-byte reads, unmasked client WebSocket frames, interleaved `Ping` during fragmented `Text`).

## References
- [Zero-Allocation HTTP/1.1 Parser & Smuggling Defenses](./references/http11-parser-and-smuggling.md) — Compile-verified RFC 9112 request/header slice parser, chunked decoder rules, and smuggling checklist.
- [Non-Blocking `poll()` Event-Loop Server Blueprint](./references/event-loop-web-server.md) — Compile-verified stateful connection pool, `O_NONBLOCK` accept/read/write loop, and `POLLOUT` partial-send handling.
- [WebSocket Handshake, Wire Framing & RFC 8441/9931 Guide](./references/websocket-framing-and-upgrade.md) — Bit-exact RFC 6455 frame header parser/encoder, XOR unmasking, control-frame handling, and HTTP/2 Extended `CONNECT`.
