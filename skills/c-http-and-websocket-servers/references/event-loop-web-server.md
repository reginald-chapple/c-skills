# Non-Blocking `poll()` Event-Loop Web Server Blueprint (Beej §7.2–7.4)

## 1. Per-Connection State Machine & `O_NONBLOCK` Helper

```c
#define _POSIX_C_SOURCE 200809L
#include <errno.h>
#include <fcntl.h>
#include <poll.h>
#include <stdbool.h>
#include <stddef.h>
#include <stdint.h>
#include <string.h>
#include <sys/socket.h>
#include <unistd.h>

#define CONN_READ_CAP  16384U
#define CONN_WRITE_CAP 16384U

typedef enum {
    CONN_CLOSED = 0,
    CONN_READING_REQ,
    CONN_WRITING_RESP,
    CONN_WEBSOCKET
} ConnState;

typedef struct {
    int fd;
    ConnState state;
    bool keep_alive;
    size_t rlen;
    size_t wlen;
    size_t wsent;
    char rbuf[CONN_READ_CAP];
    char wbuf[CONN_WRITE_CAP];
} HttpConn;

int set_nonblocking_cloexec(int fd)
{
    int flags = fcntl(fd, F_GETFL, 0);
    if (flags < 0 || fcntl(fd, F_SETFL, flags | O_NONBLOCK) < 0) {
        return -1;
    }
    int fdflags = fcntl(fd, F_GETFD, 0);
    if (fdflags < 0 || fcntl(fd, F_SETFD, fdflags | FD_CLOEXEC) < 0) {
        return -1;
    }
    return 0;
}
```

---

## 2. Handling Non-Blocking Reads & Partial Sends Without Busy-Spinning

Key rules from Beej §7.2–7.4:
1. **`accept()` loop:** When `listen_fd` is readable (`POLLIN`), call `accept()` in a loop until `EAGAIN`/`EWOULDBLOCK` so bursts of incoming connections drain immediately.
2. **Event mask updates:**
   - Set `events = POLLIN` when waiting for request bytes (`CONN_READING_REQ`).
   - Set `events = POLLOUT` **only** when `wsent < wlen` (`CONN_WRITING_RESP`).
   - In `CONN_WEBSOCKET` (full-duplex), set `POLLIN | ((wsent < wlen) ? POLLOUT : 0)`.
3. **Pipelined / keep-alive preservation:** After handling a complete request of `consumed` bytes, `memmove(c->rbuf, c->rbuf + consumed, c->rlen - consumed)`—never `c->rlen = 0`, which silently drops pipelined bytes already read from the socket!

```c
void conn_close(HttpConn *c, struct pollfd *pfd)
{
    if (c->fd >= 0) {
        close(c->fd);
    }
    c->fd = -1;
    c->state = CONN_CLOSED;
    c->rlen = c->wlen = c->wsent = 0;
    pfd->fd = -1;
    pfd->events = 0;
}

/* Flush queued response bytes on POLLOUT; transitions back to keep-alive or closes */
void conn_on_writable(HttpConn *c, struct pollfd *pfd)
{
    while (c->wsent < c->wlen) {
        ssize_t n = send(c->fd, c->wbuf + c->wsent, c->wlen - c->wsent, 0);
        if (n < 0) {
            if (errno == EINTR) {
                continue;
            }
            if (errno == EAGAIN || errno == EWOULDBLOCK) {
                pfd->events = POLLOUT; /* wait for socket buffer space */
                return;
            }
            conn_close(c, pfd);
            return;
        }
        c->wsent += (size_t)n;
    }

    /* Entire response sent! Disarm POLLOUT immediately so poll() doesn't spin */
    c->wlen = c->wsent = 0;
    if (c->keep_alive) {
        c->state = CONN_READING_REQ;
        pfd->events = POLLIN;
    } else {
        conn_close(c, pfd);
    }
}
```

---

## 3. Scaling Beyond `poll()`: `kqueue` (macOS/BSD) & `epoll` (Linux)

`poll()` scans `O(N)` descriptors per wakeup (great up to ~1,000–2,000 connections). For 10k–100k concurrent C connections (C10K+):
- **Linux (`<sys/epoll.h>`):** `epoll_create1(EPOLL_CLOEXEC)` + `epoll_ctl` + `epoll_wait` (`O(active_events)`). Use `EPOLLONESHOT` if dispatching across worker threads.
- **macOS / *BSD (`<sys/event.h>`):** `kqueue()` + `kevent()` (`EVFILT_READ`, `EVFILT_WRITE`, `EVFILT_TIMER`).
- **Zero-copy static files:** Use `sendfile()` (Linux / macOS / FreeBSD—note signature differs slightly per OS, so isolate behind `platform_sendfile()`) to stream static assets straight from page cache to NIC without copying through user space.
