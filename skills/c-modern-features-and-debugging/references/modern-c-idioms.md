# Modern C99 / C11 / C23 Idioms Reference (C in a Nutshell + C11/C23)

## 1. Designated Initializers, Compound Literals & Options Struct Pattern

Idiomatic C replacement for default/named function arguments:

```c
#include <inttypes.h>
#include <stdalign.h>
#include <stdbool.h>
#include <stddef.h>
#include <stdint.h>
#include <stdio.h>

typedef struct {
    const char *host;
    uint16_t port;
    uint32_t timeout_msecs;
    bool tls_enabled;
} ConnectOpts;

int net_connect_opts(const ConnectOpts *opts);

/* Convenience macro wrapping a compound literal with sensible defaults */
#define NET_CONNECT(...) \
    net_connect_opts(&(const ConnectOpts){ \
        .host = "127.0.0.1", \
        .port = 443, \
        .timeout_msecs = 5000u, \
        .tls_enabled = true, \
        __VA_ARGS__ \
    })
```
*Note:* Overriding designated fields in the same initializer list is valid C99+, though Clang emits `-Winitializer-overrides` unless suppressed or ordered cleanly; passing explicit fields to `&((const ConnectOpts){ .host = "db.internal", .port = 5432 })` is warning-free everywhere, with unspecified fields guaranteed zeroed.

---

## 2. Portable Fixed-Width Format Specifiers (`<inttypes.h>`)

| Type | Print Decimal | Print Hex | Scan Decimal |
| :--- | :--- | :--- | :--- |
| `int32_t` / `uint32_t` | `PRId32` / `PRIu32` | `PRIx32` | `SCNd32` / `SCNu32` |
| `int64_t` / `uint64_t` | `PRId64` / `PRIu64` | `PRIx64` | `SCNd64` / `SCNu64` |
| `intptr_t` / `uintptr_t` | `PRIdPTR` / `PRIuPTR` | `PRIxPTR` | `SCNdPTR` / `SCNuPTR` |
| `size_t` / `ptrdiff_t` | `%zu` / `%td` | `%zx` | `%zu` / `%td` |

```c
void log_packet(uint64_t seq, size_t payload_bytes)
{
    printf("seq=%" PRIu64 " len=%zu (0x%016" PRIx64 ")\n", seq, payload_bytes, seq);
}
```

---

## 3. `restrict` Vectorizable Kernel & `static inline` Header Helper

```c
static inline void saxpy(size_t n, float alpha,
                         const float *restrict x,
                         float *restrict y)
{
    for (size_t i = 0; i < n; i++) {
        y[i] = alpha * x[i] + y[i];
    }
}
```

---

## 4. C11 `_Static_assert`, `_Alignas`, and `_Generic` Dispatch

```c
typedef struct {
    uint32_t magic;
    uint32_t flags;
    uint64_t payload_len;
} WireHeader;

_Static_assert(sizeof(WireHeader) == 16, "WireHeader must have zero internal padding");
_Static_assert(_Alignof(WireHeader) == 8, "WireHeader expected 8-byte alignment");

static inline int clamp_i32(int v, int lo, int hi)
{
    return (v < lo) ? lo : ((v > hi) ? hi : v);
}

static inline double clamp_f64(double v, double lo, double hi)
{
    return (v < lo) ? lo : ((v > hi) ? hi : v);
}

/* Type-safe compile-time dispatch with zero double-evaluation hazard */
#define CLAMP(v, lo, hi) _Generic((v), \
    int:    clamp_i32, \
    double: clamp_f64  \
)((v), (lo), (hi))
```

---

## 5. C11 Atomics (`<stdatomic.h>`) vs. `volatile`

- **`volatile` is NOT for multithreading:** `volatile` only tells the compiler not to cache/elide loads and stores (for memory-mapped hardware registers or `sig_atomic_t` signal flags). It provides **zero atomicity and zero CPU memory-ordering barriers**.
- For lock-free shared counters/flags across threads, use C11 `<stdatomic.h>` (`atomic_size_t`, `atomic_fetch_add_explicit(&ctr, 1, memory_order_relaxed)`, `atomic_load`/`atomic_store`).

---

## 6. Notable C23 Additions (Modern Compilers: `-std=c23`)
- `nullptr` (typed null pointer constant `nullptr_t`, safer than `(void *)0` / `0` in `_Generic`/variadics)
- `bool`, `true`, `false`, `static_assert`, `alignas`, `alignof` as first-class keywords without headers
- `constexpr` for object definitions, `typeof(...)` standardized, `#embed` for binary assets, and `<stdbit.h>` portable bit utilities (`stdc_count_ones`, `stdc_leading_zeros`)
