---
name: c-style-and-idioms
description: >-
  Guides idiomatic C naming, formatting, documentation, and defensive coding
  practices distilled from the CMU ECE / NetBSD C Coding Standard and NASA
  SEL-94-003 C Style Guide. Use when writing new C modules, choosing names,
  documenting decisions and gotchas, enforcing const-correctness and error
  checking, configuring C/C++ extern "C" headers, or standardizing C code style.
---

# C Style, Naming, Documentation, and Defensive Idioms

Practical everyday C engineering conventions synthesized from the **CMU ECE / NetBSD C Coding Standard** and **NASA SEL-94-003**, updated with modern C11/C17 norms where 1990s habits became obsolete. *(When working on official GNU packages or GNU-formatted repositories using 2-space indented braces and `func (args)` spacing, activate `c-gnu-coding-standards` instead.)*

## High-Impact Style Rules

### 1. Meaningful, Unambiguous Names (CMU §1, NASA §2.4)
- **Functions are verbs, structs are nouns:** `check_for_errors()` and `dump_data_to_file()` (not `error_check()` or `data_file()`). Predicate functions returning booleans should read as questions: `is_valid()`, `stack_is_empty()`.
- **Include units in names** for time, size, weight, or physical quantities: `timeout_msecs`, `buf_bytes`, `altitude_meters`.
- **Standard prefixes/suffixes:** `is_`, `get_`, `set_`; `_max`, `_cnt`, `_key`, `_fd`, `_ptr`. Prefix unavoidable globals with `g_`.
- **Struct layout & naming:** Use `snake_case`, one field per line, ordered to minimize alignment padding (largest alignment first), optionally prefixed per struct (e.g., `sc_` for `struct softc`).
- **Avoid shadowing & look-alike names (NASA §2.4):** Never shadow an outer/global variable inside a function (`-Wshadow`); never rely solely on case to distinguish identifiers; avoid misleading abbreviations (`in_char`, not `inch`).
- **Constants & enums:** `UPPER_SNAKE_CASE`. Put an explicit error/uninitialized sentinel first in enums (`STATE_ERR = 0`). Remember enum underlying sizes are implementation-defined—use fixed-width integers (`uint8_t`, `uint32_t`) on wire/file formats.

### 2. Formatting & Control-Flow Clarity (CMU §2, NASA §2.2 & §7)
- **One statement and one variable declaration per line.** Place `*` adjacent to the variable name (`char *name = NULL;`), never `char* a, b;`.
- **Braces & spacing:** Space after keywords (`if (x)`, `while (x)`, `return x;`), no space before function-call `(`. Always brace `if`/`else`/`while`/`for` blocks (prevents dangling-line bugs) and keep lines <= 78–80 columns.
- **No magic numbers:** Replace bare numeric constants with named `enum`s, `const` variables, or scoped `#define`s (prefer `enum`/`const` so debuggers display symbol names).
- **Explicit tests over implicit non-zero checks:** Write `if (strcmp(a, b) == 0)` and `if (rc != 0)` rather than `if (!strcmp(a, b))` or `if (f())` unless `f` is a true boolean predicate.
- **Avoid embedded assignments** except in canonical stream loops like `while ((c = getchar()) != EOF)`.
- **Explicit null bodies & `switch` discipline:** Document empty loop bodies (`/* empty */`), annotate intentional `switch` fall-through (`/* fall through */`), wrap case-local variables in `{ ... }`, and always include a `default:` branch.

### 3. Defensive C & Preprocessor Hygiene (CMU §5, NASA §6 & §8)
- **Initialize every variable** before use (`int rc = 0; char *buf = NULL;`).
- **Be `const`-correct:** Mark read-only pointer parameters `const T *` to document and compiler-enforce non-mutation.
- **Check every error return:** Check every syscall (`open`, `read`, `write`, `close`), `fopen`, and `malloc`/`realloc` call. Include the OS reason string (`strerror(errno)` or `perror`) in system error diagnostics.
- **Floating-point safety:** Never use `float`/`double` as loop counters; never test floating-point values for exact equality (`==`/`!=`)—use ordered bounds (`<=`/`>=`) or a domain-appropriate epsilon.
- **Header guards without reserved underscores:** Do **not** lead or trail guard macros with `_` (C reserves `_Upper` and `__*` for the implementation):
  ```c
  #ifndef MYPKG_SOCKET_H
  #define MYPKG_SOCKET_H
  /* ... */
  #endif /* MYPKG_SOCKET_H */
  ```
- **Prefer `#if` over `#ifdef`:** `#if DEBUG` handles both undefined `DEBUG` and `-DDEBUG=0`, whereas `#ifdef DEBUG` silently treats `-DDEBUG=0` as enabled. Use `#if defined(FOO)` when testing existence.
- **Replace raw `#if 0` blocks** with descriptive flags (`#if TEMP_DISABLED`) and a comment explaining why—or delete dead code and rely on version control.
- **C/C++ header interop:** Wrap public C headers in `#ifdef __cplusplus` `extern "C" { ... }` `#endif`.

### 4. Comments That Tell a Story (CMU §3, NASA §2.3)
- Document **why** a design choice was made—not a line-by-line paraphrase of C syntax.
- Put API documentation (Doxygen `@param`/`@return` or structured prologs) next to the **declaration** in the `.h` file (and in `.c` for `static` helpers and `main()`).
- Make gotchas explicit and greppable (`@todo`, `@bug`, `@deprecated`, or `NOTE:` with context/date).
- Group and comment `#include` directives in a consistent order (own header -> system/POSIX -> third-party -> local).

## Verification Workflow

Enforce naming, shadowing, unused returns, and style safety at compile time:

```sh
cc -std=c11 -Wall -Wextra -Wpedantic -Wshadow -Wconversion -Wdouble-promotion -Wfloat-equal -Wundef -c module.c
```

Key flags:
- `-Wshadow`: catches NASA's "hidden variable" bug.
- `-Wfloat-equal`: flags exact `==`/`!=` on floating-point values.
- `-Wundef`: flags undefined identifiers in `#if` expressions.

## References
- [Naming, Formatting & Documentation Reference](./references/naming-and-formatting.md) — Complete CMU/NetBSD + NASA naming tables, brace/switch/comment templates, and modern C notes.
- [Defensive Idioms, Error Handling & C/C++ Interop](./references/defensive-idioms-and-interop.md) — `const`-correctness, `#if` patterns, safe `realloc`/error macros, and `extern "C"` header template.
