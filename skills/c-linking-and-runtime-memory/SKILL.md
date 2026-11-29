---
name: c-linking-and-runtime-memory
description: >-
  Guides C binary layout (.text, .data, .bss, stack, heap), activation records,
  setjmp/longjmp, static (.a) vs dynamic (.so/.dylib) linking, symbol
  interposition, CPU cache locality, and diagnosing SIGSEGV vs SIGBUS crashes
  based on Peter van der Linden's Expert C Programming (Ch. 5-7 & App. A). Use
  when debugging linker errors, symbol collisions, binary bloat, stack/heap
  corruption, bus errors vs segfaults, or optimizing C memory locality.
---

# C Linking, Binary Layout, and Runtime Memory (Expert C Ch. 5–7)

Systems-level C execution mechanics from Peter van der Linden's *Expert C Programming: Deep C Secrets* (Chapters 5–7 & Appendix A), adapted for modern ELF (Linux) and Mach-O (macOS) toolchains.

## Core Mental Models & Rules

### 1. Object Segments & Binary Size (Ch. 6)
A compiled C binary maps into distinct runtime regions:
- **`.text` (Code + often `.rodata`):** Machine instructions and string literals—mapped read-only and shared across processes running the same binary.
- **`.data` (Initialized static/global data):** Stored **inside the executable file on disk** (`int vals[10000] = {1};` bloats the binary by 40 KB).
- **`.bss` (Zero-initialized static/global data — *"Better Save Space"*):** Uninitialized globals/statics (`int vals[10000];`) store **only a size count on disk** and are zero-filled by the OS loader at startup.
- **Heap:** Anonymous dynamic memory (`malloc`/`mmap`), referenced only via pointers; grows on demand.
- **Stack:** LIFO activation records (parameters, return address, saved registers, automatic locals). Never return a pointer to an automatic variable—its frame is reclaimed on return.

### 2. Static vs. Dynamic Linking & Linker Hazards (Ch. 5)
- **Static archives (`.a` via `ar rcs`):** Bundled into the executable at link time—larger binaries, zero runtime `.so`/`.dylib` dependency skew.
- **Dynamic / shared libraries (`.so` on Linux, `.dylib` on macOS):** Built as position-independent code (`-fPIC`); resolved at load time or lazily via PLT/GOT (`dyld` / `ld.so`).
- **Library link-order rule:** Traditional linkers scan `-l` archives **left-to-right in a single pass**. Always place `-lfoo` **at the rightmost end** of the command line *after* the `.c`/`.o` files (and higher-level libraries) that reference it:
  ```sh
  cc main.o -lapp -lm -o app   # NOT: cc -lm -lapp main.o
  ```
- **Accidental symbol interposition (Ch. 5):** Defining a non-`static` function or global with the same name as a `libc`/POSIX routine (e.g., `select`, `read`, `index`, `mktemp`, `time`, `log`) silently overrides that symbol—even when **internal `libc` functions** try to call the real OS routine! Keep module-private symbols `static` and prefix public symbols (`mypkg_...`).

### 3. Virtual Memory, Cache Locality & Performance (Ch. 7)
- **Row-major C layout:** C stores `a[ROW][COL]` contiguously by **row** (rightmost subscript varies fastest in memory). Iterating row-by-row (`for r ... for c ... a[r][c]`) streams sequential cache lines; column-major order thrashes L1/L2 cache and TLB pages.
- **`setjmp` / `longjmp` stack unwinding (Ch. 6):** Any local variable in the `setjmp` function that is modified between `setjmp(buf)` and `longjmp(buf, 1)` **must be declared `volatile`**, or register restores may roll it back to an indeterminate value. Never `longjmp` into a function that has already returned.

### 4. Crash Triage: `SIGBUS` vs. `SIGSEGV` & Heap Bugs (Ch. 7)
- **`SIGSEGV` (Segmentation Fault — MMU / page-permission fault):**
  - Dereferencing `NULL` or an uninitialized/corrupted wild pointer
  - Writing to read-only memory (`char *s = "literal"; s[0] = 'X';`, or macOS `__TEXT` / ELF `.rodata`)
  - Stack overflow (infinite recursion or oversized stack array running off the guard page)
  - Out-of-bounds access crossing into an unmapped virtual page
- **`SIGBUS` (Bus Error — CPU alignment or physical-backing fault):**
  - Unaligned memory access on strict-alignment hardware or SIMD/atomic instructions (e.g., casting an unaligned `char *` packet buffer directly to `uint64_t *` instead of using `memcpy`)
  - Accessing an `mmap()` region beyond the underlying file's truncated EOF (or on macOS ARM64/x86, writing to certain read-only pages can also raise `SIGBUS`)
- **Five classic heap bugs (Ch. 7):** (1) freeing unallocated memory, (2) double-free, (3) use-after-free (e.g., `for (p = head; p; p = p->next) free(p);` — save `next` first!), (4) buffer overrun/underrun (`p[-1]` clobbering allocator metadata), (5) overwriting the last pointer to an allocated block (leak). Set `p = NULL;` after `free(p)` when a pointer remains in scope.

## Inspection & Diagnostic Commands

```sh
# Inspect segment sizes (.text / .data / .bss)
size ./a.out

# Inspect symbol table (U = undefined, T = global text, t = static text, D = data, B = bss)
nm -n ./a.out

# List dynamic library dependencies
otool -L ./a.out        # macOS
ldd ./a.out             # Linux

# Catch heap/stack/alignment bugs deterministically at runtime
cc -std=c11 -g -O1 -fsanitize=address,undefined -fno-omit-frame-pointer file.c -o out && ./out
```

## References
- [Binary Segments, Stack Frames & `setjmp`/`longjmp`](./references/segments-and-stack-frames.md) — Memory map from low to high addresses, `.bss` vs `.data` rules, activation records, and safe `setjmp`.
- [Static/Dynamic Linking, Interposition & Crash Diagnostics](./references/linking-and-memory-faults.md) — Building `.a`/`.so`/`.dylib`, symbol interposition trap, cache-friendly loops, and `SIGBUS` vs `SIGSEGV` fixes.
- [Expert C Systems Challenges & Interview Puzzles](./references/challenges.md) — Curated hands-on binary/memory experiments and Appendix A systems interview classics.
