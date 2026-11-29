---
name: c-gnu-coding-standards
description: >-
  Guides authoring and maintaining GNU-style C programs and libraries following
  the official 2026 GNU Coding Standards: GNU C formatting (2-space indented
  braces, column-1 function names, space before '('), zero-arbitrary-limits
  robustness, NUL/UTF-8 safety, mmap fallback, getopt_long (--help/--version),
  GNU error message format, gettext i18n, feature-test portability (HAVE_*), and
  DESTDIR-compliant GNU Makefiles. Use when contributing to GNU packages or
  building portable POSIX/GNU CLI utilities and libraries in C.
---

# GNU Coding Standards for C Programs & Libraries (2026 Edition)

Conventions distilled from the **GNU Coding Standards** (FSF, April 2026)—covering GNU's distinctive C formatting, "no arbitrary limits" engineering, standard CLI UX, diagnostics, internationalization, and `Makefile` packaging.

> **Style Precedence Note:** Always match the existing style of the codebase you are editing. Use this skill for GNU-style projects (`GCC`, `glibc`, `coreutils`, `binutils`, `GDB`, `Make`, or new GNU packages); use `c-style-and-idioms` for K&R / BSD / NASA brace-and-spacing conventions.

## Core GNU Engineering Rules

### 1. Robust C Without Arbitrary Limits (GNU §4.2, §4.12–4.13, §5.11)
- **Zero arbitrary fixed limits:** Never truncate long lines, paths, or symbol tables via fixed stack arrays (`char path[PATH_MAX]` fails or doesn't exist on GNU/Hurd!). Allocate and grow buffers dynamically (`getline()`, doubling `realloc`).
- **Preserve `NUL` (`'\0'`) and multibyte UTF-8 bytes:** File-processing utilities must handle binary `NUL` bytes without truncating lines—pass explicit `(char *buf, size_t len)` slices instead of assuming `strlen()`.
- **Check every syscall, `malloc`, and `realloc` (even when shrinking!):**
  - Non-interactive CLI tools: treat `malloc` failure as fatal (`xmalloc` / exit non-zero with message).
  - Interactive programs: abort only the current command and return to the command loop.
- **`mmap` per-file fallback (§5.11):** Never assume `mmap` succeeds on all regular files; attempt `mmap` per descriptor and fall back cleanly to `read`/`write` on `MAP_FAILED`.
- **Library discipline (§4.3):** Keep library functions reentrant. Prefix all public symbols with a `> 2`-char library prefix (`foo_...`), prefix private cross-file library symbols with `_foo_...`, and put independent public entry points in separate `.c` files so static archive (`libfoo.a`) linking pulls in minimal object code.

### 2. Distinctive GNU C Source Formatting (GNU §5.1–5.4)
- **79-character max line width.**
- **Function definitions:** Return type on its own line; **function name in column 1** and **opening `{` in column 1** so tools and `grep '^func_name'` locate definitions reliably.
- **2-space brace & body indentation:** Indent `{` and `}` by 2 spaces inside control structures, and indent statements inside `{ ... }` by another 2 spaces (4 spaces total from the `if`/`while`).
- **Space before `(`:** Put a space before `(` in both control keywords *and* function calls/declarations: `foo (x, y)`.
- **Line splits BEFORE operators:** Break long expressions *before* `&&`, `||`, `+`, `?`, `:`, adding parentheses so indentation matches operator precedence.
- **Naming & C constructs (§5.3–5.4):** `lower_snake_case` English words (name CLI flags after *meaning* like `ignore_space_change_flag`, not `-b`); prefer `enum` over `#define` for integer constants (visible in GDB); declare locals in narrowest scope; avoid `-Wshadow`; don't uglify clear code with gratuitous casts just to appease noisy lint flags.

### 3. Standard GNU CLI, Diagnostics & `gettext` (GNU §4.4, §4.8, §5.8)
- **Decode options with `getopt_long` (`<getopt.h>`):**
  - Every CLI tool must support `--version` and `--help`, writing to **`stdout`** (not `stderr`!) and exiting with `EXIT_SUCCESS` (`0`), ignoring other arguments.
  - `--version` prints canonical `"PkgName Version"` (never computed from `argv[0]`), copyright line, license blurb, and author credit.
- **Standard machine-parseable error format (§4.4):**
  - Source/file location (1-based line & column, 8-space tabs): `sourcefile:lineno:column: message`
  - General CLI runtime failure (to `stderr`): `program: inputfile: cannot open: strerror`
- **Internationalization (`gettext`, §5.8):** Wrap complete translatable sentences in `_("...")` (`gettext (...)`); never splice translated word fragments into `"%s is full"`.

### 4. Feature-Test Portability & GNU `Makefile` Contract (GNU §3.5, §5.5–5.6, §7.2)
- **Test features, not OS names:** Guard optional headers/syscalls with `#if HAVE_SYS_MMAN_H` / feature probes (Autoconf / Meson / CMake / Gnulib) rather than `#ifdef __linux__`.
- **64-bit / LLP64 & `off_t` awareness (§5.6):** Don't assume `sizeof (long) >= sizeof (size_t)` if supporting 64-bit Windows (`Mingw64`), and remember `off_t` can exceed `long` on 32-bit LFS systems.
- **GNU `Makefile` essentials (§7.2):** Include `-g` by default (`CFLAGS = -g -O2`), never strip in `install` (offer `install-strip`), honor **`$(DESTDIR)`** on every install target (`$(DESTDIR)$(bindir)`), support `prefix = /usr/local` + standard directory variables, and implement standard targets (`all`, `install`, `uninstall`, `clean`, `distclean`, `check`).

## Verification Workflow

```sh
# Format check using clang-format's built-in GNU preset
clang-format --style=GNU --dry-run --Werror src/*.c include/*.h

# Verify standard CLI contract (--help / --version exit 0 on stdout) and staged install
./myprog --version && ./myprog --help >/dev/null
make check && make DESTDIR=/tmp/stage_test install
```

## References
- [GNU C Formatting, Naming & Robustness Guide](./references/gnu-c-style-and-robustness.md) — Exact GNU brace/indent examples, `indent` / `clang-format` config, dynamic `getline` / NUL-safe buffer patterns, and `mmap` fallback.
- [GNU CLI (`getopt_long`), Error Formatting & `gettext` Templates](./references/gnu-cli-errors-and-gettext.md) — Compile-verified `getopt_long` `--help`/`--version` skeleton, diagnostic format specs, and `gettext` rules.
- [GNU `Makefile`, `DESTDIR` & Standard Directory Variables](./references/gnu-makefile-and-packaging.md) — Complete standards-compliant GNU `Makefile` with `DESTDIR`, `VPATH`, and all required targets.
