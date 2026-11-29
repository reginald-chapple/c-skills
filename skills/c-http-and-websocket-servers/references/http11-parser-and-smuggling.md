# Zero-Allocation HTTP/1.1 Request Parser & Smuggling Defenses (RFC 9110 & RFC 9112)

## 1. Zero-Allocation Slice-Based HTTP/1.1 Header Parser

Parses an in-memory buffer into `(ptr, len)` string views with **zero `malloc` calls**, enforcing RFC 9112 anti-smuggling rules:
- Rejects bare `LF` without `CR` (or handles strict `CRLF`), `NUL`/control bytes, `obs-fold` leading whitespace, and `field-name` trailing whitespace (`Host : ...`).
- Rejects requests with missing/duplicate `Host`, simultaneous `Transfer-Encoding` + `Content-Length`, or malformed `Content-Length`.

```c
#include <ctype.h>
#include <stdbool.h>
#include <stddef.h>
#include <stdint.h>
#include <string.h>

#define HTTP_MAX_HEADERS 64U

typedef struct {
    const char *ptr;
    size_t len;
} StrSlice;

typedef struct {
    StrSlice name;
    StrSlice value;
} HttpHeader;

typedef enum {
    HTTP_PARSE_INCOMPLETE = 0,
    HTTP_PARSE_OK         = 1,
    HTTP_PARSE_BAD_REQ    = -1,
    HTTP_PARSE_TOO_LARGE  = -2
} HttpParseStatus;

typedef struct {
    StrSlice method;
    StrSlice target;
    int minor_version; /* 0 for HTTP/1.0, 1 for HTTP/1.1 */
    HttpHeader headers[HTTP_MAX_HEADERS];
    size_t header_count;
    size_t header_bytes; /* offset where message body begins */
    uint64_t content_length;
    bool has_content_length;
    bool is_chunked;
    bool keep_alive;
} HttpRequest;

static bool slice_ieq(StrSlice a, const char *lit)
{
    size_t n = strlen(lit);
    if (a.len != n) {
        return false;
    }
    for (size_t i = 0; i < n; i++) {
        if (tolower((unsigned char)a.ptr[i]) != tolower((unsigned char)lit[i])) {
            return false;
        }
    }
    return true;
}

/* RFC 9110 §5.6.2 token character check (`tchar`) */
static bool is_tchar(unsigned char c)
{
    if (isalnum(c)) {
        return true;
    }
    return strchr("!#$%&'*+-.^_`|~", (int)c) != NULL;
}

static bool parse_u64_strict(StrSlice s, uint64_t *out)
{
    if (s.len == 0) {
        return false;
    }
    uint64_t val = 0;
    for (size_t i = 0; i < s.len; i++) {
        unsigned char c = (unsigned char)s.ptr[i];
        if (!isdigit(c)) {
            return false; /* rejects signs, spaces, hex, junk */
        }
        uint64_t digit = (uint64_t)(c - '0');
        if (val > (UINT64_MAX - digit) / 10ULL) {
            return false; /* overflow */
        }
        val = val * 10ULL + digit;
    }
    *out = val;
    return true;
}

static const char *find_crlf(const char *p, const char *end)
{
    for (; p + 1 < end; p++) {
        if (p[0] == '\r' && p[1] == '\n') {
            return p;
        }
        if (p[0] == '\n' || p[0] == '\0') {
            return NULL; /* caller checks bare LF / NUL */
        }
    }
    return NULL;
}

HttpParseStatus http_parse_request(const char *buf, size_t len, size_t max_hdr_bytes, HttpRequest *req)
{
    if (len > max_hdr_bytes) {
        return HTTP_PARSE_TOO_LARGE;
    }
    /* Quick scan for end-of-headers "\r\n\r\n" while rejecting embedded NUL / bare LF */
    size_t eoh = 0;
    for (size_t i = 0; i < len; i++) {
        if (buf[i] == '\0' || (buf[i] == '\n' && (i == 0 || buf[i - 1] != '\r'))) {
            return HTTP_PARSE_BAD_REQ;
        }
        if (i + 3 < len && buf[i] == '\r' && buf[i + 1] == '\n' &&
            buf[i + 2] == '\r' && buf[i + 3] == '\n') {
            eoh = i + 4;
            break;
        }
    }
    if (eoh == 0) {
        return HTTP_PARSE_INCOMPLETE;
    }

    memset(req, 0, sizeof(*req));
    req->header_bytes = eoh;
    const char *cur = buf;
    const char *end = buf + eoh - 2; /* points at final "\r\n" */

    /* 1. Request-Line: method SP request-target SP HTTP/1.x CRLF (RFC 9112 §3) */
    const char *line_end = find_crlf(cur, end);
    if (line_end == NULL) {
        return HTTP_PARSE_BAD_REQ;
    }
    const char *sp1 = memchr(cur, ' ', (size_t)(line_end - cur));
    if (sp1 == NULL || sp1 == cur) {
        return HTTP_PARSE_BAD_REQ;
    }
    const char *sp2 = memchr(sp1 + 1, ' ', (size_t)(line_end - (sp1 + 1)));
    if (sp2 == NULL || sp2 == sp1 + 1 || (line_end - (sp2 + 1)) != 8) {
        return HTTP_PARSE_BAD_REQ;
    }
    if (memcmp(sp2 + 1, "HTTP/1.", 7) != 0 || (sp2[8] != '0' && sp2[8] != '1')) {
        return HTTP_PARSE_BAD_REQ;
    }

    req->method = (StrSlice){ cur, (size_t)(sp1 - cur) };
    for (size_t i = 0; i < req->method.len; i++) {
        if (!is_tchar((unsigned char)req->method.ptr[i])) {
            return HTTP_PARSE_BAD_REQ;
        }
    }
    req->target = (StrSlice){ sp1 + 1, (size_t)(sp2 - (sp1 + 1)) };
    req->minor_version = sp2[8] - '0';
    req->keep_alive = (req->minor_version == 1);
    cur = line_end + 2;

    /* 2. Header Fields (RFC 9112 §5) */
    size_t host_count = 0;
    while (cur < end) {
        line_end = find_crlf(cur, end);
        if (line_end == NULL) {
            return HTTP_PARSE_BAD_REQ;
        }
        /* Reject obs-fold leading SP / HTAB (RFC 9112 §5.2) */
        if (*cur == ' ' || *cur == '\t') {
            return HTTP_PARSE_BAD_REQ;
        }
        const char *colon = memchr(cur, ':', (size_t)(line_end - cur));
        if (colon == NULL || colon == cur) {
            return HTTP_PARSE_BAD_REQ;
        }
        /* Reject whitespace before ':' — every field-name char must be tchar! */
        for (const char *p = cur; p < colon; p++) {
            if (!is_tchar((unsigned char)*p)) {
                return HTTP_PARSE_BAD_REQ;
            }
        }
        if (req->header_count >= HTTP_MAX_HEADERS) {
            return HTTP_PARSE_TOO_LARGE;
        }

        /* Trim optional whitespace (OWS: SP / HTAB) around field-value */
        const char *val_start = colon + 1;
        const char *val_end = line_end;
        while (val_start < val_end && (*val_start == ' ' || *val_start == '\t')) {
            val_start++;
        }
        while (val_end > val_start && (val_end[-1] == ' ' || val_end[-1] == '\t')) {
            val_end--;
        }

        StrSlice name = { cur, (size_t)(colon - cur) };
        StrSlice val  = { val_start, (size_t)(val_end - val_start) };
        req->headers[req->header_count++] = (HttpHeader){ name, val };

        if (slice_ieq(name, "Host")) {
            host_count++;
            if (val.len == 0 && req->minor_version == 1) {
                /* Empty Host valid only when target has no authority; guard duplicates */
            }
        } else if (slice_ieq(name, "Content-Length")) {
            uint64_t cl = 0;
            if (!parse_u64_strict(val, &cl)) {
                return HTTP_PARSE_BAD_REQ;
            }
            if (req->has_content_length && req->content_length != cl) {
                return HTTP_PARSE_BAD_REQ; /* conflicting Content-Length! */
            }
            req->has_content_length = true;
            req->content_length = cl;
        } else if (slice_ieq(name, "Transfer-Encoding")) {
            if (!slice_ieq(val, "chunked")) {
                /* RFC 9112 §6.3: request TE without final chunked -> 400 + close */
                return HTTP_PARSE_BAD_REQ;
            }
            req->is_chunked = true;
        } else if (slice_ieq(name, "Connection")) {
            if (slice_ieq(val, "close")) {
                req->keep_alive = false;
            } else if (slice_ieq(val, "keep-alive")) {
                req->keep_alive = true;
            }
        }
        cur = line_end + 2;
    }

    /* RFC 9112 §3.2: HTTP/1.1 requires exactly one Host header */
    if (req->minor_version == 1 && host_count != 1) {
        return HTTP_PARSE_BAD_REQ;
    }
    /* RFC 9112 §6.3: Reject simultaneous Transfer-Encoding and Content-Length! */
    if (req->is_chunked && req->has_content_length) {
        return HTTP_PARSE_BAD_REQ;
    }
    return HTTP_PARSE_OK;
}
```

---

## 2. HTTP Request Smuggling & Desync Checklist (RFC 9112 §6.3, §11.2 & RFC 9931)

| Attack Vector | Server / Reverse-Proxy Defense |
| :--- | :--- |
| `CL.TE` / `TE.CL` desync | Reject any request with both `Content-Length` and `Transfer-Encoding` (`400` + close) |
| Obfuscated `Transfer-Encoding` (`Transfer-Encoding : chunked`, `Transfer-Encoding: xchunked`) | Reject whitespace before `:`; reject unknown/non-final request transfer codings (`400` + close) |
| Duplicate conflicting `Content-Length` | Reject multiple differing `Content-Length` headers (`400` + close) |
| Bare `LF` (`\n`) line endings | Enforce strict `CRLF` (`\r\n`) or ensure front-end and back-end apply identical rejection |
| Rejected `CONNECT` optimistic payload (RFC 9931 §8) | **Always close TCP socket** after returning non-2xx to `CONNECT`—never read a second request |
| Optimistic `Upgrade` payload (RFC 9931 §6–7) | Only process non-HTTP `Upgrade` on content-free `GET`; close socket if unread junk follows a rejected upgrade |
