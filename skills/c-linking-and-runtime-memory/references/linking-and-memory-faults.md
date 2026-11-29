# Linking, Symbol Interposition, Cache Locality, and Crash Diagnostics (Expert C Ch. 5 & 7)

## 1. Building & Inspecting Libraries (Linux ELF & macOS Mach-O)

### Static Archive (`.a`)
```sh
cc -std=c11 -Wall -Wextra -O2 -c math_ext.c -o math_ext.o
ar rcs libmath_ext.a math_ext.o
# Link archive AFTER callers on the command line:
cc main.c -L. -lmath_ext -o app
```

### Shared / Dynamic Library (`.so` / `.dylib`)
```sh
# Linux (.so)
cc -std=c11 -Wall -Wextra -O2 -fPIC -shared math_ext.c -o libmath_ext.so
cc main.c -L. -Wl,-rpath,'$ORIGIN' -lmath_ext -o app

# macOS (.dylib)
cc -std=c11 -Wall -Wextra -O2 -fPIC -dynamiclib math_ext.c \
   -install_name @rpath/libmath_ext.dylib -o libmath_ext.dylib
cc main.c -L. -Wl,-rpath,@loader_path -lmath_ext -o app
```

---

## 2. The Accidental Symbol Interposition Bug (Expert C Ch. 5, p. 109)

In C's flat global namespace, defining an exported function or variable with the same name as a standard or POSIX library symbol (e.g., `mktemp`, `read`, `write`, `select`, `poll`, `time`, `index`, `random`) silently **interposes** your symbol ahead of `libc`.

**Why this fails catastrophically:**
- Not only do *your* calls hit your function, internal calls *inside `libc` or third-party libraries* resolve to your function with completely different argument expectations, causing mysterious crashes inside standard library calls.
- **Prevention:**
  1. Mark every file-private function and variable `static` (compile with `-Wmissing-prototypes`).
  2. Prefix every exported API symbol with your module/library prefix (`net_poll()`, not `poll()`).
  3. On ELF/Mach-O shared libraries, hide internal symbols by default with `-fvisibility=hidden`.

---

## 3. CPU Cache Locality & Row-Major Traversal (Expert C Ch. 7, p. 155)

C lays out `int grid[ROWS][COLS]` sequentially by row: `grid[0][0], grid[0][1], ..., grid[0][COLS-1], grid[1][0], ...`.

```c
/* FAST: stride-1 sequential memory access — maximizes L1 cache-line hits */
for (size_t r = 0; r < ROWS; r++) {
    for (size_t c = 0; c < COLS; c++) {
        sum += grid[r][c];
    }
}

/* SLOW: stride-COLS jumps across cache lines and virtual memory pages */
for (size_t c = 0; c < COLS; c++) {
    for (size_t r = 0; r < ROWS; r++) {
        sum += grid[r][c];
    }
}
```

---

## 4. `SIGBUS` vs. `SIGSEGV` & Safe Unaligned Reads (Expert C Ch. 7, pp. 164–167)

### Safe Deserialization Without Alignment `SIGBUS` / Strict-Aliasing UB
Never cast an arbitrary byte buffer pointer (`const uint8_t *buf`) directly to `(const uint32_t *)(buf + 1)`—both ISO C (alignment + strict aliasing UB) and strict-alignment CPUs forbid it.

Use `memcpy`, which modern Clang/GCC optimizes down to a single unaligned load instruction on architectures that support it, and safe byte loads where required:

```c
#include <stdint.h>
#include <string.h>

static inline uint32_t load_u32_native(const uint8_t *p)
{
    uint32_t v;
    memcpy(&v, p, sizeof(v));
    return v;
}

/* Portable big-endian (network order) decode — immune to both alignment & endianness */
static inline uint32_t load_u32_be(const uint8_t *p)
{
    return ((uint32_t)p[0] << 24)
         | ((uint32_t)p[1] << 16)
         | ((uint32_t)p[2] << 8)
         |  (uint32_t)p[3];
}
```

### Safe Linked-List Free Loop (Avoiding Use-After-Free, p. 167)
```c
/* BROKEN: reads p->next AFTER p was freed! */
/* for (p = head; p != NULL; p = p->next) free(p); */

/* SAFE: stash next pointer before freeing current node */
for (struct node *p = head, *next = NULL; p != NULL; p = next) {
    next = p->next;
    free(p);
}
```
