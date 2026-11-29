# K&R2 Chapters 7–8 Curated Deep-Dive Exercises

## Chapter 7: Standard Library & Formatted I/O
- **Ex. 7-1 (Invocation-aware case converter):** Inspect `argv[0]` to convert stdin to lowercase or uppercase depending on the executable name.
- **Ex. 7-3 (`minprintf`) & Ex. 7-4 (`minscanf`):** Extend K&R's `<stdarg.h>` `minprintf` to support field width, precision, `%x`, `%o`, `%u`, and write an analogous `minscanf`.
- **Ex. 7-6 (File diff):** Compare two files line by line and print the first line (with line number) where they differ, handling unequal file lengths cleanly.
- **Ex. 7-7 (Multi-file pattern finder):** Extend Ch. 5's `find` to search named files from `argv` (prefixing matches with filename) or fall back to `stdin`.

## Chapter 8: UNIX Syscalls & `libc` Internals
- **Ex. 8-1 (Syscall `cat`):** Rewrite `cat` using `open`, `read`, `write`, `close` (no `<stdio.h>` for data transfer) and benchmark buffer sizes (`1`, `64`, `4096`, `65536` bytes) against `stdio` `cat`.
- **Ex. 8-2 & 8-3 (Custom `stdio`):** Implement `my_fopen`, `_fillbuf`, `_flushbuf`, `my_fflush`, and `my_fclose` on top of raw syscalls.
- **Ex. 8-4 (`my_fseek`):** Implement `fseek` on top of `lseek` for your custom `MY_FILE`, properly flushing write buffers or discarding buffered read data.
- **Ex. 8-5 (Extended `fsize`):** Enhance the `<dirent.h>` + `stat()` walker to print permissions, link count, size, and modification time (like `ls -l`).
- **Ex. 8-6 (`my_calloc`):** Implement `calloc(n, size)` atop K&R's `malloc`, checking for `n * size` integer overflow before allocating and zeroing the block.
- **Ex. 8-7 & 8-8 (Hardened allocator & `bfree`):** Add sanity bounds/zero-size checks to K&R's `malloc`/`free` (backed by a fixed static arena or `mmap` so it runs cleanly on modern macOS/Linux without deprecated `sbrk`), and implement `bfree(p, n)` to donate an arbitrary static array into the free list.
