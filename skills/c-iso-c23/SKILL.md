---
name: c-iso-c23
description: >-
  Guides ISO/IEC 9899:2024 (C23) programming, systems design, and C17-to-C23
  migration: first-class keywords (bool, nullptr, constexpr, alignas, alignof,
  static_assert, thread_local), fixed-underlying enums (enum E : uint8_t),
  bit-precise _BitInt(N), typeof/typeof_unqual/auto, empty initializers (={}),
  [[nodiscard]]/[[maybe_unused]]/[[fallthrough]]/[[unsequenced]] attributes,
  #embed/#elifdef/__VA_OPT__, <stdckdint.h> checked integer math, <stdbit.h>
  bit generics with macOS/libc fallback shims, normative IEC 60559 floating-point
  pragmas, and C23 arena/vtable/lock-free concurrency idioms. Use when writing
  or reviewing -std=c23 code, building high-performance C23 numerical/simulation
  engines, or debugging C23 compiler vs. platform libc portability traps.
---

# ISO C23 (`ISO/IEC 9899:2024`) Language, Library & Systems Idioms

 Definitive ISO C23 reference and low-level systems patterns distilled from **cppreference C23 (`ISO/IEC 9899:2024`)** and **Alheraki's *Mastering C23***, verified against Clang (`-std=c23`) and GCC (`-std=c23`).

> **Scope Distinction:** Use **`c-iso-c23`** whenever targeting `-std=c23` (`__STDC_VERSION__ == 202311L`), C23 types/attributes/headers (`constexpr`, `nullptr`, `enum : T`, `<stdckdint.h>`, `<stdbit.h>`, `#embed`), or C23 systems idioms. Use **`c-modern-features-and-debugging`** for C99/C11 upgrades (`restrict`, `_Generic`, `<inttypes.h>`) and GDB/LLDB debugging workflows.

## Critical ISO C23 Rules & Portability Gotchas

### 1. First-Class Keywords, `nullptr`, Fixed-Width `enum` & `constexpr`
- **Built-in keywords (no headers required):** `bool`, `true`, `false`, `alignas`, `alignof`, single-argument `static_assert(expr)`, and `thread_local` are core keywords (`<stdnoreturn.h>`, `_Noreturn`, `__bool_true_false_are_defined`, and `__alignas_is_defined` are deprecated/removed).
- **Typed `nullptr` (`nullptr_t` in `<stddef.h>`):** Always use `nullptr` instead of `NULL` or `0`. Unlike `0` (which is `int`) or `(void *)0`, `nullptr` never silently matches integer branches in `_Generic` or passes a 32-bit `int` zero to variadic `...` functions expecting a 64-bit pointer.
- **ABI-exact enumerations (`enum Name : Type`):** Fix wire, SoA, and struct layouts with explicit underlying integer types (`typedef enum TaskKind : uint8_t { ... } TaskKind;`), verified via `static_assert(sizeof(TaskKind) == 1);`.
- **C23 `constexpr` is for *objects only* (not functions!):**
  - Defines typed compile-time constants (`static constexpr uint64_t JUMP[4] = { ... };`) without macro pitfalls.
  - **Integer constant expression (ICE) traps:** In ISO C23, casting a `constexpr double` to `int` is **not** a valid ICE (`constexpr int N = (int)SOME_CONSTEXPR_DBL;` fails to compile), and Clang warns (`-Wgnu-folding-constant`) if a struct member (`P.k`) is used inside `static_assert` or array bounds—keep array-bound/ICE constants as scalar `constexpr` integers!

### 2. Universal `={}`, `typeof` / `typeof_unqual` / `auto` & `_BitInt(N)`
- **Universal empty initializer (`={}`):** Zero-initializes any scalar, array, union, struct (**including all padding bits**), or runtime VLA (`double work[n] = {};`) without `= {0}` `-Wmissing-field-initializers` noise.
- **`typeof` & `typeof_unqual`:** Standardized macro metaprogramming without GNU `__typeof__`. Always use **`typeof_unqual(x)`** when declaring temporary copies inside macros so `const`, `volatile`, and `_Atomic` qualifiers on the caller's lvalue do not break mutation!
- **`auto` type inference:** Deduces the type of a **single** initialized variable (`auto w = atomic_load_explicit(&q->write_idx, memory_order_relaxed);`); forbidden in function parameters, struct members, or multi-variable declarations.
- **Bit-precise integers (`_BitInt(N)` / `unsigned _BitInt(N)`):** Exact $N$-bit two's-complement integers (`123wb`, `0xFFuwb`, up to `BITINT_MAXWIDTH`). Unlike `uint8_t`/`uint16_t`, `_BitInt(N)` with $N < \text{width}(\text{int})$ **does not undergo integer promotion to `int`**.

### 3. Standard `[[...]]` Attributes & Preprocessor (`#embed`, `#elifdef`, `__VA_OPT__`)
- **Placement matters:** Place `[[nodiscard]]` or `[[nodiscard("reason")]]` on functions or `struct`/`enum` declarations (`typedef enum [[nodiscard]] Status : int32_t { ... } Status;`)—**never** on struct fields! Use `[[maybe_unused]]` (or unnamed parameters `int fn(void *ctx, int)`) for unused callback args, and `[[fallthrough]];` before intentional `case` fall-through.
- **Feature-test optional attributes:** Newer C23 function-type attributes `[[reproducible]]` and `[[unsequenced]]` emit `-Wunknown-attributes` on compilers (e.g., Apple Clang 21) that haven't implemented WG14 N2956 yet—always guard them with `#if defined(__has_c_attribute) && __has_c_attribute(unsequenced)`.
- **Preprocessor upgrades:** Use `#elifdef` / `#elifndef`, `#warning`, `__VA_OPT__(,)` for zero-arg variadic macros, and `#embed "table.bin"` (with `limit(...)`, `if_empty(...)`, `prefix(...)`, `suffix(...)`) to bake binary lookup tables directly into `static const uint8_t[]`.
- **Version check syntax:** Write `#if defined(__STDC_VERSION__) && __STDC_VERSION__ >= 202311L` (**never** `#ifdef __STDC_VERSION__ >= ...`, which is malformed preprocessor syntax!).

### 4. Compiler vs. Platform `libc` Split (`<stdckdint.h>`, `<stdbit.h>`, `%b`)
- **`__STDC_VERSION__ == 202311L` only proves *compiler* support, not OS *libc* support!**
  - **`<stdckdint.h>` (`ckd_add`, `ckd_sub`, `ckd_mul`)** is compiler-bundled in Clang/GCC and works out of the box on macOS and Linux—use it for every `count * stride + header` allocation and arena bump check.
  - **`<stdbit.h>`, `<uchar.h>`, `<threads.h>`, and `memset_explicit()`** are OS `libc` headers/symbols (`glibc >= 2.39`) and are **absent on macOS Apple SDK** even under `clang -std=c23`! Always guard `<stdbit.h>` with `#if __has_include(<stdbit.h>)` and provide a `__builtin_clz*`/`__builtin_ctz*`/`__builtin_popcount*` fallback header.
  - **Silent `printf("%b")` runtime trap on macOS/BSD:** Clang `-std=c23` accepts `%b` without warning, but macOS `libSystem` `snprintf`/`printf` does not implement C23 `%b` and **silently prints literal `"b"`**! Format binary strings via a helper function when targeting macOS/cross-platform builds.

### 5. Breaking C23 Removals, IEEE 754 Discipline & Non-ISO Myths
- **Breaking removals in C23:**
  1. **`realloc(ptr, 0)` is Undefined Behavior** (guard `new_size == 0` explicitly before calling `realloc`).
  2. **`int f()` now means `int f(void)`** (zero parameters); K&R unprototyped function definitions are deleted.
  3. **Signed integers are strictly two's complement**; shifting a `1` into the sign bit of signed types or overflowing signed math remains UB unless using `<stdckdint.h>` or unsigned types.
- **Normative IEC 60559 (IEEE 754) numerical discipline:** Check `__STDC_IEC_60559_BFP__` (replaces deprecated `__STDC_IEC_559__`), compile numerical kernels with `-fno-fast-math` (never `-ffast-math`/`-Ofast`), and place `#pragma STDC FP_CONTRACT OFF` in translation units running Kahan/Neumaier compensated summation so FMA contraction does not corrupt rounding residuals.
- **Reject common C++/BSD mix-ups:** ISO C23 does **not** have `using Alias = int;` (use `typedef`), and `strlcpy`, `strlcat`, and `reallocarray` are POSIX/BSD extensions—ISO C23 standardized `strdup`, `strndup`, `memccpy`, `memset_explicit`, `gmtime_r`, `localtime_r`, and `timespec_getres`.

## Build & Verification Commands

```sh
# Strict ISO C23 + IEEE 754 build (recommended for numerical / simulation engines)
cc -std=c23 -O3 -fno-fast-math -Wall -Wextra -Wpedantic -Wconversion -Wshadow app.c -lm -o app

# Audit C23 code under AddressSanitizer + UndefinedBehaviorSanitizer
cc -std=c23 -g -O1 -fno-omit-frame-pointer -fsanitize=address,undefined -Wall -Wextra -Wpedantic app.c -lm -o app_san
```

## References
- [ISO C23 Core Language, Types, Attributes, Preprocessor & C17 Migration](./references/c23-core-language-and-types.md) — `constexpr` rules, `nullptr_t`, `enum : T`, `_BitInt(N)`, `typeof_unqual`/`auto`, `={}`, same-tag struct compatibility, `[[...]]` placement, `#embed`, and C17->C23 removal/mythbuster tables.
- [C23 Standard Library: `<stdckdint.h>`, Portable `<stdbit.h>` Shim & IEEE 754](./references/c23-stdlib-ckdint-and-stdbit.md) — Checked integer arithmetic, cross-platform `<stdbit.h>` + Sobol Gray-code bit generics, `memset_explicit` fallback, POSIX C23 additions, and macOS/glibc portability guards.
- [C23 Systems Idioms: 3-Tier Arenas, Static VTables & Lock-Free SPSC/Triple Buffers](./references/c23-arenas-vtables-and-lockfree-patterns.md) — Compile-verified C23 patterns for `alignas(64)` SoA arenas (`perm`/`epoch`/by-value `scratch`), `[[nodiscard]]` polymorphic vtables, and false-sharing-free `<stdatomic.h>` concurrency bridges.
