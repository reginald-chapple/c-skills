---
name: c-program-structure-and-preprocessor
description: >-
  Guides multi-file C program organization, header file design, scope, storage
  classes, linkage (extern/static), initialization rules, and safe C preprocessor
  macros based on K&R2 Chapter 4 and Appendix A4/A10-A12. Use when splitting C
  code across translation units, fixing linker or multiple-definition errors,
  encapsulating module state, or writing and auditing preprocessor macros.
---

# C Program Structure, Scope, and Preprocessor (K&R2 Ch. 4)

Multi-file engineering, linkage discipline, and preprocessor safety distilled from K&R2 Chapter 4 and Appendix A4, A10–A12.

## Core Principles

### 1. Declarations vs. Definitions & Multi-File Organization (Ch. 4.3–4.5)
- **Declaration** announces an identifier's type/signature without allocating storage (`extern int sp;`, `double pop(void);`).
- **Definition** creates the object or function and allocates storage (`int sp = 0;`, `double pop(void) { ... }`).
- **One Definition Rule:** Every external variable or non-`static` function must be **defined in exactly one `.c` file**; other translation units access it via declarations in a shared `.h` file.
- **Header hygiene:**
  - Put public function prototypes, `typedef`s, `struct`/`enum` definitions, `#define` constants, and `extern` declarations in `.h` files.
  - **Never** put variable definitions (`int count = 0;`) or non-`inline` function definitions in a header—including it in two `.c` files causes duplicate-symbol linker errors.
  - Always include a module's own `.h` file inside its `.c` file so the compiler verifies that definitions match the public prototypes.
  - Guard every header against multiple inclusion:
    ```c
    #ifndef CALC_H
    #define CALC_H
    /* declarations */
    #endif /* CALC_H */
    ```

### 2. Encapsulation with `static` (Ch. 4.6)
- **File-scope `static`** restricts an object or function to **internal linkage**—visible only inside that `.c` translation unit.
  - Mark every helper function and module-private state variable `static` by default (e.g., K&R's calculator stack `static int sp;` and `static double val[MAXVAL];` in `stack.c`).
  - Only symbols declared in the module's `.h` file should have external linkage.
- **Block-scope `static`** keeps a local variable's storage alive for the entire program lifetime while limiting its visibility to that function/block (initialized once before program startup). Avoid it in functions that must be reentrant or thread-safe.

### 3. Initialization Rules (Ch. 4.9)
- **Static-duration objects** (external and `static` variables) are guaranteed zero-initialized (`0` / `0.0` / `NULL`) if no explicit initializer is given; explicit initializers must be constant expressions.
- **Automatic (local) variables** have **indeterminate (garbage) values** unless explicitly initialized—always initialize locals before reading them.
- **Partial aggregate initialization:** If an array or struct has fewer initializers than elements (`int a[10] = {1};`), all remaining elements are zero-initialized.
- **Obsolete K&R feature:** `register` (Ch. 4.7) is ignored for optimization by modern compilers and only prevents taking `&var`; omit it in new code.

### 4. Preprocessor & Macro Discipline (Ch. 4.11, App. A12)
- Macro substitution operates on **tokens** (never inside string literals or substrings of identifiers) before the compiler parses C syntax.
- **Parenthesize every parameter and the entire expansion** for expression macros:
  - Wrong: `#define SQUARE(x) x * x` -> `SQUARE(a + 1)` expands to `a + 1 * a + 1`.
  - Right: `#define SQUARE(x) ((x) * (x))`.
- **Double-evaluation hazard:** Macros that reference a parameter more than once (`#define MAX(a, b) ((a) > (b) ? (a) : (b))`) break when called with side effects like `MAX(i++, j++)`. Prefer `static inline` functions (C99+) whenever type-genericity isn't required.
- **Multi-statement macros:** Wrap statement macros in `do { ... } while (0)` (no trailing semicolon) so they behave like a single statement inside unbraced `if`/`else`:
  ```c
  #define SWAP(type, a, b) do { type _tmp = (a); (a) = (b); (b) = _tmp; } while (0)
  ```
- **Stringification (`#`) & Token Pasting (`##`):** `#param` turns an argument into a string literal (useful for debug logging `dprint(expr)`); `a ## b` concatenates tokens during expansion.
- **Conditional compilation:** Prefer `#if defined(FOO)` / `#if FEATURE_ENABLED` over bare `#ifdef` when combining flags or distinguishing `-DFOO=0` from `-DFOO=1`. Preprocessor `#if` expressions cannot use `sizeof`, casts, or `enum` constants.
- Use `#undef name` to suppress a macro (e.g., to call or define an underlying function of the same name).

## Verification Workflow

Test multi-file compilation and linkage explicitly (separating compile and link phases to verify `.h`/`.c` boundaries):

```sh
cc -std=c11 -Wall -Wextra -Wpedantic -Wmissing-prototypes -Wstrict-prototypes -c main.c getop.c stack.c getch.c
cc main.o getop.o stack.o getch.o -o calc
```

Check symbol visibility on compiled object files to verify internal helpers are truly `static` (lowercase `t`/`b`/`d` = local, uppercase `T`/`B`/`D` = exported):

```sh
nm -g stack.o
```

## References
- [Scope, Linkage, Storage Duration & Preprocessor Reference](./references/scope-linkage-and-macros.md) — Complete linkage matrix, K&R multi-file calculator blueprint, and macro expansion details.
- [K&R2 Chapter 4 Curated Exercises](./references/exercises.md) — Modular RPN calculator extensions, pushback design, recursion, and macros.
