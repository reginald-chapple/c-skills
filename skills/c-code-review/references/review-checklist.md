# Complete C Code Review Checklist (K&R2 + Expert C + CMU/NetBSD + NASA SEL-94-003)

Use this table during PR reviews or self-audits before merging C changes.

## 1. Memory, Pointers & I/O Safety (Blocker)

| Check | Anti-Pattern | Preferred Fix |
| :--- | :--- | :--- |
| Allocation checks | `p = malloc(n); p[0] = 0;` | Check `if (p == NULL)` immediately; handle or jump to `cleanup:` |
| Safe `realloc` | `p = realloc(p, sz);` (leaks `p` on `NULL`) | `void *tmp = realloc(p, sz); if (!tmp) ...; p = tmp;` |
| List free loop (UAF) | `for (p = h; p; p = p->next) free(p);` | Save `next = p->next;` *before* `free(p);` |
| Unaligned pointer cast | `*(uint32_t *)(buf + 1)` (`SIGBUS` / aliasing UB) | `uint32_t v; memcpy(&v, buf + 1, sizeof(v));` |
| String literal mutability | `char *s = "abc"; s[0] = 'x';` | `const char *s = "abc";` or mutable `char s[] = "abc";` |
| Missing comma in string array | `{"-a", "-b" "-c"}` (silently merges `"-bc"`) | Audit array initializers for trailing/separating commas |
| Unbounded string I/O | `gets(buf)`, `scanf("%s", buf)`, `sprintf(...)` | `fgets(buf, sizeof(buf), fp)`, `scanf("%63s", buf)`, `snprintf(...)` |
| Format string injection | `printf(user_msg);` | `printf("%s", user_msg);` or `fputs(user_msg, stdout);` |
| `<ctype.h>` domain | `isdigit(s[i])` when `char` is signed | `isdigit((unsigned char)s[i])` |
| `EOF` truncation | `char c = getchar();` | `int c = getchar();` |
| Overlapping copies | `memcpy(buf, buf + 1, n);` | `memmove(buf, buf + 1, n);` |
| Partial syscalls | Single `write(fd, buf, n)` ignoring short count | Loop until all bytes written, retrying on `EINTR` |

## 2. Types, Expressions & Undefined Behavior (Blocker / High)

| Check | Anti-Pattern | Preferred Fix |
| :--- | :--- | :--- |
| Precedence: bitwise vs `==` | `if (flags & MASK == 0)` | `if ((flags & MASK) == 0)` |
| Precedence: `=` vs `!=` | `while (c = getchar() != EOF)` | `while ((c = getchar()) != EOF)` |
| Evaluation order UB | `a[i] = i++;` or `f(++n, n)` | Split side effects across separate statements |
| `sizeof` unsigned mix | `int d = -1; if (d <= ARRAY_LEN(a) - 2)` | Cast `(ptrdiff_t)ARRAY_LEN(a)` or guard `d >= 0` first |
| Reverse unsigned loop | `for (size_t i = n - 1; i >= 0; i--)` | `for (size_t i = n; i-- > 0; )` |
| Bit-shift UB | Shifting signed negative values or `x << 32` on 32-bit | Use unsigned types and verify `shift < bit_width` |
| Float equality / loops | `if (x == 0.1)` or `for (float f = 0; ...)` | Use integer loop counters and tolerance/range checks (`<=`, `>=`) |
| `va_arg` promotions | `va_arg(ap, char)` or `va_arg(ap, float)` | Read promoted `int` or `double` |
| Non-`volatile` across `setjmp` | Modifying local `int stage` before `longjmp` | Mark modified locals in `setjmp` frame `volatile` |

## 3. Headers, Linkage & Preprocessor (High / Medium)

| Check | Anti-Pattern | Preferred Fix |
| :--- | :--- | :--- |
| `extern` pointer/array mismatch | `char a[10];` in `a.c` + `extern char *a;` in `b.c` | Declare `extern char a[];` in shared `.h` included by both |
| `libc` symbol interposition | Non-`static` `select()`, `read()`, `log()`, `index()` | Mark private functions `static`; prefix exported APIs (`pkg_...`) |
| Header variable definitions | `int g_count = 0;` in `foo.h` | `extern int g_count;` in `foo.h`, define once in `foo.c` |
| Reserved guard identifiers | `#ifndef _FOO_H_` | `#ifndef MYPKG_FOO_H` (no leading/trailing underscores) |
| Private symbol leakage | Helper functions/state missing `static` | Mark all module-internal symbols `static`; verify via `nm -g` |
| Prototype consistency | `.c` omits `#include "own.h"` or uses `int f();` | Include `"own.h"` first; write `int f(void);` |
| `#ifdef` boolean flag bug | `#ifdef DEBUG` fails on `-DDEBUG=0` | `#if defined(DEBUG) && DEBUG` or `#if DEBUG` |
| Unsafe expression macro | `#define SQ(x) x * x` or `MAX(i++, j++)` | `((x) * (x))` or prefer `static inline` functions |
| Multi-statement macro | `#define LOG(x) a(x); b(x)` | `do { a(x); b(x); } while (0)` |
| C/C++ interop | Public `.h` missing `extern "C"` | Wrap public declarations in `#ifdef __cplusplus extern "C" { #endif` |

## 4. Portability, Architecture & Style (Medium / Low)

| Check | Anti-Pattern | Preferred Fix |
| :--- | :--- | :--- |
| Struct padding waste | `char a; double b; char c;` | Order fields by decreasing alignment (`double b; char a; char c;`) |
| Wire/disk serialization | Writing raw `struct` with padding, `enum`, or bit-fields | Encode explicit fixed-width `<stdint.h>` bytes with defined endianness |
| Platform coupling | `#ifdef __linux__` scattered across core logic | Isolate platform code in `platform/*.c` + centralized `platform.h` |
| Shadowed variables | Local variable shares name with global/outer var | Rename local; enforce with `-Wshadow` |
| Implicit non-zero tests | `if (!strcmp(a, b))` or `if (err_fn())` | `if (strcmp(a, b) == 0)` and `if (err_fn() != 0)` |
| Missing `const` | `size_t count(char *s)` that never mutates `s` | `size_t count(const char *s)` |
| Undocumented fall-through | Silent `case` fall-through or missing `default:` | Add `/* fall through */` and defensive `default:` |
| Magic numbers & dead `#if 0` | Bare `22`, `512`, or unexplained `#if 0` | Named `enum`/`const`/`#define` and descriptive flags or delete dead code |

## 5. Modern C, Concurrency, Signals & POSIX IPC (Blocker / High)

| Check | Anti-Pattern | Preferred Fix |
| :--- | :--- | :--- |
| `restrict` overlap UB | Passing overlapping slices to `T *restrict` params | Remove `restrict` or document & enforce disjoint ranges |
| Bare `inline` in `.h` | `inline int f(int x) { ... }` (undefined symbol at link) | Use `static inline` in C headers |
| Portable fixed-width `printf` | `printf("%lu", u64)` (breaks across LP64 / LLP64 / 32-bit) | `#include <inttypes.h>` and `printf("%" PRIu64, u64)` |
| `volatile` as thread sync | Using `volatile int ready` between pthreads | Use `pthread_mutex_t` or C11 `<stdatomic.h>` |
| Condvar spurious wakeup | `if (q->count == 0) pthread_cond_wait(...)` | Always loop: `while (q->count == 0 && !q->closed)` |
| Deadlock from lock order | Thread 1 locks `A -> B`; Thread 2 locks `B -> A` | Enforce one global lock acquisition hierarchy; verify with TSan |
| Async-signal-unsafe handler | Calling `printf`, `malloc`, `free`, or mutex lock in handler | Only set `volatile sig_atomic_t` (saving/restoring `errno`) or self-pipe `write()` |
| Pipe EOF hang | Reader leaves its copy of `pipefd[1]` open after `fork` | Close unused pipe ends in *both* parent and child immediately |
| Child `exit()` after failed `exec` | `execvp(...); exit(1);` (flushes parent `stdio` twice!) | Flush before `fork()`, and call `_exit(127)` in child |
| Zombie process leak | Spawning children without `waitpid` or `WNOHANG` loop | Reap in loop `while (waitpid(-1, NULL, WNOHANG) > 0)` |
