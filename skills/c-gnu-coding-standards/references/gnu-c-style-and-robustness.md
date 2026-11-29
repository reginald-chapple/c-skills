# GNU C Formatting, Naming, and Zero-Limit Robustness (GNU §4.2, §5.1–5.11)

## 1. Canonical GNU C Formatting Example (GNU §5.1 & §5.3)

Key visual markers of GNU C style:
- Return type on line 1; function name at column 1 on line 2; `{` at column 1 on line 3.
- Space before `(` on **calls and declarations**: `concat (s1, s2)`.
- Braces indented 2 spaces, body indented 2 more spaces; nested `if-else` inside `if` is always braced.
- Line continuations break **before** operators, parenthesized so indentation mirrors precedence.

```c
#include <errno.h>
#include <stddef.h>
#include <stdlib.h>
#include <string.h>

/* Concatenate S1 and S2 into a newly allocated string, or return NULL
   if memory allocation fails.  */
char *
concat_strings (const char *s1, const char *s2)
{
  size_t len1 = strlen (s1);
  size_t len2 = strlen (s2);
  char *result = malloc (len1 + len2 + 1);

  if (result == NULL)
    return NULL;

  if (len1 > 0
      && len2 > 0)
    {
      memcpy (result, s1, len1);
      memcpy (result + len1, s2, len2 + 1);
    }
  else if (len1 > 0)
    memcpy (result, s1, len1 + 1);
  else
    memcpy (result, s2, len2 + 1);

  return result;
}
```

### Tooling Equivalents
- **GNU `indent`:** `indent -gnu` (equivalent to `-nbad -bap -nbc -bbo -bl -bli2 -bls -ncdb -nce -cp1 -cs -di2 -ndj -nfc1 -nfca -hnl -i2 -ip5 -lp -pcs -psl -nsc -nsob`)
- **`clang-format` (`.clang-format`):**
  ```yaml
  BasedOnStyle: GNU
  ColumnLimit: 79
  AlwaysBreakAfterReturnType: AllDefinitions
  SpaceBeforeParens: Always
  ```

---

## 2. Reading Arbitrarily Long Lines (Including Embedded `NUL` Bytes — GNU §4.2)

POSIX.1-2008 / GNU `getline (&line, &cap, fp)` grows the heap buffer automatically and returns `ssize_t nread` (the exact byte count read, **even if the line contains `'\\0'` bytes!**):

```c
#define _POSIX_C_SOURCE 200809L
#include <stdio.h>
#include <stdlib.h>

int
process_stream_no_limits (FILE *fp)
{
  char *line = NULL;
  size_t cap = 0;
  ssize_t nread;

  while ((nread = getline (&line, &cap, fp)) != -1)
    {
      /* Process explicit [line, line + nread) slice — safe with embedded '\0'!  */
      if (fwrite (line, 1, (size_t) nread, stdout) != (size_t) nread)
        {
          free (line);
          return -1;
        }
    }

  free (line);
  return ferror (fp) ? -1 : 0;
}
```

---

## 3. Per-File `mmap` with Automatic `read` Fallback (GNU §5.11)

Never assume `mmap` works on every file descriptor (pipes, special filesystems, Hurd translators, or certain network mounts return `MAP_FAILED`):

```c
#define _POSIX_C_SOURCE 200809L
#include <sys/mman.h>
#include <sys/stat.h>
#include <unistd.h>

int
scan_fd_with_fallback (int fd, int (*consume) (const char *buf, size_t len))
{
  struct stat st;
  if (fstat (fd, &st) == 0 && S_ISREG (st.st_mode) && st.st_size > 0)
    {
      size_t len = (size_t) st.st_size;
      void *mapped = mmap (NULL, len, PROT_READ, MAP_PRIVATE, fd, 0);
      if (mapped != MAP_FAILED)
        {
          int rc = consume ((const char *) mapped, len);
          munmap (mapped, len);
          return rc;
        }
      /* MAP_FAILED on this file: fall through cleanly to buffered read()!  */
    }

  char buf[8192];
  for (;;)
    {
      ssize_t n = read (fd, buf, sizeof buf);
      if (n == 0)
        return 0;
      if (n < 0)
        return -1;
      if (consume (buf, (size_t) n) < 0)
        return -1;
    }
}
```
