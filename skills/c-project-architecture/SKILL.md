---
name: c-project-architecture
description: >-
  Guides C program architecture, module encapsulation, file and function layout,
  header boundaries, layered design, portability vs. performance isolation, and
  multi-target Makefiles based on NASA SEL-94-003 (Ch. 2.1, 3-5, 8-9) and the
  CMU/NetBSD C Coding Standard. Use when structuring a multi-file C project,
  designing clean .h/.c module boundaries, separating platform-specific code,
  or writing Makefiles.
---

# C Project Architecture, Modularity, and Portability

System-level C organization distilled from **NASA SEL-94-003** (Goddard Space Flight Center C Style Guide) and **CMU/NetBSD** layering rules.

## Architectural Principles

### 1. Encapsulation & Information Hiding (NASA §2.1, §3)
- **Group by cohesion:** Organize related data structures and functions into cohesive modules (one concept/subsystem per `.c`/`.h` pair).
- **Separate `main` from library logic:** Put entry-point argument parsing and orchestration in a small program file (`main.c`), and keep reusable subsystems in module files (never mix `main()` into library modules).
- **Minimize visible surface area:**
  - Expose only public types, constants, and function prototypes in `.h` files.
  - Keep module internals `static` inside `.c` files; prefer opaque struct pointers (`typedef struct foo Foo;` in `.h`, full `struct foo { ... };` in `.c`) when callers shouldn't depend on internal fields.
  - Include each module's own `.h` file first in its `.c` file so the compiler verifies prototype consistency and self-containment.
  - Never put variable definitions (`int x = 0;`) in headers, and never name private headers after standard library headers (e.g., avoid `"math.h"` or `"string.h"`).

### 2. Layering & Dependency Control (CMU §4)
- Divide non-trivial C programs into strict layers (e.g., CLI/App -> Domain Logic -> Storage/Protocol -> OS/HAL).
- Adjacent layers communicate only through documented `.h` interfaces. Reaching past an adjacent layer is a **layering violation** that creates brittle coupling.
- If performance truly forces a layer bypass, make it explicit and document why.

### 3. Consistent File & Function Layout (NASA §4–§5)
Follow a predictable top-to-bottom structure in every `.c` file so readers immediately know where to look:
1. **File prolog:** Module purpose, responsibilities, and high-level notes.
2. **Includes (ordered & grouped):** Module's own `.h` -> C standard/system headers (`<...>`) -> third-party headers -> local project headers (`"..."`).
3. **File-scope types & constants:** `enum`s, `typedef`s, `struct`s, `#define`s.
4. **External declarations & file-private `static` state** (kept minimal).
5. **Internal `static` helper prototypes** (if needed for top-down reading order).
6. **Public functions followed by `static` helpers**, each short (~1 screen / single objective) with clear statement "paragraphs" separated by blank lines and brief block comments introducing each phase.

### 4. Project Documentation (`README`, NASA §3.2)
Every multi-file C project should include a `README` documenting:
- What the program/library does and how modules fit together
- All conditional compilation flags (`-D...`) and their effects
- Which files are platform/hardware-dependent
- Build and test commands

### 5. Portability First, Optimization Second (NASA §8)
- **Write portable ISO C first; optimize only where profiling proves it matters.** Clever optimizations are often obscure and can regress on other compilers or architectures.
- **Isolate non-portable code:** Separate platform-independent logic from OS/hardware-specific code into distinct `.c` files behind a common `.h` interface (e.g., `hal_gpio_rpi.c` vs. `hal_gpio_mock.c`).
- **Centralize platform quirks:** Confine `#ifdef` / `#if` platform adaptations to a single compatibility header (`platform.h`) rather than scattering `#ifdef` blocks throughout business logic.
- **Practical performance wins that preserve clarity (NASA §8.2):**
  - Pass structs by pointer (`const struct big *p`).
  - Minimize syscalls (`open`/`close`/unbuffered I/O)—batch or buffer I/O.
  - Free heap allocations promptly once no longer needed.
  - Document any intentionally tricky hot-path optimization clearly.

## Verification Workflow

Verify header self-containment (every `.h` compiles cleanly on its own), clean incremental builds, and strict symbol boundaries:

```sh
# 1. Verify each header is self-contained (doesn't rely on caller include order)
for h in include/*.h src/*.h; do
  cc -std=c11 -Wall -Wextra -Wpedantic -x c -fsyntax-only "$h"
done

# 2. Clean build and check exported symbols per object file
make clean && make
nm -g --defined-only build/*.o
```

## References
- [Standard File, Header & Function Templates](./references/file-and-function-templates.md) — Ready-to-use `.h`, `.c`, and opaque-module templates based on NASA SEL-94-003 Figures 4–7.
- [Portability Isolation & Multi-Target Makefiles](./references/portability-and-makefiles.md) — Platform abstraction pattern and clean dependency-tracking `Makefile` blueprint.
