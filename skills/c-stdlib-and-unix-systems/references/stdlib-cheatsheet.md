# ANSI C Standard Library Cheatsheet (K&R2 Ch. 7 & Appendix B)

## `printf` / `snprintf` Conversion Specifiers (K&R2 Table 7-1, p. 154)

Format syntax: `%[flags][width][.precision][length]specifier`

| Specifier | Argument Type | Output |
| :--- | :--- | :--- |
| `%d`, `%i` | `int` | Signed decimal |
| `%u` | `unsigned int` | Unsigned decimal |
| `%o` | `unsigned int` | Unsigned octal (no leading `0` unless `#`) |
| `%x`, `%X` | `unsigned int` | Unsigned hex (`a-f` / `A-F`; `#` adds `0x`/`0X`) |
| `%c` | `int` (converted to `unsigned char`) | Single character |
| `%s` | `const char *` | Null-terminated string (or at most `precision` chars) |
| `%f` | `double` | Fixed-point decimal (`[-]mmm.dddddd`) |
| `%e`, `%E` | `double` | Scientific notation (`[-]m.dddddde±xx`) |
| `%g`, `%G` | `double` | Shorter of `%f` or `%e` |
| `%p` | `const void *` | Pointer representation (cast non-`void *` pointers to `(const void *)`) |
| `%%` | *(none)* | Literal `%` |

**Common length modifiers:** `h` (`short`), `l` (`long`), `ll` (`long long`, C99), `z` (`size_t`, C99 — e.g. `%zu`), `t` (`ptrdiff_t`, C99 — e.g. `%td`).
**Dynamic width/precision:** Use `*` to pass an `int` argument: `printf("%.*s\n", (int)max_len, s);`.

---

## `scanf` / `sscanf` Pitfalls (K&R2 §7.4)
- Arguments **must be pointers** (`&x`, not `x`); forgetting `&` is immediate UB.
- `%s`, `%d`, `%f`, etc. skip leading whitespace, **except `%c` and `%[...]`** (prefix with a space `" %c"` to skip whitespace).
- Always specify a max width on `%s` equal to `buffer_size - 1` (`%63s` for `char buf[64]`).
- Prefer reading a whole line with `fgets()` and then parsing with `sscanf()` or `strtol()`/`strtod()` so malformed input never leaves unread junk stuck in `stdin`.

---

## K&R2 Appendix B Standard Headers Overview

| Section | Header | Key Facilities & Safety Notes |
| :---: | :--- | :--- |
| B1 | `<stdio.h>` | `fopen`, `fclose`, `fflush`, `fread`, `fwrite`, `fgets`, `fputs`, `fprintf`, `snprintf`, `fseek`, `ftell`, `feof`, `ferror`, `perror`. Always check `fopen != NULL` and `ferror`. |
| B2 | `<ctype.h>` | `isalpha`, `isdigit`, `isalnum`, `isspace`, `isxdigit`, `tolower`, `toupper`. **Cast `char` inputs to `(unsigned char)`** before passing (`isalpha((unsigned char)c)`). |
| B3 | `<string.h>` | `strlen`, `strcmp`, `strncmp`, `strcpy`/`strncpy`, `strchr`, `strstr`, `memcpy`, `memmove`, `memset`, `memcmp`. Use `memmove` (not `memcpy`) when source and destination overlap. |
| B4 | `<math.h>` | `sin`, `cos`, `atan2`, `exp`, `log`, `pow`, `sqrt`, `ceil`, `floor`, `fabs`, `fmod`. Link with `-lm` on Linux/POSIX systems when required. |
| B5 | `<stdlib.h>` | `malloc`, `calloc`, `realloc`, `free`, `strtol`, `strtod`, `qsort`, `bsearch`, `abs`, `rand`/`srand`, `exit`, `atexit`, `getenv`. Prefer `strtol`/`strtod` over `atoi`/`atof` for error detection; assign `realloc` to a temporary pointer so you don't leak the original block on `NULL`. |
| B6 | `<assert.h>` | `assert(expr)` — aborts with file/line on failure; compiled out when `NDEBUG` is defined. Never put required side effects inside `assert(...)`. |
| B7 | `<stdarg.h>` | `va_list`, `va_start`, `va_arg`, `va_end` (plus `va_copy` in C99). |
| B8 | `<setjmp.h>` | `setjmp` / `longjmp` non-local jumps. Local non-`volatile` variables modified between `setjmp` and `longjmp` have indeterminate values; never `longjmp` into a returned function. |
| B9 | `<signal.h>` | `signal`, `raise`. Only touch `volatile sig_atomic_t` flags and call async-signal-safe functions inside a handler (prefer POSIX `sigaction`). |
| B10 | `<time.h>` | `clock`, `time`, `difftime`, `mktime`, `localtime`, `gmtime`, `strftime`. |
| B11 | `<limits.h>`, `<float.h>` | Portable numeric bounds: `CHAR_BIT`, `INT_MIN`, `INT_MAX`, `UINT_MAX`, `LONG_MAX`, `DBL_EPSILON`, `DBL_MAX`. |
