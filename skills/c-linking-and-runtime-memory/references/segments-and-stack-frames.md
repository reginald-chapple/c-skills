# Binary Segments, Stack Frames, and `setjmp`/`longjmp` (Expert C Ch. 6)

## Process Virtual Address Space Layout

```text
High Addresses
┌──────────────────────────────────────────────────────────┐
│ Command-line argv[], envp[] strings                      │
├──────────────────────────────────────────────────────────┤
│ Stack (grows downward ↓ on most architectures)           │
│   Activation records: args, return addr, frame ptr,      │
│   automatic (local non-static) variables                 │
├──────────────────────────┬───────────────────────────────┤
│                          ↓                               │
│                  (Unmapped gap / mmap)                   │
│                          ↑                               │
├──────────────────────────┴───────────────────────────────┤
│ Heap (malloc / mmap arenas)                              │
├──────────────────────────────────────────────────────────┤
│ .bss  — Zero-initialized globals & statics               │
│         (No payload bytes in disk binary; zeroed by OS)  │
├──────────────────────────────────────────────────────────┤
│ .data — Explicitly initialized non-const globals/statics │
│         (Stored in disk binary; mapped read-write)       │
├──────────────────────────────────────────────────────────┤
│ .rodata / .text — Machine code & const/string literals   │
│         (Stored in disk binary; mapped read-only/exec)   │
├──────────────────────────────────────────────────────────┤
│ Guard page at 0x0 (traps NULL pointer dereferences)      │
└──────────────────────────────────────────────────────────┘
Low Addresses
```

### Where Does Each C Variable Live?

| Declaration | Segment | Disk Binary Cost? | Runtime Init |
| :--- | :--- | :---: | :--- |
| `int big[100000];` (file scope) | `.bss` | **No** (metadata only) | Zeroed by OS |
| `int big[100000] = {1};` (file scope) | `.data` | **Yes** (~400 KB on disk) | Loaded from file |
| `static int cache[4096];` (inside fn) | `.bss` | **No** | Zeroed by OS |
| `const char msg[] = "hello";` (file scope) | `.rodata` / `__TEXT,__const` | **Yes** | Read-only page |
| `void f(void) { int buf[256]; }` | Stack | **No** | Uninitialized (garbage) |
| `malloc(1024)` | Heap | **No** | Uninitialized (`calloc` zeros) |

---

## Stack Activation Records & Lifetimes (Ch. 6)

Each function call pushes a stack frame holding:
1. Incoming arguments (in ABI registers first on x86-64/ARM64, spilled to stack as needed)
2. Return address and saved caller frame pointer
3. Callee-saved registers and local automatic variables

**Classic Dangling-Frame Bug:**
```c
/* BROKEN: buf[] dies the instant bad_greeting() returns */
char *bad_greeting(const char *name)
{
    char buf[64];
    snprintf(buf, sizeof(buf), "Hello, %s", name);
    return buf; /* UB: caller receives pointer into dead stack frame */
}
```
Fix by either accepting caller-owned output buffer `(char *out, size_t out_cap)` or returning heap-allocated memory with documented `free()` ownership.

---

## Non-Local Jumps: `setjmp` and `longjmp` (Ch. 6, pp. 132–135)

`setjmp(jmp_buf env)` saves the current CPU register context (stack pointer, frame pointer, program counter) and returns `0`. Later calling `longjmp(env, val)` unwinds the stack straight back to that `setjmp` site, making `setjmp` return `val` (or `1` if `val == 0`).

### Critical Rules
1. **`volatile` for modified locals:** Any non-static local variable in the function calling `setjmp` that changes before `longjmp` **must** be `volatile`, or it may revert to its stale register value:
   ```c
   #include <setjmp.h>

   static jmp_buf g_recover;

   int run_transaction(void)
   {
       volatile int stage = 0; /* MUST be volatile */

       if (setjmp(g_recover) != 0) {
           /* Reached via longjmp: stage reliably reflects latest assignment */
           rollback_from_stage(stage);
           return -1;
       }

       stage = 1;
       step_one();
       stage = 2;
       step_two(); /* may call longjmp(g_recover, 1) on fatal error */
       return 0;
   }
   ```
2. **Never jump downward into a returned frame:** Once the function that called `setjmp` returns, its `jmp_buf` is invalid forever.
3. **No automatic cleanup in C:** Unlike C++ exceptions, `longjmp` skips intermediate stack frames without freeing `malloc` blocks or closing descriptors—track resources explicitly before jumping.
