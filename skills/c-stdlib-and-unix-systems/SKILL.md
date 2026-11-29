---
name: c-stdlib-and-unix-systems
description: >-
  Guides C standard library I/O (stdio, printf/scanf, stdarg.h, stderr/exit),
  Appendix B standard headers, and low-level UNIX systems programming (file
  descriptors, open/read/write/lseek, buffered FILE implementation, directory
  traversal, and free-list malloc/free storage allocation) based on K&R2
  Chapters 7-8 and Appendix B. Use when writing C CLI tools, handling files or
  variadic functions, working with POSIX syscalls, or studying libc internals.
---

# C Standard Library & UNIX Systems Interface (K&R2 Ch. 7–8, App. B)

Standard library I/O discipline and POSIX/UNIX systems internals distilled from K&R2 Chapters 7–8 and Appendix B, with modern safety upgrades.

## Core Principles

### 1. Standard I/O Safety & Discipline (Ch. 7.1–7.7)
- **Never use `gets()`:** Removed in C11 because it cannot bound buffer writes. Always use `fgets(buf, sizeof(buf), fp)` (and strip any trailing `'\n'`).
- **Never pass untrusted input as a `printf` format string:** Always write `printf("%s", s)` or `fputs(s, stdout)`, never `printf(s)` (K&R §7.2 warning).
- **Prefer `snprintf` over `sprintf`** to prevent buffer overflows.
- **Always bound `%s` in `scanf`/`sscanf`** and check the return value (number of successfully assigned items, or `EOF`):
  ```c
  char word[64];
  if (scanf("%63s", word) != 1) { /* handle mismatch or EOF */ }
  ```
- **Error reporting & exit codes (Ch. 7.6):** Write diagnostics to `stderr` (`fprintf(stderr, "%s: ...", argv[0])`) so redirected `stdout` stays clean. Check `ferror(stdout)` after output loops, close files (`fclose`), and return `EXIT_SUCCESS` (`0`) or `EXIT_FAILURE` (non-zero).

### 2. Variable-Length Argument Lists (`<stdarg.h>`, Ch. 7.3)
- Every variadic function requires at least one named parameter before `...`.
- Follow the strict lifecycle: `va_list ap;` -> `va_start(ap, last_named);` -> `va_arg(ap, promoted_type)` -> `va_end(ap);`.
- **Default argument promotion trap:** In `...`, `char` and `short` promote to `int`, and `float` promotes to `double`. Calling `va_arg(ap, char)` or `va_arg(ap, float)` is undefined behavior—read `int` or `double` instead.

### 3. Low-Level UNIX File Descriptors & Syscalls (Ch. 8.1–8.4)
- Standard descriptors opened by the shell: `0` (`STDIN_FILENO`), `1` (`STDOUT_FILENO`), `2` (`STDERR_FILENO`).
- Core unbuffered syscalls (`<unistd.h>`, `<fcntl.h>`):
  - `open(path, flags, mode)` -> fd or `-1`
  - `read(fd, buf, n)` -> bytes read (`0` on EOF, `-1` on error; **may return fewer than `n` bytes**, so loop for full reads)
  - `write(fd, buf, n)` -> bytes written (`-1` on error; **may perform a partial write**, so loop until all bytes are written)
  - `lseek(fd, offset, whence)` -> new offset (`SEEK_SET`, `SEEK_CUR`, `SEEK_END`) or `(off_t)-1`
  - `close(fd)` / `unlink(path)`
- **Buffering matters (Ch. 8.2):** Syscalls cross the user/kernel boundary; reading 1 byte per `read()` is dramatically slower than reading into a `BUFSIZ` (e.g., 4096–8192 byte) buffer.

### 4. How `stdio`, Directories, and `malloc` Work Under the Hood (Ch. 8.5–8.7)
- **Buffered `FILE` (`fopen` / `_fillbuf`):** Wraps a raw `fd` with a heap buffer (`base`), current pointer (`ptr`), remaining count (`cnt`), and bit flags (`_READ`, `_WRITE`, `_EOF`, `_ERR`). `getc` decrements `cnt` inline and calls `_fillbuf` only when the buffer empties.
- **Directory traversal (`stat` / `opendir` / `readdir`):** Use POSIX `<dirent.h>` (`DIR *`, `struct dirent`) and `<sys/stat.h>` (`stat`, `S_ISDIR(st.st_mode)`) rather than reading raw directory inodes directly. Always skip `"."` and `".."` when recursing.
- **Free-list `malloc` / `free` (Ch. 8.7):** Maintains a circular address-ordered singly linked list of free blocks, each prefixed by an alignment-padded `Header` (`ptr` + `size` in header units). `malloc` uses next-fit search (splitting tail ends), calls `morecore` (`sbrk` / `mmap` in modern OSes) in chunks (`NALLOC`), and `free` coalesces adjacent lower and upper free blocks to fight fragmentation.
- See [unix-internals-patterns.md](./references/unix-internals-patterns.md) for the complete K&R blueprints and modern POSIX notes.

## Verification Workflow

Compile with POSIX feature macros and sanitizers; check for leaked file descriptors and heap allocations:

```sh
cc -std=c11 -D_POSIX_C_SOURCE=200809L -Wall -Wextra -Wpedantic -fsanitize=address,undefined -g file.c -o out && ./out
```

Verify return values on every syscall (`open`, `read`, `write`, `close`, `stat`) and inspect `errno` via `perror(...)` or `strerror(errno)`.

## References
- [ANSI C Standard Library Cheatsheet (Appendix B)](./references/stdlib-cheatsheet.md) — `printf`/`scanf` specifiers and all 11 K&R Appendix B headers with safety notes.
- [UNIX Internals Blueprints (K&R2 Ch. 8)](./references/unix-internals-patterns.md) — Buffered syscall loop, `FILE`/`_fillbuf`, `fsize` directory walker, and K&R's coalescing `malloc`/`free` allocator.
- [K&R2 Chapters 7–8 Curated Exercises](./references/exercises.md) — `minprintf`, syscall `cat`, `fseek`, `calloc`, and hardened allocator drills.
