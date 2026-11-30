---
name: c-modern-features-and-debugging
description: >-
  Guides modern C99/C11/C17/C23 language upgrades beyond ANSI C89 (restrict,
  designated initializers, compound literals, static inline, <stdint.h>,
  <inttypes.h>, <fenv.h>, _Static_assert, _Generic, _Alignas, <stdatomic.h>)
  and GCC/Clang + GDB/LLDB compilation and source-level debugging workflows
  based on Prinz & Crawford's C in a Nutshell. Use when modernizing C89 code,
  using C99/C11 features safely, inspecting preprocessor/assembly output, or
  debugging crashes and memory corruption in GDB/LLDB.
---

# Modern C (C99–C23) Features & GCC/Clang + GDB/LLDB Debugging

Modern ISO C idioms and compiler/debugger workflows distilled from Prinz & Crawford's *C in a Nutshell* (O'Reilly), updated through C11/C17/C23.

> **Scope Distinction:** Use **`c-modern-features-and-debugging`** for C99/C11 upgrades beyond C89 (`restrict`, compound literals, `_Generic`, `<inttypes.h>`, `<fenv.h>`) and GDB/LLDB crash debugging. Use **`c-iso-c23`** for full `ISO/IEC 9899:2024` (`-std=c23`) features (`constexpr`, `nullptr`, `enum : T`, `_BitInt(N)`, `typeof_unqual`, `#embed`, `<stdckdint.h>`, `<stdbit.h>`, and C23 arena/vtable/lock-free patterns).

## Essential Modern C Features Beyond K&R C89

### 1. Designated Initializers & Compound Literals (C99 — *Nutshell* Ch. 3, 8, 10)
- **Designated initializers** initialize struct fields by name and array slots by index in any order, zeroing all omitted fields automatically:
  ```c
  struct server_cfg cfg = { .port = 8080, .backlog = 128 };
  static const char *const err_names[] = { [0] = "OK", [EINVAL] = "Invalid arg" };
  ```
- **Compound literals** create unnamed temporary objects (`lvalues`!) inline:
  ```c
  draw_rect(&(const struct rect){ .x = 10, .y = 20, .w = 100, .h = 50 });
  ```
  *Lifetime warning:* A compound literal inside a block has **automatic storage duration** enclosing that block—never return its address from the function!

### 2. `restrict` Pointer Aliasing Contract (C99 — *Nutshell* Ch. 9)
- `void add_vec(size_t n, float *restrict dst, const float *restrict a, const float *restrict b);`
- Promises the compiler that for the scope of `dst`, bytes modified through `dst` are **never accessed** through `a`, `b`, or any other pointer—unlocking SIMD auto-vectorization and eliminating redundant reloads.
- **Passing overlapping buffers to a `restrict`-qualified function is immediate undefined behavior** (note standard `memcpy` uses `restrict`, while `memmove` does not).

### 3. `inline` Linkage Trap in C (C99 — *Nutshell* Ch. 7)
- Unlike C++, bare `inline int f(int x) { ... }` in a C header **does not emit an external definition**—if the compiler chooses not to inline a call, linking fails with `undefined reference to f`!
- **Safe default in C headers:** Almost always write **`static inline`** in `.h` files.

### 4. Fixed-Width Formatting, Static Asserts, Alignment & Generics (C99/C11)
- **`<stdint.h>` + `<inttypes.h>` (*Nutshell* Ch. 15):** Print `uint64_t` portably across 32-bit/LP64/LLP64 targets using `<inttypes.h>` macros (`printf("id=%" PRIu64 "\n", id);`), never `%lu` vs `%llu` guesswork. Print `size_t` with `%zu` and `ptrdiff_t` with `%td`.
- **Compile-time invariants (C11 `_Static_assert` / C23 `static_assert`):**
  ```c
  _Static_assert(sizeof(struct pkt_hdr) == 16, "pkt_hdr ABI size drifted");
  ```
- **Alignment (`<stdalign.h>`):** Query alignment with `_Alignof(T)` and align cache-line/SIMD buffers with `_Alignas(64) uint8_t ring[4096];`.
- **Type-generic macros (`_Generic`, C11):** Dispatch compile-time type-safe overloads without evaluating arguments multiple times.
- **Floating-point environment (`<fenv.h>`, *Nutshell* Ch. 15):** Test `fetestexcept(FE_INVALID | FE_DIVBYZERO | FE_OVERFLOW)` around sensitive numerical kernels (`#pragma STDC FENV_ACCESS ON`).

## Toolchain Inspection & Source-Level Debugging (*Nutshell* Ch. 18 & 20)

### Inspect What the Compiler Actually Sees
```sh
# 1. Inspect macro expansions after preprocessing (-E)
cc -std=c11 -E -P file.c | less

# 2. Inspect generated assembly (-S) with source line annotations
cc -std=c11 -O2 -g -S -fverbose-asm file.c -o file.s

# 3. Compile for interactive debugging (-g -O0 or -Og so variables aren't optimized out)
cc -std=c11 -Wall -Wextra -g -O0 app.c -o app
```

### High-Leverage GDB / LLDB Debugging Techniques
- **Always capture stack traces & locals first:** `bt` (`bt full` in GDB / `bt all` in LLDB) + `frame select N` + `info locals` / `frame variable`.
- **Use hardware watchpoints for mysterious corruption:** Instead of adding `printf`s everywhere to find *who* overwrote `rb->len`, set a write watchpoint (`watch rb->len` in GDB / `watchpoint set variable rb->len` in LLDB)—the CPU halts on the exact instruction that mutates that address!
- **Combine with sanitizers:** Set `ASAN_OPTIONS=abort_on_error=1:halt_on_error=1` under GDB/LLDB so the debugger stops live at the exact illegal memory access.

## References
- [Modern C99/C11/C23 Idioms & `<inttypes.h>`/`<fenv.h>` Reference](./references/modern-c-idioms.md) — Compile-verified patterns for `restrict`, compound literals, `_Generic`, `_Static_assert`, and `<stdatomic.h>`.
- [GCC/Clang Pipeline & GDB vs. LLDB Debugging Guide](./references/gcc-clang-gdb-lldb-guide.md) — Side-by-side GDB and macOS LLDB command table, watchpoints, hex memory dumps, and core-dump triage.
