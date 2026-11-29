# SEI CERT C Safe Arithmetic, Allocation, and TOCTOU-Free I/O

## 1. Safe Integer Arithmetic Without Overflow UB (`INT30-C`, `INT32-C`, `INT33-C`)

### Checked Addition & Multiplication (Portable Pre-Checks + Compiler Builtins)
```c
#include <limits.h>
#include <stdbool.h>
#include <stddef.h>
#include <stdint.h>
#include <stdlib.h>

/* Portable signed int addition check BEFORE executing `a + b` (CERT INT32-C) */
static inline bool safe_add_i32(int32_t a, int32_t b, int32_t *out)
{
#if defined(__GNUC__) || defined(__clang__)
    return !__builtin_add_overflow(a, b, out);
#else
    if ((b > 0 && a > INT32_MAX - b) || (b < 0 && a < INT32_MIN - b)) {
        return false;
    }
    *out = a + b;
    return true;
#endif
}

/* Portable signed division/remainder check guarding INT32_MIN / -1 (CERT INT33-C) */
static inline bool safe_div_i32(int32_t a, int32_t b, int32_t *out)
{
    if (b == 0 || (a == INT32_MIN && b == -1)) {
        return false;
    }
    *out = a / b;
    return true;
}

/* Overflow-checked dynamic array + header allocation (`hdr + count * elem`) */
void *safe_alloc_flex(size_t hdr_bytes, size_t count, size_t elem_bytes)
{
    size_t payload = 0;
    size_t total = 0;
#if defined(__GNUC__) || defined(__clang__)
    if (__builtin_mul_overflow(count, elem_bytes, &payload) ||
        __builtin_add_overflow(hdr_bytes, payload, &total)) {
        return NULL;
    }
#else
    if (elem_bytes != 0 && count > SIZE_MAX / elem_bytes) {
        return NULL;
    }
    payload = count * elem_bytes;
    if (hdr_bytes > SIZE_MAX - payload) {
        return NULL;
    }
    total = hdr_bytes + payload;
#endif
    return total == 0 ? malloc(1U) : malloc(total);
}
```

---

## 2. TOCTOU-Safe File Opening & Validation (`FIO45-C`, `FIO42-C`)

**Vulnerable TOCTOU pattern:** Calling `lstat(path, &st)` to verify a file isn't a symlink or world-writable, followed by `fopen(path, "r")`—an attacker can replace `path` with a symlink to `/etc/shadow` or a FIFO device (`FIO32-C`) in the microsecond window between `lstat` and `fopen`.

**Compliant pattern:** Open first with `O_NOFOLLOW | O_CLOEXEC | O_NONBLOCK`, then inspect `fstat(fd, &st)` on the **already-opened descriptor**:

```c
#define _POSIX_C_SOURCE 200809L
#include <fcntl.h>
#include <sys/stat.h>
#include <unistd.h>

int open_regular_untrusted_ro(const char *path, uid_t expected_owner)
{
    int flags = O_RDONLY | O_CLOEXEC | O_NONBLOCK;
#ifdef O_NOFOLLOW
    flags |= O_NOFOLLOW; /* refuse symlinks atomically at open() */
#endif

    int fd = open(path, flags);
    if (fd < 0) {
        return -1;
    }

    struct stat st;
    if (fstat(fd, &st) < 0 ||
        !S_ISREG(st.st_mode) ||               /* reject FIFOs / device nodes (FIO32-C) */
        st.st_uid != expected_owner ||        /* verify owner on opened inode */
        (st.st_mode & (S_IWGRP | S_IWOTH)) != 0) { /* reject group/world-writable */
        close(fd);
        return -1;
    }

    /* Clear O_NONBLOCK now that we confirmed it is a regular file */
    int cur = fcntl(fd, F_GETFL);
    if (cur < 0 || fcntl(fd, F_SETFL, cur & ~O_NONBLOCK) < 0) {
        close(fd);
        return -1;
    }
    return fd;
}
```

---

## 3. High-Frequency SEI CERT C Pitfalls Quick Table

| Rule ID | Hazard | Compliant Practice |
| :--- | :--- | :--- |
| `PRE31-C` | Side effects in unsafe macro args (`ABS(x++)`) | Use `static inline` functions or `_Generic` |
| `EXP33-C` | Reading uninitialized stack/heap memory | Initialize on declaration; harden with `-ftrivial-auto-var-init=zero` |
| `EXP44-C` | Side effects inside `sizeof(x++)` | Never mutate state inside `sizeof`, `_Alignof`, or `_Generic` |
| `STR31-C` | Off-by-one missing `'\0'` (`strncpy` truncation!) | Use `snprintf` or explicit length-checked `memcpy` + `dst[n] = '\0'` |
| `FIO30-C` | User string passed as format (`syslog(prio, msg)`) | Always pass literal format: `syslog(prio, "%s", msg)` (`-Wformat=2`) |
| `FIO37-C` | `strlen(fgets_buf)` truncated by embedded `'\0'` | Use `getline()` or `fread()` when input may contain `NUL` bytes |
| `FIO38-C` | Passing `FILE` by value (`FILE copy = * stdout;`) | Only ever pass `FILE *` pointers |
| `ENV32-C` | Calling `exit()` inside an `atexit()` handler | Return normally from `atexit` handlers |
| `ENV33-C` | `system(cmd)` shell injection | Use `fork()` + `execve()` with explicit `argv[]` and clean `envp[]` |
