# Expert C Systems Challenges & Classic C Interview Puzzles

Hands-on experiments and classic systems C interview problems from *Expert C Programming* (Chapters 1, 5–8 & Appendix A).

## Binary & Runtime Memory Experiments
1. **`.bss` vs `.data` Disk Footprint (Ch. 6, p. 123):**
   - Compile a minimal `main(void)` with `int arr[100000];` and inspect both `ls -lh a.out` and `size a.out`.
   - Now change it to `int arr[100000] = {1};`, recompile, and compare the executable file size on disk vs. `.data`/`.bss` columns in `size`.
   - Finally, move `int local[100000];` inside `main()` and verify it vanishes from both `.data` and `.bss` (allocated at runtime on the stack).
2. **Map Your Process Segments Live (Ch. 6, p. 127):**
   - Write a 25-line C program that prints `%p` addresses of: `main` (`.text`), a string literal (`.rodata`), an initialized global (`.data`), an uninitialized global (`.bss`), a `malloc(16)` block (heap), and a local variable in `main` and a nested helper (stack growth direction).
3. **Measure L1/L2/L3 Cache Effects (Ch. 7, p. 155):**
   - Allocate a `4096 x 4096` `int` matrix and time 50 passes of row-major sum vs. column-major sum using `clock_gettime(CLOCK_MONOTONIC, ...)` under `-O2`.
4. **Recover Cleanly with `setjmp`/`longjmp` (Ch. 6, p. 134):**
   - Build a tiny command loop that uses `sigsetjmp` / `siglongjmp` (POSIX signal-safe variant) or a `volatile sig_atomic_t` flag on `SIGINT` (`Ctrl-C`) to abort the current command and return to the prompt instead of terminating.

## Classic Systems C Interview Problems (Ch. 1 & Appendix A)
1. **`time_t` Wraparound (Ch. 1, p. 5):** Inspect `sizeof(time_t)` on 32-bit vs. 64-bit targets (`2038-01-19 03:14:07 UTC` on signed 32-bit `time_t`) and compute the max representable UTC timestamp via `gmtime` / `ctime`.
2. **Detect a Cycle in a Singly Linked List in `O(n)` Time and `O(1)` Space (App. A):** Implement Floyd's tortoise-and-hare two-pointer algorithm (`slow = slow->next; fast = fast->next->next;`), plus find the exact cycle entry node.
3. **Library Call vs. System Call (App. A):** Explain and benchmark the boundary difference between `fread()`/`printf()` (user-space buffered library functions in `libc`) and `read()`/`write()` (kernel trap via syscall instruction, switching privilege rings and saving context).
4. **File Descriptor vs. `FILE *` (App. A):** Contrast a kernel table integer index (`int fd`) with `stdio`'s user-space struct pointer (`FILE *`) holding an internal buffer, read/write cursor, status flags, and the underlying `fd`.
5. **Reservoir Sampling — Pick One Line Uniformly at Random in One Pass (App. A):** Given a stream/file of unknown length `N`, choose a single line with exact probability `1/N` using `O(1)` memory (keep line 1; on the `k`-th line, replace the chosen line with probability `1/k`).
