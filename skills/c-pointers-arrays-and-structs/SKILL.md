---
name: c-pointers-arrays-and-structs
description: >-
  Guides deep C pointer mechanics, array-pointer equivalence and differences,
  pointer arithmetic, C strings, multi-dimensional arrays, argc/argv parsing,
  function pointers, reading complex C declarations, structs, self-referential
  data structures, typedef, unions, and bit-fields based on K&R2 Chapters 5-6
  and Appendix A5/A8. Use when writing or auditing pointer-heavy C code,
  decoding complex declarations, designing trees/hash tables, or debugging memory
  layout and alignment issues.
---

# C Pointers, Arrays, and Structures (K&R2 Ch. 5–6)

Deep memory, indirection, declaration, and composite-type semantics from K&R2 Chapters 5–6 and Appendix A5 & A8.

## Core Mental Models & Rules

### 1. Pointers vs. Arrays (Ch. 5.3–5.5, 5.9)
- In most expressions, an array name decays to a pointer to its first element (`&a[0]`), and `a[i]` is defined as `*(a + i)`.
- **Three places an array does NOT decay to a pointer:**
  1. `sizeof(a)` returns the total byte size of the array, whereas `sizeof(p)` returns the size of a pointer.
  2. `&a` has type `T (*)[N]` (pointer to the whole array), whereas `&p` has type `T **`.
  3. An array name is **not** a modifiable lvalue (`a++` is illegal); a pointer variable (`p++`) is.
- **String literal immutability (Ch. 5.5):**
  - `char amsg[] = "now is the time";` — mutable local array initialized with a copy of the string.
  - `const char *pmessage = "now is the time";` — pointer to a string literal (modifying `*pmessage` is undefined behavior; always qualify literal pointers with `const`).
- **Function parameter adjustment:** `void f(int a[])` is identical to `void f(int *a)`; pass length separately (`size_t n`). Only the *outermost* dimension decays (`int a[][13]` -> `int (*a)[13]`, never `int **`).
- **Cross-file `extern` crash (*Expert C* Ch. 4):** Defining `char a[100];` in `file1.c` and declaring `extern char *a;` in `file2.c` is **fatal UB** (reinterprets array bytes as a pointer address)—always match `extern char a[];` via a shared header.

### 2. Legal Pointer Arithmetic (Ch. 5.4, App. A7.7)
- Adding/subtracting an integer scales automatically by `sizeof(*p)`.
- **Valid operations only:**
  - Assignment of pointers of the same type (or to/from `void *` in C—no cast needed for `malloc` in C).
  - Adding/subtracting an integer within the same array, **plus at most one element past the end** (`&a[N]`) for comparison only—never dereference one-past-the-end.
  - Subtracting or ordering (`<`, `<=`, `>`, `>=`) two pointers **into the same array** (result of subtraction has signed type `ptrdiff_t`).
  - Comparing any pointer for equality/inequality with `NULL` (`0`).
- **Illegal / UB:** Adding two pointers, multiplying/shifting pointers, or ordering pointers into unrelated objects.

### 3. Multi-Dimensional Arrays & Pointer Arrays (Ch. 5.7–5.9)
- Passing a 2D array `int daytab[2][13]` requires specifying all inner dimensions: `void f(int (*daytab)[13])` or `void f(int daytab[][13])`.
- Know the difference between:
  - `int (*daytab)[13]` — pointer to an array of 13 `int`s (single contiguous 2D block).
  - `int *daytab[13]` — array of 13 pointers to `int` (ragged rows; each row can have a different length).

### 4. Function Pointers & Complex Declarations (Ch. 5.11–5.12)
- A function name decays to its address; call via `(*fp)(a, b)` or `fp(a, b)`.
- **Callback idiom (`qsort`):** Generic C algorithms accept `void *` data plus a comparator `int (*comp)(const void *, const void *)`.
- **Decoding any C declaration:** Start at the identifier, read right to `)` or end (`()` = function returning, `[]` = array of), then left (`*` = pointer to), working outward through parentheses.
- **Keep code readable:** Use `typedef` to break complex function-pointer or array-pointer declarations into named layers (Ch. 6.7).
- See [declarations-and-memory-layout.md](./references/declarations-and-memory-layout.md) for K&R's `dcl` grammar and worked examples.

### 5. Structures, Alignment, Unions & Bit-Fields (Ch. 6)
- **Pass large structs by pointer (`const struct rect *r`)** to avoid copying; access members with `r->pt1` (`(*r).pt1`).
- **Never compute struct size by summing member sizes:** Compilers insert padding bytes for alignment. Always use `sizeof(struct T)` (and order fields largest-to-smallest when compact layout matters).
- **Self-referential structs (Ch. 6.5):** A `struct tnode` cannot contain itself by value, only a pointer to itself (`struct tnode *left, *right;`).
- **Unions (Ch. 6.8):** Hold one member at a time in overlapping storage (sized & aligned for the largest member). Always pair a union with an explicit tag (`enum`) tracking the active member.
- **Bit-fields (Ch. 6.9):** Bit ordering (MSB-first vs LSB-first), word-boundary straddling, and signedness of plain `int` bit-fields are implementation-defined. Use `unsigned int` bit-fields only for internal space savings; use explicit shifts and masks for portable wire/hardware formats.

## Verification Workflow

Compile pointer/struct code with AddressSanitizer and UndefinedBehaviorSanitizer to catch out-of-bounds accesses, use-after-free, leaks, and misaligned pointers:

```sh
cc -std=c11 -Wall -Wextra -Wpedantic -fsanitize=address,undefined -g file.c -o out && ./out
```

Inspect struct size and padding directly with `-Wpadded` or `offsetof` from `<stddef.h>`.

## References
- [Complex Declarations, Pointer-Array Rules & Memory Layout](./references/declarations-and-memory-layout.md) — K&R `dcl` grammar, 2D vs pointer-array layout, alignment, unions, and bit-fields.
- [Canonical K&R Data Structures](./references/data-structures.md) — Binary search tree (`tnode`) and chained hash table (`nlist`/`install`/`lookup`) blueprints.
- [K&R2 Chapters 5–6 Curated Exercises](./references/exercises.md) — Pointer string libs, `tail`, generic `sort`, `dcl`/`undcl`, and hash table `undef`.
