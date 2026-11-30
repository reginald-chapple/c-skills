# ISO C23 Core Language, Types, Attributes, Preprocessor & C17 Migration

Distilled from **cppreference C23 (`ISO/IEC 9899:2024`)** and *Mastering C23* (Ch. 1–6, 13.1, 13.3).

## 1. New Keywords, Literals & Type-System Upgrades

| C23 Feature | Syntax / Example | Key ISO C23 Rule & Gotcha |
| :--- | :--- | :--- |
| **Predefined standard version** | `#if defined(__STDC_VERSION__) && __STDC_VERSION__ >= 202311L` | Never write `#ifdef __STDC_VERSION__ >= ...` (syntax error). |
| **Promoted keywords** | `bool`, `true`, `false`, `alignas`, `alignof`, `static_assert`, `thread_local` | Built-in keywords—no `<stdbool.h>`, `<stdalign.h>`, `<assert.h>`, or `<threads.h>` required. |
| **Typed null pointer** | `int *p = nullptr;` (`nullptr_t` in `<stddef.h>`) | Implicitly converts to any pointer type, **never** to integers/booleans (except `(bool)nullptr == false`). Safe in `_Generic` and variadic calls. |
| **Binary literals & `'` separators** | `constexpr uint32_t MASK = 0b1111'0000'1010'0101u;` | `'` digit separators work in decimal (`1'000'000`), hex (`0xFF'00`), binary (`0b1010'0101`), and float (`1'000.25`) literals. |
| **UTF-8 char & string literals** | `unsigned char c = u8'A'; const unsigned char *s = u8"ok";` | `u8'x'` added; `u8"..."` array element type changed to `unsigned char` (`char8_t` alias in `<uchar.h>` where available). |
| **Universal zero initializer** | `PredDiagnostics d = {}; double work[n] = {};` | Zeroes all scalars, arrays, structs, **all padding bytes** (safe for `memcmp` dirty-diffing!), and runtime VLAs. |
| **Fixed-underlying `enum`** | `typedef enum PredTaskKind : uint8_t { ... } PredTaskKind;` | Locks exact `sizeof`/`alignof` for SoA arrays, FFI, and binary layouts. Normal enums without `: T` may now also widen past `int` if values exceed `INT_MAX`. |
| **Bit-precise `_BitInt(N)`** | `unsigned _BitInt(24) idx = 0x12'3456uwb; _BitInt(128) acc = 0wb;` | $N \in [2, \text{BITINT\_MAXWIDTH}]$ (`unsigned` allows $N \ge 1$). **No integer promotion to `int`** for narrow `_BitInt(N)`! |
| **`typeof` / `typeof_unqual` / `auto`** | `typeof_unqual(x) tmp = (x); auto n = compute_len();` | `typeof_unqual` strips `const`, `volatile`, `_Atomic`, and `restrict`. `auto` infers a single initialized object's type. |
| **Same-tag type compatibility** | Redeclaring identical `struct Vec2 { double x, y; };` across scopes/headers | Compatible in C23 (`N3037`) if tag and member layout match identically—enables clean generic macro types! |
| **Function declaration cleanups** | `int reset(void *ctx, int);` / `void logf(...)` / `case 1: int x = 0;` | Unnamed parameters allowed in definitions; variadic `(...)` requires no named leading arg; `va_start(ap)` needs only 1 arg; labels allowed before declarations and before `}`! |

---

## 2. `constexpr`, `nullptr_t`, `typeof_unqual`, and `_Generic` Idioms

```c
#include <stddef.h>
#include <stdint.h>

/* 1. Fixed-underlying enum + compile-time layout invariant */
typedef enum [[nodiscard]] PredStatus : int32_t {
    PRED_OK                =  0,
    PRED_ERR_INVALID_ARG   = -1,
    PRED_ERR_OUT_OF_MEMORY = -2,
    PRED_ERR_NON_CONVERGED = -4
} PredStatus;

static_assert(sizeof(PredStatus) == 4);

/* 2. C23 constexpr objects (compile-time constants with real C types & scope) */
constexpr size_t CACHE_LINE_BYTES = 64u;
constexpr double GOLDEN_RATIO     = 1.6180339887498948482;

/*
 * C23 constexpr GOTCHAS:
 * - C23 has constexpr OBJECTS only, NOT constexpr functions!
 * - Casting a constexpr float/double to int is NOT an integer constant expression:
 *     constexpr int BAD = (int)GOLDEN_RATIO; // COMPILE ERROR in ISO C23 (§6.6)
 * - Keep array bounds as scalar integer constexpr constants (Clang warns
 *   -Wgnu-folding-constant if struct.field is used inside static_assert or array sizes).
 * - WG14 N3038 `static`/`constexpr` compound literals `(static const int[]){1, 2}`
 *   work in GCC 13+, but fail to parse in Apple Clang 21; declare a named
 *   `static constexpr int k_tbl[] = {1, 2};` variable instead for 100% portability!
 */

/* 3. Safe single-evaluation swap/max macros using typeof_unqual + auto */
#define C23_SWAP(a, b)            \
    do {                          \
        typeof_unqual(a) _t = (a);\
        (a) = (b);                \
        (b) = _t;                 \
    } while (false)

#define C23_MAX(a, b) ({          \
    typeof_unqual(a) _a = (a);    \
    typeof_unqual(b) _b = (b);    \
    _a > _b ? _a : _b;            \
}) /* Note: statement expressions `({...})` are GNU/Clang; in strict -Wpedantic use inline fn + _Generic */

/* 4. nullptr_t disambiguates null pointers from integer 0 in _Generic */
#define DESCRIBE_ARG(x) _Generic((x), \
    nullptr_t:   "null-pointer",      \
    void *:      "void-pointer",      \
    const char *:"c-string",          \
    int:         "int",               \
    default:     "other"              \
)
```

---

## 3. Standard `[[...]]` Attributes & Feature-Test Guards

| Attribute | Valid Targets & Placement | Purpose |
| :--- | :--- | :--- |
| `[[nodiscard]]` / `[[nodiscard("msg")]]` | `[[nodiscard]] int fit(...);` or `struct [[nodiscard]] Result { ... };` | Warns when caller ignores return value (never place on struct *fields*!). |
| `[[maybe_unused]]` | Functions, parameters, locals, structs, typedefs, labels | Silences `-Wunused-*` cleanly without `(void)x;` casts. |
| `[[deprecated]]` / `[[deprecated("msg")]]` | Functions, types, enum constants, variables | Emits deprecation warning with migration message when referenced. |
| `[[fallthrough]]` | Empty statement `[[fallthrough]];` right before next `case`/`default` | Documents intentional switch fall-through under `-Wimplicit-fallthrough`. |
| `[[noreturn]]` | `[[noreturn]] void fatal_abort(const char *msg);` | Replaces `<stdnoreturn.h>` and deprecated `_Noreturn`. |
| `[[unsequenced]]` / `[[reproducible]]` | Pure/stateless (`unsequenced`) or memory-reading deterministic (`reproducible`) function types | **Guard with `__has_c_attribute`!** Not yet implemented in Apple Clang 21 (`-Wunknown-attributes`). |

### Portable Attribute Guard Macro Pattern
```c
#if defined(__has_c_attribute)
#  if __has_c_attribute(unsequenced)
#    define ATTR_UNSEQUENCED [[unsequenced]]
#  else
#    define ATTR_UNSEQUENCED
#  endif
#  if __has_c_attribute(reproducible)
#    define ATTR_REPRODUCIBLE [[reproducible]]
#  else
#    define ATTR_REPRODUCIBLE
#  endif
#else
#  define ATTR_UNSEQUENCED
#  define ATTR_REPRODUCIBLE
#endif
```

---

## 4. C23 Preprocessor Directives (`#embed`, `#elifdef`, `#warning`, `__VA_OPT__`)

```c
/* 1. #elifdef / #elifndef + #warning */
#ifdef USE_ACCELERATE
#  define BLAS_BACKEND "Apple Accelerate"
#elifdef USE_OPENBLAS
#  define BLAS_BACKEND "OpenBLAS"
#elifndef ALLOW_REFERENCE_FALLBACK
#  warning "No optimized BLAS selected; falling back to scalar C23 kernels"
#  define BLAS_BACKEND "Scalar"
#endif

/* 2. __VA_OPT__ eliminates GNU `##__VA_ARGS__` extension under -Wpedantic */
#define DIAG_LOG(fmt, ...) \
    fprintf(stderr, "[diag] " fmt "\n" __VA_OPT__(,) __VA_ARGS__)

/* 3. #embed bakes binary direction numbers,lut tables, or shaders at compile time */
alignas(64) static const unsigned char k_embedded_header[] = {
#embed __FILE__ limit(16) if_empty(0x00) suffix(, 0x00)
};
```

---

## 5. C17-to-C23 Breaking Removals & Non-ISO Mythbuster

### Removed / Changed Semantics in ISO C23 (`cppreference`)
1. **`realloc(ptr, 0)` is now Undefined Behavior:** Never use `realloc(p, 0)` as `free(p)`. Guard `if (new_cap == 0) { free(p); return nullptr; }` explicitly before `realloc`.
2. **Empty parameter list `int fn()` means `int fn(void)`:** K&R unprototyped declarations and old-style definitions (`int add(a, b) int a; int b; { ... }`) are removed.
3. **cvr-qualifiers on arrays (`const T[N]`):** Array type and element type now carry identical `const`/`volatile`/`restrict` qualification symmetrically.
4. **Deprecated headers/functions/macros:** `<stdnoreturn.h>`, `_Noreturn`, `asctime()`, `ctime()` (use `strftime` + `gmtime_r`/`localtime_r`), `DECIMAL_DIG` (use `DBL_DECIMAL_DIG` / `FLT_DECIMAL_DIG` in `<float.h>`), and `__STDC_IEC_559__` (use `__STDC_IEC_60559_BFP__`).

### Non-ISO Hallucinations to Reject (Book vs. ISO/IEC 9899:2024 Check)
- **`using integer = int;` does NOT exist in C23!** Always use `typedef int integer;`.
- **`[[nodiscard]]` on struct members (`struct P { [[nodiscard]] int x; };`) is invalid C23!** Apply `[[nodiscard]]` to the `struct`/`enum` type or functions returning it.
- **`strlcpy`, `strlcat`, and `reallocarray` are POSIX.1-2024 / BSD—NOT ISO C23!** Under strict `-std=c23` on glibc/Linux without `_POSIX_C_SOURCE >= 202405L` or `_DEFAULT_SOURCE`, they are undeclared; prefer `<stdckdint.h>` `ckd_mul` + `realloc` and bounded `memccpy`/`snprintf`.
