# C23 Standard Library: `<stdckdint.h>`, Portable `<stdbit.h>` Shim & IEEE 754

Distilled from **cppreference C23 (`ISO/IEC 9899:2024`)**, *Mastering C23* (Ch. 12, 13.2), and numerical portability requirements for simulation/prediction engines.

## 1. Compiler vs. OS `libc` Feature Matrix

Passing `-std=c23` sets `__STDC_VERSION__ == 202311L` in the **compiler frontend**, but standard library headers and runtime functions depend on the **host OS `libc`** (`glibc`, `musl`, Apple `libSystem`, UCRT):

| C23 Library Feature | GCC 14+ / Clang 18+ + `glibc >= 2.39` | Apple Clang 21 (macOS SDK) | Portable Rule |
| :--- | :---: | :---: | :--- |
| `<stdckdint.h>` (`ckd_add`/`sub`/`mul`) | Yes (compiler header) | **Yes** (compiler header) | Safe to `#include <stdckdint.h>` directly under `-std=c23`. |
| `<stdbit.h>` (`stdc_trailing_zeros`, etc.) | Yes (`glibc 2.39+`) | **Missing!** | Guard with `#if __has_include(<stdbit.h>)` + `__builtin_*` shim below. |
| `<uchar.h>` (`char8_t`, `mbrtoc8`) & `<threads.h>` | Yes | **Missing!** | Use `unsigned char` for UTF-8 buffers and `pthreads` (or `thread_local` keyword) on macOS. |
| `strdup()`, `strndup()`, `memccpy()`, `gmtime_r()`, `localtime_r()` | Yes | **Yes** | Standardized from POSIX into ISO C23 `<string.h>` / `<time.h>`. |
| `memset_explicit(ptr, ch, len)` | Yes (`glibc 2.41+`) | **Missing!** | Guard with feature check; fallback to `memset_s` / `explicit_bzero` / volatile barrier. |
| `printf("%b", u)` & `%w64d` | Yes (`glibc 2.38+`) | **BROKEN (`%b` prints `"b"`!)** | **Never rely on `%b` on macOS/BSD**—format bits explicitly in C! |

---

## 2. Checked Integer Arithmetic (`<stdckdint.h>`)

`ckd_add(&res, a, b)`, `ckd_sub(&res, a, b)`, and `ckd_mul(&res, a, b)` perform exact mathematical arithmetic on *any* signed or unsigned integer types (except `bool`, `char`, and bit-precise `_BitInt`), store the wrapped result into `*res`, and return **`true` if overflow occurred** (zero Undefined Behavior even on signed overflow!):

```c
#include <stdckdint.h>
#include <stddef.h>
#include <stdint.h>
#include <stdlib.h>

/* Overflow-safe aligned SoA buffer allocation (replaces non-ISO reallocarray) */
[[nodiscard]]
void *c23_alloc_aligned_array(size_t count, size_t elem_size, size_t align)
{
    if (count == 0u || elem_size == 0u || align == 0u || (align & (align - 1u)) != 0u) {
        return nullptr;
    }
    size_t raw_bytes = 0u;
    if (ckd_mul(&raw_bytes, count, elem_size)) {
        return nullptr; /* count * elem_size overflowed size_t */
    }
    /* aligned_alloc requires size to be an exact multiple of align */
    size_t mask = align - 1u;
    size_t padded_bytes = 0u;
    if (ckd_add(&padded_bytes, raw_bytes, mask)) {
        return nullptr; /* rounding up overflowed size_t */
    }
    padded_bytes &= ~mask;
    return aligned_alloc(align, padded_bytes);
}
```

---

## 3. Drop-In Cross-Platform `<stdbit.h>` Shim (`c23_stdbit_compat.h`)

Use this header in C23 projects (such as Sobol Quasi-Monte Carlo generators, hash tables, arenas, and bitsets) so `<stdbit.h>` calls compile to single-cycle `TZCNT`/`LZCNT`/`RBIT`/`CLZ`/`POPCNT` instructions on **both** Linux (`glibc >= 2.39`) and macOS (Apple Clang):

```c
#ifndef C23_STDBIT_COMPAT_H
#define C23_STDBIT_COMPAT_H

#include <limits.h>
#include <stdint.h>

#if __has_include(<stdbit.h>)
#  include <stdbit.h>
#else

static inline unsigned int stdc_leading_zeros_ui(unsigned int x) {
    return x == 0u ? (unsigned int)(sizeof(unsigned int) * CHAR_BIT) : (unsigned int)__builtin_clz(x);
}
static inline unsigned int stdc_leading_zeros_ul(unsigned long x) {
    return x == 0ul ? (unsigned int)(sizeof(unsigned long) * CHAR_BIT) : (unsigned int)__builtin_clzl(x);
}
static inline unsigned int stdc_leading_zeros_ull(unsigned long long x) {
    return x == 0ull ? (unsigned int)(sizeof(unsigned long long) * CHAR_BIT) : (unsigned int)__builtin_clzll(x);
}

static inline unsigned int stdc_trailing_zeros_ui(unsigned int x) {
    return x == 0u ? (unsigned int)(sizeof(unsigned int) * CHAR_BIT) : (unsigned int)__builtin_ctz(x);
}
static inline unsigned int stdc_trailing_zeros_ul(unsigned long x) {
    return x == 0ul ? (unsigned int)(sizeof(unsigned long) * CHAR_BIT) : (unsigned int)__builtin_ctzl(x);
}
static inline unsigned int stdc_trailing_zeros_ull(unsigned long long x) {
    return x == 0ull ? (unsigned int)(sizeof(unsigned long long) * CHAR_BIT) : (unsigned int)__builtin_ctzll(x);
}

static inline unsigned int stdc_count_ones_ui(unsigned int x) {
    return (unsigned int)__builtin_popcount(x);
}
static inline unsigned int stdc_count_ones_ul(unsigned long x) {
    return (unsigned int)__builtin_popcountl(x);
}
static inline unsigned int stdc_count_ones_ull(unsigned long long x) {
    return (unsigned int)__builtin_popcountll(x);
}

#define stdc_leading_zeros(x) _Generic((x), \
    unsigned int:       stdc_leading_zeros_ui, \
    unsigned long:      stdc_leading_zeros_ul, \
    unsigned long long: stdc_leading_zeros_ull \
)(x)

#define stdc_trailing_zeros(x) _Generic((x), \
    unsigned int:       stdc_trailing_zeros_ui, \
    unsigned long:      stdc_trailing_zeros_ul, \
    unsigned long long: stdc_trailing_zeros_ull \
)(x)

#define stdc_count_ones(x) _Generic((x), \
    unsigned int:       stdc_count_ones_ui, \
    unsigned long:      stdc_count_ones_ul, \
    unsigned long long: stdc_count_ones_ull \
)(x)

static inline bool stdc_has_single_bit_ull(unsigned long long x) {
    return x != 0ull && (x & (x - 1ull)) == 0ull;
}
#define stdc_has_single_bit(x) stdc_has_single_bit_ull((unsigned long long)(x))

static inline unsigned int stdc_bit_width_ull(unsigned long long x) {
    return (unsigned int)(sizeof(unsigned long long) * CHAR_BIT) - stdc_leading_zeros_ull(x);
}
static inline unsigned long long stdc_bit_ceil_ull(unsigned long long x) {
    if (x <= 1ull) return 1ull;
    return 1ull << stdc_bit_width_ull(x - 1ull);
}
static inline unsigned long long stdc_bit_floor_ull(unsigned long long x) {
    return x == 0ull ? 0ull : (1ull << (stdc_bit_width_ull(x) - 1u));
}

#endif /* __has_include(<stdbit.h>) */
#endif /* C23_STDBIT_COMPAT_H */
```

### Example: Single-Cycle Sobol QMC Gray-Code Step via `stdc_trailing_zeros_ull`
```c
/* Rightmost zero-bit index of sample counter `n` = trailing_zeros(~n) */
static inline uint32_t sobol_next_u32(uint32_t *state_x,
                                      const uint32_t dir_v[static 32],
                                      unsigned long long sample_idx)
{
    unsigned int c = stdc_trailing_zeros_ull(~sample_idx);
    *state_x ^= dir_v[c < 32u ? c : 31u];
    return *state_x;
}
```

---

## 4. Secret Zeroization (`memset_explicit`) & Safe String/Time Helpers

```c
#define __STDC_WANT_LIB_EXT1__ 1
#include <stddef.h>
#include <string.h>
#include <time.h>

/* Portable dead-store-proof secret zeroization across C23 / macOS / BSD / Linux */
static inline void c23_wipe_secret(void *buf, size_t len)
{
    if (buf == nullptr || len == 0u) return;
#if defined(__STDC_VERSION_STRING_H__) && __STDC_VERSION_STRING_H__ >= 202311L
    memset_explicit(buf, 0, len);
#elif defined(__STDC_LIB_EXT1__)
    (void)memset_s(buf, len, 0, len);
#else
    volatile unsigned char *p = (volatile unsigned char *)buf;
    while (len-- > 0u) {
        *p++ = 0u;
    }
#endif
}
```
- **Bounded copy until delimiter (`memccpy`):** `void *after = memccpy(dst, src, '\0', sizeof(dst));` copies at most `sizeof(dst)` bytes stopping immediately after `'\0'`, returning a pointer just past `'\0'` (enabling $O(1)$ chained string assembly!) or `nullptr` if truncated (in which case set `dst[sizeof(dst) - 1] = '\0'`).
- **Thread-safe UTC/local timestamps (`gmtime_r`, `localtime_r`, `timespec_getres`):** Standardized in C23 `<time.h>`; never call deprecated `asctime()` or `ctime()`.

---

## 5. Normative IEC 60559 (IEEE 754) Floating-Point Directives in C23

1. **Feature-test macro:** Check `#ifdef __STDC_IEC_60559_BFP__` (replaces deprecated `__STDC_IEC_559__`).
2. **Prevent FMA contraction in compensated summation:** Compilers at `-O2`/`-O3` fuse `a * b + c` into hardware `fma()`, which can break error-free transformations or alter rounding assumptions unless disabled at top of file/compound block:
   ```c
   #pragma STDC FP_CONTRACT OFF
   ```
3. **Use `<float.h>` precision macros:** `DECIMAL_DIG` is deprecated in C23; use `DBL_DECIMAL_DIG` (`17` for binary64) and `FLT_DECIMAL_DIG` (`9` for binary32) from `<float.h>`, and include `<math.h>` for `INFINITY`, `NAN`, `isfinite()`, `log1p()`, `expm1()`, and `hypot()`.
