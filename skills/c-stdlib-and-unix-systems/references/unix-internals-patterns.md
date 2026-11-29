# UNIX Systems Internals Blueprints (K&R2 Ch. 8)

## 1. Robust Buffered Syscall Copy Loop (Ch. 8.2–8.3)

Unlike naive examples, production POSIX code handles short `write()` calls and `EINTR` retries:

```c
#include <errno.h>
#include <unistd.h>

static int write_all(int fd, const char *buf, size_t n)
{
    size_t written = 0;
    while (written < n) {
        ssize_t r = write(fd, buf + written, n - written);
        if (r < 0) {
            if (errno == EINTR) {
                continue;
            }
            return -1;
        }
        written += (size_t)r;
    }
    return 0;
}

int copy_fd(int in_fd, int out_fd)
{
    char buf[8192];
    for (;;) {
        ssize_t n = read(in_fd, buf, sizeof(buf));
        if (n == 0) {
            return 0; /* EOF */
        }
        if (n < 0) {
            if (errno == EINTR) {
                continue;
            }
            return -1;
        }
        if (write_all(out_fd, buf, (size_t)n) < 0) {
            return -1;
        }
    }
}
```

---

## 2. How `stdio` `FILE` & `getc` Work (K&R2 §8.5, pp. 176–178)

K&R's minimal buffered `FILE` design shows why `getc()` is fast:

```c
typedef struct _iobuf {
    int cnt;     /* characters left in buffer */
    char *ptr;   /* next character position */
    char *base;  /* location of allocated buffer */
    int flag;    /* mode/status bits: _READ, _WRITE, _UNBUF, _EOF, _ERR */
    int fd;      /* underlying OS file descriptor */
} MY_FILE;

#define my_getc(p) (--(p)->cnt >= 0 ? (unsigned char)*(p)->ptr++ : _fillbuf(p))
```
- Normal case: a single decrement + pointer dereference in user space—**zero syscalls**.
- Slow path (`cnt < 0`): `_fillbuf(p)` lazily `malloc`s the buffer on first read, executes one `read(p->fd, p->base, bufsize)`, resets `p->ptr = p->base`, sets `_EOF` or `_ERR` if `<= 0`, and returns the first byte.

---

## 3. Portable Directory Walker (`fsize`, K&R2 §8.6 modernized to POSIX `<dirent.h>`)

K&R's Ch. 8.6 `fsize` / `dirwalk` recursively walks directories and prints file sizes:
- Call `stat(path, &stbuf)` (or `lstat` to avoid following symlink loops).
- Test `S_ISDIR(stbuf.st_mode)` rather than raw `(stbuf.st_mode & S_IFMT) == S_IFDIR`.
- Open with `opendir(dir)`, iterate `struct dirent *dp = readdir(dfd)`, skip `strcmp(dp->d_name, ".") == 0 || strcmp(dp->d_name, "..") == 0`.
- Build child paths safely with `snprintf(child, sizeof(child), "%s/%s", dir, dp->d_name)` and check for truncation (`len < 0 || (size_t)len >= sizeof(child)`).
- Always `closedir(dfd)` on exit.

---

## 4. K&R Free-List Storage Allocator (`malloc` / `free`, K&R2 §8.7, pp. 185–189)

### Alignment Header
```c
#include <stddef.h>

typedef max_align_t Align; /* K&R2 uses `long`; C11 `max_align_t` guarantees strict alignment */

union header {
    struct {
        union header *ptr; /* next block on circular free list */
        size_t size;       /* size of this block in Header units (including header) */
    } s;
    Align x;               /* force worst-case alignment */
};
typedef union header Header;
```

### Core Mechanics
1. **Unit rounding:** `nunits = (nbytes + sizeof(Header) - 1) / sizeof(Header) + 1;` (payload rounded up + 1 unit for the `Header` itself).
2. **Next-fit circular search (`freep`):** Starts from the previous allocation site to avoid clustering small fragments at the front.
   - Exact fit (`p->s.size == nunits`): unlink `p` from the ring.
   - Larger block (`p->s.size > nunits`): split from the **tail end** (`p->s.size -= nunits; p += p->s.size; p->s.size = nunits;`) so the remaining block stays linked in place.
   - Return `(void *)(p + 1)` — pointer just past the `Header`.
3. **Refilling (`morecore`):** Requests at least `NALLOC` (1024) units from the OS and inserts the chunk via `free()` so it merges automatically.
   - *Modern OS note:* `sbrk()` is deprecated on macOS/modern systems; real allocators use `mmap(NULL, bytes, PROT_READ | PROT_WRITE, MAP_PRIVATE | MAP_ANON, -1, 0)` (or allocate inside a fixed arena for learning/embedded work).
4. **Address-ordered coalescing (`free`):** Steps back to `bp = (Header *)ap - 1`, finds its sorted address slot in the ring (handling wraparound when `p >= p->s.ptr`), then merges with its upper neighbor (`bp + bp->s.size == p->s.ptr`) and/or lower neighbor (`p + p->s.size == bp`).
5. **Portability caveat noted by K&R (p. 187):** Comparing pointers across distinct OS chunks with `<`/`>` is technically undefined by ISO C (which only defines relational pointer comparisons within the same array), though it works on flat-address-space architectures—or cleanly inside a single contiguous arena array.
