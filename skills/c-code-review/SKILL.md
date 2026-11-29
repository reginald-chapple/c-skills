---
name: c-code-review
description: >-
  Guides systematic code review and auditing of C source files, headers, and
  Makefiles using a severity-tiered checklist synthesized from K&R2, the CMU
  ECE / NetBSD C Coding Standard, and NASA SEL-94-003. Use when reviewing C pull
  requests, auditing C modules for UB, memory/pointer bugs, header pollution,
  portability issues, or running pre-merge static and sanitizer checks.
---

# C Code Review & Audit Workflow

A structured, severity-tiered review procedure synthesized from **K&R2**, **CMU ECE / NetBSD `style(9)`**, and **NASA SEL-94-003**.

## Review Procedure

1. **Automated First Pass (Let the Compiler Do Mechanical Work)**
   Run strict warnings and sanitizers before reviewing line by line:
   ```sh
   cc -std=c11 -Wall -Wextra -Wpedantic -Wshadow -Wconversion -Wsign-conversion \
      -Wstrict-prototypes -Wmissing-prototypes -Wfloat-equal -Wundef \
      -fsanitize=address,undefined -g -O1 <files...> -o /tmp/review_bin
   ```
   Also run `clang-tidy` or `cppcheck` if installed, and verify every `.h` compiles standalone (`cc -x c -fsyntax-only header.h`).

2. **Pass 1 — Correctness, UB & Memory Safety (Blocker / High)**
   - **Uninitialized state:** Are all local variables initialized before any read path?
   - **Memory ownership & bounds:** Every `malloc`/`calloc`/`realloc` checked for `NULL`? `realloc` assigned to a temp pointer first? No double-free, use-after-free, out-of-bounds indexing, or `memcpy` on overlapping buffers (`memmove`)?
   - **String & I/O safety:** No `gets()`, unbounded `scanf("%s")`, `sprintf()`, or user-controlled `printf(str)`? Every `<ctype.h>` call casts `char` to `(unsigned char)`? `getchar()` stored in `int`?
   - **Integer & pointer UB:** Signed overflow, shifting negative values or by `>=` bit-width, signed/unsigned comparison wraparound, unparenthesized `(x & MASK) == 0`, or modifying a variable twice in one expression (`a[i] = i++`)?
   - **Error handling:** Are syscall (`open`, `read`, `write`, `close`, `lseek`) and `fopen`/`fclose` errors checked, handling short `read`/`write` and `EINTR`, with `errno`/`strerror(errno)` reported to `stderr`?

3. **Pass 2 — Architecture, Linkage & Portability (Medium)**
   - **Header hygiene:** Proper include guards without leading/trailing `_`? Zero variable definitions in `.h`? `extern "C"` wrapper if C++ interop is needed? Does each `.c` include its own `.h` first?
   - **Encapsulation:** Are all internal helpers and module state marked `static`? Are layering boundaries respected?
   - **Portability:** No assumptions about `sizeof(int)` or `char` signedness? No bit-fields or `enum`s serialized directly to wire/disk? Are platform-specific `#if` quirks isolated in dedicated files/headers?
   - **Macros:** Expression macros fully parenthesized around parameters and whole body? Multi-statement macros wrapped in `do { ... } while (0)`? No double-evaluation of arguments with side effects? `#if` used instead of `#ifdef` for boolean flags?

4. **Pass 3 — Clarity, Naming & Maintainability (Low / Polish)**
   - Units included in variable names (`_msecs`, `_bytes`)? Verb functions, noun structs, no shadowed variables, no magic numbers?
   - `const`-correct input pointers? Explicit comparisons (`strcmp(a, b) == 0`, `rc != 0`)?
   - Intentional `switch` fall-through and empty loop bodies explicitly commented? `default:` branch present?
   - Comments explain *why* (decisions & gotchas), not *what* the syntax says?

## Reporting Format

Group findings by severity so authors can fix bugs before polish:
- **Blocker (UB / Memory / Security):** Exact `file:line`, failure scenario, and minimal fix.
- **High (Error Handling / Portability / API Contract):** Edge case that breaks on another compiler/OS or under error conditions.
- **Medium (Architecture / Maintainability):** Header/linkage leaks, macro hazards, layering violations.
- **Low (Style / Naming / Docs):** Readability improvements and missing decision comments.

## References
- [Complete C Code Review Checklist](./references/review-checklist.md) — Printable, category-by-category audit table with exact anti-patterns and fixes.
