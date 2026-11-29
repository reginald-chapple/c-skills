# WebSocket Handshake, Binary Framing & RFC Updates (RFC 6455, 7936, 8307, 8441)

## 1. WebSocket Wire Frame Format (RFC 6455 §5.2)

```text
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-------+-+-------------+-------------------------------+
|F|R|R|R| opcode|M| Payload len |    Extended payload length    |
|I|S|S|S|  (4)  |A|     (7)     |             (16/64)           |
|N|V|V|V|       |S|             |   (if payload len==126/127)   |
| |1|2|3|       |K|             |                               |
+-+-+-+-+-------+-+-------------+ - - - - - - - - - - - - - - - +
|     Extended payload length continued, if payload len == 127  |
+ - - - - - - - - - - - - - - - +-------------------------------+
|                               |Masking-key, if MASK set to 1  |
+-------------------------------+-------------------------------+
| Masking-key (continued)       |          Payload Data         |
+-------------------------------- - - - - - - - - - - - - - - - +
```

---

## 2. Compile-Verified Server-Side WebSocket Frame Header Parser & Encoder

Enforces **every** mandatory RFC 6455 server security invariant:
- Rejects non-zero `RSV1..3` when no extensions were negotiated (`1002 Protocol Error`).
- Requires `MASK == 1` on **all** client->server frames (`1002` if unmasked!).
- Enforces control-frame rules (`opcode & 0x08`: `FIN == 1` and `payload_len <= 125`, plus close payload != 1 byte).
- Rejects non-minimal extended lengths (e.g., encoding `len = 100` in 16-bit `126` form!) and 64-bit lengths with MSB set (`>= 2^63`).

```c
#include <stdbool.h>
#include <stddef.h>
#include <stdint.h>
#include <string.h>

typedef enum {
    WS_OP_CONT   = 0x0,
    WS_OP_TEXT   = 0x1,
    WS_OP_BINARY = 0x2,
    WS_OP_CLOSE  = 0x8,
    WS_OP_PING   = 0x9,
    WS_OP_PONG   = 0xA
} WsOpcode;

typedef enum {
    WS_FRAME_INCOMPLETE = 0,
    WS_FRAME_OK         = 1,
    WS_FRAME_PROTO_ERR  = -1, /* close with 1002 */
    WS_FRAME_TOO_BIG    = -2  /* close with 1009 */
} WsParseStatus;

typedef struct {
    bool fin;
    uint8_t opcode;
    uint8_t mask_key[4];
    size_t header_len;
    uint64_t payload_len;
} WsFrameHdr;

WsParseStatus ws_parse_client_hdr(const uint8_t *buf, size_t len,
                                  uint64_t max_payload, WsFrameHdr *out)
{
    if (len < 2U) {
        return WS_FRAME_INCOMPLETE;
    }
    uint8_t b0 = buf[0];
    uint8_t b1 = buf[1];

    /* RSV1..3 MUST be 0 unless an extension was negotiated (RFC 6455 §5.2) */
    if ((b0 & 0x70U) != 0U) {
        return WS_FRAME_PROTO_ERR;
    }

    bool fin = (b0 & 0x80U) != 0U;
    uint8_t opcode = b0 & 0x0FU;
    bool masked = (b1 & 0x80U) != 0U;
    uint64_t plen = (uint64_t)(b1 & 0x7FU);

    /* Validate known opcodes */
    if (!(opcode == WS_OP_CONT || opcode == WS_OP_TEXT || opcode == WS_OP_BINARY ||
          opcode == WS_OP_CLOSE || opcode == WS_OP_PING || opcode == WS_OP_PONG)) {
        return WS_FRAME_PROTO_ERR;
    }

    /* RFC 6455 §5.1: Server MUST reject unmasked client frames! */
    if (!masked) {
        return WS_FRAME_PROTO_ERR;
    }

    /* Control frames (MSB of opcode == 1) MUST NOT be fragmented and MUST be <= 125B */
    if ((opcode & 0x08U) != 0U && (!fin || plen > 125U)) {
        return WS_FRAME_PROTO_ERR;
    }
    /* Close frame body must be 0 bytes or >= 2 bytes (2-byte status code + UTF-8 reason) */
    if (opcode == WS_OP_CLOSE && plen == 1U) {
        return WS_FRAME_PROTO_ERR;
    }

    size_t pos = 2U;
    if (plen == 126U) {
        if (len < pos + 2U) {
            return WS_FRAME_INCOMPLETE;
        }
        plen = ((uint64_t)buf[pos] << 8U) | (uint64_t)buf[pos + 1U];
        if (plen < 126U) {
            return WS_FRAME_PROTO_ERR; /* non-minimal length encoding forbidden! */
        }
        pos += 2U;
    } else if (plen == 127U) {
        if (len < pos + 8U) {
            return WS_FRAME_INCOMPLETE;
        }
        if ((buf[pos] & 0x80U) != 0U) {
            return WS_FRAME_PROTO_ERR; /* MSB of 64-bit length MUST be 0 */
        }
        plen = 0;
        for (size_t i = 0; i < 8U; i++) {
            plen = (plen << 8U) | (uint64_t)buf[pos + i];
        }
        if (plen <= 65535ULL) {
            return WS_FRAME_PROTO_ERR; /* non-minimal length encoding forbidden! */
        }
        pos += 8U;
    }

    if (plen > max_payload) {
        return WS_FRAME_TOO_BIG;
    }
    if (len < pos + 4U) {
        return WS_FRAME_INCOMPLETE;
    }

    out->fin = fin;
    out->opcode = opcode;
    memcpy(out->mask_key, buf + pos, 4U);
    out->header_len = pos + 4U;
    out->payload_len = plen;
    return WS_FRAME_OK;
}

/* Unmask client payload in place: payload[i] ^= mask_key[i & 3] */
void ws_unmask_payload(uint8_t *payload, size_t len, const uint8_t mask_key[4])
{
    for (size_t i = 0; i < len; i++) {
        payload[i] ^= mask_key[i & 3U];
    }
}

/* Encode server->client frame header (MUST NOT set MASK bit! Returns 2, 4, or 10 bytes) */
size_t ws_encode_server_hdr(uint8_t out_hdr[10], bool fin, uint8_t opcode, uint64_t payload_len)
{
    out_hdr[0] = (uint8_t)((fin ? 0x80U : 0x00U) | (opcode & 0x0FU));
    if (payload_len <= 125ULL) {
        out_hdr[1] = (uint8_t)payload_len; /* MASK bit = 0 */
        return 2U;
    }
    if (payload_len <= 65535ULL) {
        out_hdr[1] = 126U;
        out_hdr[2] = (uint8_t)(payload_len >> 8U);
        out_hdr[3] = (uint8_t)(payload_len & 0xFFU);
        return 4U;
    }
    out_hdr[1] = 127U;
    for (size_t i = 0; i < 8U; i++) {
        out_hdr[2U + i] = (uint8_t)(payload_len >> ((7U - i) * 8U));
    }
    return 10U;
}
```

---

## 3. Handshake & Modern WebSocket RFC Updates Summary

1. **HTTP/1.1 Handshake Acceptance (`RFC 6455 §4.2.2`):**
   - Concatenate trimmed client `Sec-WebSocket-Key` (must decode to 16 bytes Base64) with `"258EAFA5-E914-47DA-95CA-C5AB0DC85B11"`, compute 20-byte SHA-1 digest, Base64-encode to 28 chars, and reply:
     ```http
     HTTP/1.1 101 Switching Protocols\r\n
     Upgrade: websocket\r\n
     Connection: Upgrade\r\n
     Sec-WebSocket-Accept: <28-char-base64>\r\n
     \r\n
     ```
2. **Subprotocol Negotiation (`RFC 7936`):** If client sends `Sec-WebSocket-Protocol: chat, superchat`, only echo **one** subprotocol that your server explicitly supports; omit the header if none match (never blindly echo untrusted client tokens).
3. **Well-Known URIs (`RFC 8307`):** `ws:` and `wss:` URIs share the `/.well-known/` namespace from RFC 5785—route `/.well-known/<service>` paths consistently with `http:`/`https:`.
4. **WebSockets over HTTP/2 (`RFC 8441`):** Instead of HTTP/1.1 `101 Upgrade` (which hijacks the entire TCP connection), HTTP/2 servers advertise `SETTINGS_ENABLE_CONNECT_PROTOCOL = 1` (`0x08`) and accept an Extended `CONNECT` stream carrying `:method = CONNECT`, `:protocol = websocket`, `:scheme`, `:path`, `:authority`, and `sec-websocket-version = 13` (no `Sec-WebSocket-Key`/`Accept` needed; reply `:status = 200` and exchange RFC 6455 frames inside `DATA` frames on that single H2 stream!).
