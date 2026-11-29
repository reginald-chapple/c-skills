---
name: c-types-and-expressions
description: >-
  Guides writing, debugging, and learning core C data types, integer promotions,
  usual arithmetic conversions, bitwise manipulation, operator precedence, order
  of evaluation, and control flow based on K&R2 Chapters 1-3 and Appendix A.
  Use when reasoning about signed/unsigned bugs, bit operations, implicit casts,
  precedence traps, undefined evaluation order, or practicing foundational C.
---

# C Types, Expressions, and Control Flow (K&R2 Ch. 1–3)

Core language semantics from Kernighan & Ritchie (*The C Programming Language, 2nd Ed.*, Chapters 1–3, Appendix A2–A7 & A9) paired with modern C11/C17 safety notes.

## Quick Rules & Common Traps

### 1. Types, Sizes, and `char` Signedness (Ch. 2.2, 2.7)
- C guarantees only relative widths: `sizeof(char) == 1`, `short <= int <= long`, and minimum ranges (`short`/`int` >= 16-bit, `long` >= 32-bit). Never hardcode `int` as 32-bit or `long` as 64-bit.
- **Plain `char` signedness is implementation-defined.** Standard printing characters are guaranteed non-negative, but arbitrary byte data stored in `char` may sign-extend on one platform and zero-extend on another.
  - Use `unsigned char` for raw bytes and arguments to `<ctype.h>` functions (`isalpha`, `isdigit`, etc.).
  - Store `getchar()` results in `int`—never `char`—because `EOF` must be distinct from every valid `unsigned char` value (Ch. 1.5.1).
- **Modern C note:** Prefer `<stdint.h>` fixed-width types (`uint8_t`, `int32_t`, `size_t`, `ptrdiff_t`) when exact widths or object sizes matter, and `<stdbool.h>` for booleans.

### 2. Usual Arithmetic Conversions & Signed/Unsigned Pitfalls (Ch. 2.7, App. A6)
- Binary arithmetic operators promote the narrower operand to match the wider one; `char` and `short` always undergo **integer promotion** to `int` (or `unsigned int`) before arithmetic.
- **Signed + unsigned hazard:** Comparing or mixing signed and unsigned operands of the same rank converts the signed value to unsigned (e.g., `-1L < 1UL` is `false`, and `int d = -1; d <= sizeof(a)/sizeof(a[0]) - 2` evaluates `false` because `sizeof` returns unsigned `size_t`). Reserve unsigned types for bitmasks, raw bytes, and sizes.
- **Lexer & `const` gotchas (*Expert C* Ch. 1–2):** `const` in C means *read-only*, not a compile-time constant expression (`enum` or `#define` is needed for `case` labels); maximal-munch tokenizes `x/*p` as a `/*` comment (`x / *p`), and missing a comma in `{"-a" "-b"}` silently concatenates `"-ab"`.
- **Narrowing truncation:** Assigning a wider integer to a narrower type drops high-order bits; `float`/`double` to integer truncates toward zero.
- Always declare function prototypes in scope so arguments convert cleanly rather than falling back to default argument promotions.
- See [precedence-and-conversions.md](./references/precedence-and-conversions.md) for the full promotion ladder and conversion rules.

### 3. Bitwise Operators & Precedence Traps (Ch. 2.9, 2.12)
- Bitwise `&`, `|`, `^`, `~`, `<<`, `>>` apply only to integral operands.
- **Always use unsigned types for bit masks and right shifts.** Right-shifting a negative signed integer is implementation-defined (arithmetic vs. logical shift), and shifting into or past the sign bit or by `>=` bit-width is undefined behavior.
- **Famous precedence trap:** Relational/equality operators (`==`, `!=`, `<`, `>`) bind **tighter** than bitwise `&`, `^`, `|`.
  - Wrong: `if (flags & MASK == 0)` (parses as `flags & (MASK == 0)`).
  - Right: `if ((flags & MASK) == 0)`.
- **Precedence trap with assignment:** `!=` binds tighter than `=`, so always parenthesize assignment inside tests: `while ((c = getchar()) != EOF)`.

### 4. Evaluation Order & Side Effects (Ch. 2.12, App. A7)
- C does **not** specify the evaluation order of most subexpressions or function arguments—only `&&`, `||`, `?:`, and the comma operator `,` guarantee left-to-right evaluation with a sequence point.
- **Undefined behavior:** Never modify a variable and read/modify it again without an intervening sequence point:
  - Bad: `a[i] = i++;` or `printf("%d %d\n", ++n, power(2, n));`
  - Good: split side effects across separate statements.

### 5. Control Flow Idioms (Ch. 3)
- **`switch` fall-through:** Every `case` falls through unless terminated by `break`, `return`, or `goto`. Always add an explicit `/* fall through */` comment when fall-through is intentional, and include a `default:` branch for defensive handling.
- **`for` vs `while`:** Use `for` when init/test/step belong together; reserve the comma operator `,` inside `for` headers for tightly coupled indices (e.g., `for (i = 0, j = len - 1; i < j; i++, j--)`).
- **Legitimate `goto`:** K&R endorses `goto` specifically for breaking out of deeply nested loops or jumping to a single shared cleanup/error exit label within a function.

## Verification Workflow

Compile and test snippets or exercises with strict warnings and undefined-behavior checks:

```sh
cc -std=c11 -Wall -Wextra -Wpedantic -Wconversion -fsanitize=address,undefined -g file.c -o out && ./out
```

Key flags for this domain:
- `-Wconversion` / `-Wsign-conversion`: catches implicit narrowing and signed/unsigned traps.
- `-Wparentheses`: flags unparenthesized bitwise-vs-equality and assignment-in-condition bugs.
- `-fsanitize=undefined` (UBSan): catches signed integer overflow, invalid shifts, and evaluation bugs at runtime.

## References
- [Operator Precedence, Conversions & Bitwise Idioms](./references/precedence-and-conversions.md) — Complete K&R2 Ch. 2.12 table, conversion ladder, and bit-twiddling recipes.
- [K&R2 Chapters 1–3 Deep-Dive Exercises](./references/exercises.md) — Curated classic drills with edge cases to test.
