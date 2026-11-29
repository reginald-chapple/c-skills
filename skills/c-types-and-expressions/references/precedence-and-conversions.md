# Operator Precedence, Type Conversions, and Bitwise Idioms (K&R2 Ch. 2 & App. A6–A7)

## Operator Precedence and Associativity (K&R2 Table 2-1, p. 53)

Operators on the same row have equal precedence; rows are ordered from **highest** to **lowest** precedence.

| Level | Operators | Category | Associativity |
| :---: | :--- | :--- | :--- |
| 1 | `()` `[]` `->` `.` | Postfix (call, subscript, member) | Left to right |
| 2 | `!` `~` `++` `--` `+` `-` `*` `&` `(type)` `sizeof` | Unary (prefix/deref/addr/cast/size) | Right to left |
| 3 | `*` `/` `%` | Multiplicative | Left to right |
| 4 | `+` `-` | Additive | Left to right |
| 5 | `<<` `>>` | Bitwise shift | Left to right |
| 6 | `<` `<=` `>` `>=` | Relational | Left to right |
| 7 | `==` `!=` | Equality | Left to right |
| 8 | `&` | Bitwise AND | Left to right |
| 9 | `^` | Bitwise XOR | Left to right |
| 10 | `\|` | Bitwise OR | Left to right |
| 11 | `&&` | Logical AND (short-circuit) | Left to right |
| 12 | `\|\|` | Logical OR (short-circuit) | Left to right |
| 13 | `?:` | Conditional ternary | Right to left |
| 14 | `=` `+=` `-=` `*=` `/=` `%=` `&=` `^=` `\|=` `<<=` `>>=` | Assignment | Right to left |
| 15 | `,` | Comma (sequence point) | Left to right |

### High-Risk Precedence Traps
- **Bitwise vs. equality/relational:** `==` (7) > `&` (8) > `^` (9) > `|` (10). Always parenthesize: `(x & MASK) != 0`.
- **Unary `*` vs. postfix `++`:** `*p++` increments `p` (returns `*p` before increment); `(*p)++` increments the pointee.
- **Assignment vs. comparison:** `!=` (7) > `=` (14). Always write `(c = getchar()) != EOF`.
- **Shift vs. addition:** `+` (4) > `<<` (5). Write `(x << 1) + 1`, not `x << 1 + 1` (which shifts by `2`).

---

## Usual Arithmetic Conversions (K&R2 §2.7, App. A6.5)

Given a binary arithmetic operator on two operands:

1. If either operand is `long double`, convert the other to `long double`.
2. Else if either is `double`, convert the other to `double`.
3. Else if either is `float`, convert the other to `float`.
4. Otherwise perform **integral promotions** on both operands (`char`, `short`, and bit-fields promote to `int` if `int` can represent all values of the original type, else `unsigned int`).
5. Then, for promoted integer operands:
   - If either is `unsigned long`, convert the other to `unsigned long`.
   - Else if one is `long` and the other is `unsigned int`:
     - If `long` can represent all values of `unsigned int`, convert `unsigned int` to `long`.
     - Otherwise convert both to `unsigned long`.
   - Else if either is `long`, convert the other to `long`.
   - Else if either is `unsigned int`, convert the other to `unsigned int`.
   - Else both are `int`.

*(In C99+, `long long` and `unsigned long long` sit above `long` following the same rank/representation rule.)*

### Classic Signed/Unsigned Bugs
- **Implicit wrap in comparisons (`sizeof` / `TOTAL_ELEMENTS` bug — Expert C Ch. 1, p. 30):**
  ```c
  int array[] = { 23, 34, 12, 17, 204, 99, 16 };
  #define TOTAL_ELEMENTS (sizeof(array) / sizeof(array[0]))

  int d = -1;
  /* BUG: sizeof has unsigned type size_t, so d (-1) converts to SIZE_MAX -> false! */
  if (d <= TOTAL_ELEMENTS - 2) { ... }

  /* FIX: avoid unsigned for quantities that aren't bitmasks, or cast explicitly */
  if (d <= (ptrdiff_t)TOTAL_ELEMENTS - 2) { ... }
  ```
  *Van der Linden's heuristic:* Don't declare general numeric variables `unsigned` merely because they shouldn't go negative (like `age`)—reserve unsigned types for bitmasks, raw bytes, modular math, and `size_t` object sizes.
- **Reverse unsigned loop wraparound:**
  ```c
  /* BUG: i is unsigned, so i >= 0 is always true; wraps after 0 */
  for (size_t i = n - 1; i >= 0; i--) { ... }

  /* SAFE: test before decrement */
  for (size_t i = n; i-- > 0; ) { ... }
  ```
- **Negating `INT_MIN` (K&R2 Ex. 3-4):** On two's-complement machines, `-INT_MIN` overflows signed `int` (UB). Convert to an unsigned type (`unsigned int u = (n < 0) ? 0u - (unsigned int)n : (unsigned int)n;`) before extracting digits.

---

## Lexer & Language "Gotchas" (Expert C Ch. 1–2)

- **`const` means read-only, NOT constant expression (Ch. 1, p. 27):** In C (unlike C++), `const int limit = 10;` is a read-only variable, not an integer constant expression—so `case limit:` in a `switch` or file-scope `int a[limit];` is illegal. Use `enum { LIMIT = 10 };` or `#define` when a compile-time constant expression is required.
- **Maximal Munch Tokenization Rule (Ch. 2, p. 51):** The C lexer greedily consumes the longest valid token at each character:
  - `y = x/*p;` starts a `/*` comment instead of dividing `x` by `*p`! Always write `y = x / *p;`.
  - `a+++b` tokenizes as `a++ + b`; `a+++++b` is a syntax error (`(a++)++ + b` — `a++` is not an lvalue).
- **Silent String Concatenation on Missing Comma (Ch. 2, p. 38):** Adjacent string literals merge automatically, so omitting a comma in an initializer table compiles silently with one fewer element:
  ```c
  const char *flags[] = {
      "-v",
      "-d"   /* <-- missing comma merges "-d" and "-f" into "-df"! */
      "-f",
  };
  ```

---

## K&R Bitwise Idioms (Ch. 2.9)

Assume unsigned operands (`unsigned int x`) to avoid sign-extension and signed-shift UB:

| Operation | Idiom | Notes |
| :--- | :--- | :--- |
| Extract `n` bits starting at bit `p` (bit 0 = LSB) | `(x >> (p + 1 - n)) & ~(~0u << n)` | K&R `getbits(x, p, n)` (§2.9); guard `n == width` to avoid shift UB |
| Mask lowest `n` bits | `~(~0u << n)` or `(1u << n) - 1u` | Valid for `0 <= n < width`; for `n == width`, use `~0u` |
| Set bits in mask | `x \|= mask` | Turns mask bits ON |
| Clear bits in mask | `x &= ~mask` | Turns mask bits OFF (portable across word widths because `~` complements full width) |
| Toggle bits in mask | `x ^= mask` | Flips mask bits |
| Clear rightmost 1-bit | `x &= (x - 1u)` | K&R Ex. 2-9 (Kernighan's `bitcount` algorithm: loops once per set bit) |
| Test power of two (`x > 0`) | `(x != 0u) && ((x & (x - 1u)) == 0u)` | Direct corollary of `x &= (x - 1u)` |
| Clear low 6 bits (word-size independent) | `x &= ~077u` | Prefer `~077u` over `0177700` (K&R §2.9) |
