# K&R2 Chapter 4 Curated Deep-Dive Exercises

## Functions & Parsing
- **Ex. 4-1 (`strrindex(s, t)`):** Return the index of the *rightmost* occurrence of `t` in `s`, or `-1` if absent.
- **Ex. 4-2 (`atof` scientific notation):** Extend `atof` to parse optional exponents like `123.45e-6` or `1.5E+3`.

## Modular Architecture (Reverse Polish Calculator)
- **Ex. 4-3 – 4-6 (Calculator extensions):** Split the RPN calculator across `calc.h`, `main.c`, `getop.c`, `stack.c`, and `getch.c`, then add `%` + negative numbers (4-3), stack ops `peek`/`dup`/`swap`/`clear` (4-4), `<math.h>` ops `sin`/`exp`/`pow` (4-5), and 26 single-letter variables + last-printed value (4-6). *Focus:* keeping module boundaries clean with `static` state.
- **Ex. 4-7 (`ungets(s)`):** Push back an entire string onto input. *Design question:* Should `ungets` touch `buf`/`bufp` directly, or stay decoupled by calling `ungetch`? (Calling `ungetch` preserves information hiding.)
- **Ex. 4-9 (Pushback `EOF`):** Why does storing `buf` as `char[]` mishandle `ungetch(EOF)`? Fix it using `int buf[]` so `EOF` round-trips cleanly.
- **Ex. 4-11 (`static` in `getop`):** Replace `ungetch` in `getop` with an internal `static int` pushback variable. *Discussion:* Compare simplicity vs. reentrancy/testability.

## Recursion & Preprocessor
- **Ex. 4-12 (Recursive `itoa`):** Convert an integer to a string recursively without leaking a `static` index bug across repeated calls (pass an index pointer or return the next write position).
- **Ex. 4-13 (Recursive `reverse(s)`):** Reverse a string in place recursively using a helper `reverse_range(char s[], size_t left, size_t right)`.
- **Ex. 4-14 (`swap(t, x, y)` macro):** Implement a block-structured swap macro using `do { ... } while (0)` and test it inside an unbraced `if`/`else` statement.
