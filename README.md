# c-skills

A modular library of **12 C programming skills** (following the Agent Skills `SKILL.md` + `references/` layout) for writing, auditing, debugging, and studying deep C—distilled from foundational C literature and engineering standards, updated with modern C11/C17/C23 safety practices.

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
| [`c-posix-processes-and-ipc`](./skills/c-posix-processes-and-ipc/SKILL.md) | `fork`/`execvp`/`waitpid`, zombie reaping, `pipe`/`dup2` redirection, async-signal-safe `sigaction`, `getaddrinfo` TCP sockets, POSIX `shm_open`/`mmap`, and `pthreads` mutex/condvar synchronization | *UNIX System Calls and Subroutines using C* (A. D. Marshall), POSIX.1-2008 |
| [`c-style-and-idioms`](./skills/c-style-and-idioms/SKILL.md) | Naming (units, verbs/nouns, prefixes/suffixes, no shadowing), formatting, Doxygen & decision/gotcha docs, `const`-correctness, `#if` vs `#ifdef`, error checking, floating-point rules, and C/C++ `extern "C"` interop | CMU ECE / NetBSD `style(9)`, NASA SEL-94-003 |
| [`c-gnu-coding-standards`](./skills/c-gnu-coding-standards/SKILL.md) | GNU C formatting (2-space indented braces, col-1 defuns, `func (args)`), zero-arbitrary-limits robustness, NUL/UTF-8 safety, `mmap` fallback, `getopt_long` (`--help`/`--version`), GNU error format, `gettext` i18n, and `DESTDIR` GNU `Makefile` conventions | *GNU Coding Standards* (2026) |
| [`c-project-architecture`](./skills/c-project-architecture/SKILL.md) | Encapsulation, opaque typed handles + magic-cookie UAF checks, file/function schemas, layering, portability vs. performance isolation, and dependency-tracking `Makefile` blueprints | NASA SEL-94-003, CMU Layering, *Writing Bug-Free C Code* (Jongerius) |
| [`c-code-review`](./skills/c-code-review/SKILL.md) | Severity-tiered C code review workflow, compiler/sanitizer commands (ASan, UBSan, TSan), and 5-category anti-pattern checklist | Synthesized across all sources |

## Structure

Each skill lives under `skills/<skill-name>/`:

```text
skills/<skill-name>/
├── SKILL.md          # Concise rules, workflows, and verification commands
└── references/       # Deep lookup tables, compile-verified C patterns, and exercises
```

## Planned Expansions

Drop additional reference PDFs/docs into local `refs/` (gitignored) to expand this library with:
- Embedded C, MMIO/volatile registers & Raspberry Pi / bare-metal programming
- Numerical & scientific C or data compression
