# Defensive Idioms, Error Handling, and C/C++ Interop (CMU §5 + NASA §6 & §8)

## 1. `const`-Correctness Patterns
- Pointer to read-only data (most common for function inputs): `const char *src`
- Constant pointer to mutable data: `char *const dst`
- Constant pointer to read-only data: `const char *const ptr`
- Rule of thumb: read right-to-left around `*`. Marking input pointers `const` lets callers safely pass string literals and `const` structs without casts.

## 2. Error Return Checking Policy (CMU §5)
- **Check every syscall and library allocator:** `open`, `read`, `write`, `close`, `fopen`, `fclose` (especially after writes!), `malloc`, `calloc`, `realloc`.
- **Include OS error text:** Use `perror(context)` or `fprintf(stderr, "%s: open %s: %s\n", prog, path, strerror(errno));` (save `errno` immediately before calling any other library function that could overwrite it).
- **Safe `realloc` pattern** (prevents leaking the original block when `realloc` returns `NULL`):
  ```c
  void *tmp = realloc(buf, new_cap);
  if (tmp == NULL) {
      /* buf is still valid and must be freed by caller/cleanup */
      return -1;
  }
  buf = tmp;
  ```
- **Explicitly discarding a return value:** If intentionally ignoring a non-critical return (e.g., `snprintf` during best-effort logging), cast to `(void)` or document why.

## 3. Preprocessor Conditionals: `#if` vs `#ifdef` (CMU §5)
```c
/* Prefer #if: treats both undefined DEBUG and -DDEBUG=0 as disabled */
#if defined(MYPKG_DEBUG) && MYPKG_DEBUG
    log_debug_state();
#endif

/* Prefer defined() when combining feature checks */
#if !defined(MYPKG_DEFAULT_TIMEOUT_MSECS)
#define MYPKG_DEFAULT_TIMEOUT_MSECS 5000u
#endif

/* Avoid bare #if 0; use descriptive named flags with rationale */
#if TEMP_DISABLED_LEGACY_PARSER
/* Disabled 2026-11-29 while migrating to streaming parser; remove in v2. */
#endif
```

## 4. Floating-Point Guardrails (CMU §5)
- Never use `float` or `double` as a loop counter—accumulated rounding error can add or skip iterations.
- Never compare floats with `==` or `!=`:
  ```c
  #include <math.h>
  #include <stdbool.h>

  static bool nearly_equal(double a, double b, double rel_tol, double abs_tol)
  {
      double diff = fabs(a - b);
      double scale = fmax(fabs(a), fabs(b));
      return diff <= fmax(abs_tol, rel_tol * scale);
  }
  ```

## 5. C/C++ Interoperable Header Template (CMU §5)
C++ mangles function names to support overloading; C does not. Every public C header that might be included from C++ must disable name mangling cleanly:

```c
#ifndef MYPKG_API_H
#define MYPKG_API_H

#include <stddef.h>
#include <stdint.h>

#ifdef __cplusplus
extern "C" {
#endif

int mypkg_init(const char *config_path);
void mypkg_shutdown(void);

#ifdef __cplusplus
}
#endif

#endif /* MYPKG_API_H */
```
Also avoid C++ keywords (`class`, `new`, `delete`, `template`, `namespace`, `typename`, `private`, `public`) as identifier or parameter names in shared `.h` files.
