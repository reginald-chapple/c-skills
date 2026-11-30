# c-skills

A modular library of **19 C programming skills** (following the Agent Skills `SKILL.md` + `references/` layout) for writing, auditing, debugging, securing, and studying deep C—distilled from foundational C literature and engineering standards, updated with modern C11/C17/C23 safety practices.

## Skill Catalog

| Skill | Focus | Primary Sources |
| :--- | :--- | :--- |
| [`c-types-and-expressions`](./skills/c-types-and-expressions/SKILL.md) | Types, sizes, integer promotions, usual arithmetic conversions, `sizeof` unsigned traps, maximal-munch lexer gotchas, bitwise idioms, operator precedence, evaluation order, and control flow | K&R2 (Ch. 1–3, App. A), *Expert C Programming* (Ch. 1–2) |
| [`c-program-structure-and-preprocessor`](./skills/c-program-structure-and-preprocessor/SKILL.md) | Multi-file layout, header guards, scope, storage duration, `static`/`extern` linkage, initialization rules, and safe preprocessor macros | K&R2 (Ch. 4, App. A4, A10–A12) |
| [`c-pointers-arrays-and-structs`](./skills/c-pointers-arrays-and-structs/SKILL.md) | Pointer/array duality, cross-file `extern` array/pointer ABI crash, parameter decay rules, `cdecl` precedence ring (`const`/`volatile`), `typedef` vs `#define`, structs, trees/hash tables, unions, and bit-fields | K&R2 (Ch. 5–6, App. A), *Expert C Programming* (Ch. 3–4, 9–10) |
| [`c-stdlib-and-unix-systems`](./skills/c-stdlib-and-unix-systems/SKILL.md) | `stdio` safety, `printf`/`scanf`, `<stdarg.h>`, Appendix B standard library headers, POSIX file descriptors/syscalls, buffered `FILE` internals, `<dirent.h>` traversal, and free-list `malloc`/`free` | K&R2 (Ch. 7–8, App. B) |
| [`c-linking-and-runtime-memory`](./skills/c-linking-and-runtime-memory/SKILL.md) | Object/binary segments (`.text`, `.data`, `.bss`, stack, heap), activation records, `setjmp`/`longjmp`, static (`.a`) vs shared (`.so`/`.dylib`) linking, symbol interposition, cache locality, and `SIGBUS` vs `SIGSEGV` triage | *Expert C Programming* (Ch. 5–7, App. A) |
| [`c-algorithms-and-containers`](./skills/c-algorithms-and-containers/SKILL.md) | Generic `void *` & intrusive C containers, ownership callbacks, linked queues, open-addressed double-hashed tables with tombstones, AVL rotations, binary heaps, graphs (BFS/DFS/Dijkstra/MST), and sorting | *Mastering Algorithms with C* (Kyle Loudon) |
| [`c-modern-features-and-debugging`](./skills/c-modern-features-and-debugging/SKILL.md) | Modern C99/C11/C23 idioms (`restrict`, designated initializers, compound literals, `static inline`, `<inttypes.h>`, `_Static_assert`, `_Generic`, `<stdatomic.h>`) + GCC/Clang pipeline and GDB/LLDB watchpoints & crash debugging | *C in a Nutshell* (Prinz & Crawford) |
| [`c-iso-c23`](./skills/c-iso-c23/SKILL.md) | ISO/IEC 9899:2024 (`-std=c23`) keywords (`constexpr`, `nullptr`, `alignas`, `thread_local`), fixed-width `enum : T`, `_BitInt(N)`, `typeof_unqual`/`auto`, `={}`, `[[nodiscard]]`/`#embed`, `<stdckdint.h>`, portable `<stdbit.h>` shims, and 3-tier arena/vtable/lock-free SPSC & triple-buffer patterns | *cppreference C23* (`ISO/IEC 9899:2024`), *Mastering C23* (Alheraki) |
| [`c-posix-processes-and-ipc`](./skills/c-posix-processes-and-ipc/SKILL.md) | `fork`/`execvp`/`waitpid`, zombie reaping, `pipe`/`dup2` redirection, async-signal-safe `sigaction`, `getaddrinfo` TCP sockets, POSIX `shm_open`/`mmap`, and `pthreads` mutex/condvar synchronization | *UNIX System Calls and Subroutines using C* (A. D. Marshall), POSIX.1-2008 |
| [`c-http-and-websocket-servers`](./skills/c-http-and-websocket-servers/SKILL.md) | Zero-allocation HTTP/1.1 parsing, request-smuggling & optimistic `Upgrade`/`CONNECT` defenses, non-blocking `poll`/`kqueue`/`epoll` event loops, partial-send buffering, and WebSocket handshakes & binary frame codecs | RFC 9110, RFC 9112, RFC 9931 (2026), RFC 6455/7936/8307/8441, *Beej's Guide* |
| [`c-linear-algebra-blas-lapack`](./skills/c-linear-algebra-blas-lapack/SKILL.md) | Contiguous 1D row/col-major strides (`lda`), submatrix slicing, CBLAS (`dgemm`), LAPACKE factorizations (Cholesky, LU, QR, Eigen, SVD condition numbers & regularization), `_work` zero-alloc queries, and OpenBLAS/Accelerate | Reference CBLAS & LAPACKE, OpenBLAS, *SML*, Roberts *SVD-First LA*, *LA4CS* |
| [`c-scientific-computing-gsl`](./skills/c-scientific-computing-gsl/SKILL.md) | IEEE-754 numerical stability (Neumaier compensated sum, cancellation-free quadratics, Welford variance, `logsumexp`) and GNU Scientific Library (`gsl_set_error_handler_off`, zero-copy `gsl_matrix_view`, Brent roots, `QAGS` quadrature, `odeiv2`, RNGs) | *GNU Scientific Library* (v2.7), *Numerical Recipes* stability concepts |
| [`c-simd-3d-math-cglm`](./skills/c-simd-3d-math-cglm/SKILL.md) | SIMD 2D/3D/4D vector/matrix/quaternion math (`SSE`/`AVX`/`NEON`), 16/32-byte `aligned_alloc`, Array (`glm_*`) vs Struct (`glms_*`) APIs, TRS transform ordering, OpenGL vs Vulkan/Metal `[0,1]` clipspaces, frustum culling, and Apple `<simd/simd.h>` interop | `cglm` official docs & headers |
| [`c-embedded-and-firmware`](./skills/c-embedded-and-firmware/SKILL.md) | Memory-mapped I/O (`volatile`, W1C registers, barriers), ISR concurrency & lock-free SPSC rings, deterministic static memory (`-Wvla`, Flash `const`), OOP in C (`super` inheritance + ROM vtables), and bare-metal Design by Contract | Quantum Leaps *QL-C:2022* (GFDL-1.3), MISRA-aligned embedded C |
| [`c-secure-coding-and-hardening`](./skills/c-secure-coding-and-hardening/SKILL.md) | Pre-op overflow checks (`INT30-C`/`INT32-C`), TOCTOU-safe descriptor I/O (`FIO45-C`), dead-store-proof secret zeroization, constant-time comparison, CSPRNGs, and GCC/Clang + ELF/Mach-O hardening flags | *SEI CERT C* (2016), *ANSSI-PA-073* (2022, Open Licence v2.0) |
| [`c-style-and-idioms`](./skills/c-style-and-idioms/SKILL.md) | Naming (units, verbs/nouns, prefixes/suffixes, no shadowing), formatting, Doxygen & decision/gotcha docs, `const`-correctness, `#if` vs `#ifdef`, error checking, floating-point rules, and C/C++ `extern "C"` interop | CMU ECE / NetBSD `style(9)`, NASA SEL-94-003 |
| [`c-gnu-coding-standards`](./skills/c-gnu-coding-standards/SKILL.md) | GNU C formatting (2-space indented braces, col-1 defuns, `func (args)`), zero-arbitrary-limits robustness, NUL/UTF-8 safety, `mmap` fallback, `getopt_long` (`--help`/`--version`), GNU error format, `gettext` i18n, and `DESTDIR` GNU `Makefile` conventions | *GNU Coding Standards* (2026) |
| [`c-project-architecture`](./skills/c-project-architecture/SKILL.md) | Encapsulation, opaque typed handles + magic-cookie UAF checks, file/function schemas, layering, portability vs. performance isolation, and dependency-tracking `Makefile` blueprints | NASA SEL-94-003, CMU Layering, *Writing Bug-Free C Code* (Jongerius) |
| [`c-code-review`](./skills/c-code-review/SKILL.md) | Severity-tiered C code review workflow, compiler/sanitizer commands (ASan, UBSan, TSan), and 8-category anti-pattern checklist | Synthesized across all sources |

## Structure

Each skill lives under `skills/<skill-name>/`:

```text
skills/<skill-name>/
├── SKILL.md          # Concise rules, workflows, and verification commands
└── references/       # Deep lookup tables, compile-verified C patterns, and exercises
```

## Planned Expansions

Drop additional reference PDFs/docs into local `refs/` (gitignored) to expand this library with:
- Raspberry Pi / SoC datasheets, ARM/RISC-V bare-metal boot & peripheral drivers
- TLS / mbedTLS / OpenSSL C integration or data-compression algorithms
