# Scope, Linkage, Storage Duration, and Preprocessor (K&R2 Ch. 4 & App. A4, A10–A12)

## Storage Duration, Scope, and Linkage Matrix

| Declaration Context | Specifier | Scope | Storage Duration | Linkage | Default Init |
| :--- | :--- | :--- | :--- | :--- | :--- |
| File scope (outside functions) | *(none)* | File (from declaration to EOF) | Static (program lifetime) | External | Zero |
| File scope | `static` | File | Static | Internal (this `.c` only) | Zero |
| File scope | `extern` (no initializer) | File | Static | External (references definition elsewhere) | N/A (declaration) |
| Block scope (inside function) | *(none)* or `auto` | Block | Automatic (stack frame) | None | **Indeterminate** |
| Block scope | `static` | Block | Static (persists across calls) | None | Zero |
| Block scope | `extern` | Block | Static | External | N/A (declaration) |
| Function parameter | *(none)* | Function body | Automatic | None | Caller argument |

### Function Prototype Rules (Ch. 4.2, App. A10.1)
- Always write `(void)` for a zero-argument C function prototype: `int getch(void);`.
  - In C89–C17, `int getch();` means "unspecified parameters" (disabling argument-count checks), **not** "no parameters" (changed in C23).
- Always declare non-`int` returning functions before their first call; implicit `int` return was removed in C99.

---

## K&R Multi-File Module Pattern (Ch. 4.5 — Calculator Blueprint)

Split a program along cohesive data/behavior boundaries with one shared header (or one `.h` per module in larger projects):

```text
calc/
├── calc.h      # Shared constants (#define NUMBER '0') + public prototypes
├── main.c      # #include "calc.h" — top-level loop calling getop/push/pop
├── getop.c     # #include "calc.h" — tokenizer calling getch/ungetch
├── stack.c     # #include "calc.h" — static sp, static val[]; defines push/pop
└── getch.c     # #include "calc.h" — static buf[], static bufp; defines getch/ungetch
```

**Why this structure scales:**
- `stack.c` owns `sp` and `val[]` privately (`static`). Neither `main.c` nor `getop.c` can corrupt the stack index.
- Changing the stack implementation (e.g., from a fixed array to dynamic resizing) requires recompiling only `stack.c` and relinking.

---

## Preprocessor Mechanics & Pitfalls (Ch. 4.11, App. A12)

### Translation Order (App. A12)
1. Line splicing: backslash-newline (`\\\n`) pairs are deleted (allowing multi-line macros).
2. Comments are replaced by a single space.
3. Preprocessing directives (`#include`, `#define`, `#if`, etc.) execute and macros expand.
4. Adjacent string literals (`"hello, " "world"`) concatenate into a single literal.

### Classic Macro Pitfalls & Fixes

| Pitfall | Broken Macro | Safe Alternative |
| :--- | :--- | :--- |
| Operator precedence on expansion | `#define DOUBLE(x) x + x` (`2 * DOUBLE(3)` -> `2 * 3 + 3 = 9`) | `#define DOUBLE(x) ((x) + (x))` |
| Side effects evaluated twice | `#define MAX(a,b) ((a)>(b)?(a):(b))` with `MAX(i++, j++)` | `static inline int max_int(int a, int b) { return a > b ? a : b; }` |
| Dangling `else` in multi-statement macro | `#define LOG(x) a(x); b(x)` inside `if (ok) LOG(v); else ...` | `#define LOG(x) do { a(x); b(x); } while (0)` |
| Space between macro name & `(` | `#define MAX (a, b) ...` (defines object-like macro `MAX`!) | `#define MAX(a, b) ...` (no space before `(`) |
| Variable shadowing inside block macro | `#define SWAP(t,x,y) do { t tmp=x; x=y; y=tmp; } while(0)` fails if caller passes `tmp` | Use reserved-style/unique local name or a typed `static inline` helper |

### Stringification & Token Pasting Idioms (Ch. 4.11.2)
```c
/* Debug expression printer (K&R p. 90) */
#define dprint(expr) printf(#expr " = %g\n", (double)(expr))

/* Two-level indirection needed if an argument is itself a macro */
#define STR_INNER(x) #x
#define STR(x)       STR_INNER(x)

#define PASTE_INNER(a, b) a ## b
#define PASTE(a, b)       PASTE_INNER(a, b)
```
Without the two-level wrapper, `#` and `##` inhibit macro expansion of their arguments.
