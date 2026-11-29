# K&R2 Chapters 1–3 Curated Deep-Dive Exercises

High-signal exercises selected from K&R2 Chapters 1–3 to build fluency with C's low-level character I/O, bitwise arithmetic, signed representation limits, and control flow.

## Chapter 1: Character Streams & State Machines
- **Ex. 1-16 (Arbitrary line length):** Revise `getline` / `main` to measure arbitrarily long input lines while storing as much text as fits in a fixed buffer. *Tests:* buffer bounds discipline and `EOF` vs `'\n'` handling.
- **Ex. 1-20 (`detab`) & Ex. 1-21 (`entab`):** Replace tabs with spaces to tab stops (`N` columns) and compress runs of blanks into the minimum tabs + spaces. *Tests:* column tracking modulo `N` and state transitions.
- **Ex. 1-23 (Strip C comments):** Remove all `/* ... */` comments from valid C source without mangling string literals (`"/* not a comment */"`), character constants (`'"'`), or escaped quotes (`\"`). *Tests:* finite-state machine design.
- **Ex. 1-24 (Rudimentary syntax checker):** Check balanced `()`, `[]`, `{}`, ignoring quotes, escape sequences, and comments.

## Chapter 2: Types, Conversions & Bit Twiddling
- **Ex. 2-3 (`htoi(s)`):** Convert a hexadecimal string (with optional `0x`/`0X` prefix) into an integer. *Edge cases:* invalid characters, uppercase/lowercase hex, overflow check.
- **Ex. 2-4 (`squeeze(s1, s2)`) & Ex. 2-5 (`any(s1, s2)`):** Delete any char in `s1` appearing in `s2`; return first index in `s1` matching any char in `s2` (equivalent to `strpbrk` index).
- **Ex. 2-6 (`setbits(x, p, n, y)`):** Return `x` with the `n` bits starting at bit position `p` replaced by the rightmost `n` bits of `y`.
- **Ex. 2-7 (`invert(x, p, n)`):** Flip the `n` bits of `x` starting at position `p`.
- **Ex. 2-8 (`rightrot(x, n)`):** Rotate unsigned `x` right by `n` bit positions. *Edge cases:* `n == 0`, `n >= word_bits` (`n %= width`, avoid shifting by `width`).
- **Ex. 2-9 (Fast `bitcount`):** Explain why `x &= (x - 1)` deletes the rightmost 1-bit in two's complement and implement `bitcount` using it.

## Chapter 3: Control Flow & Representation Edge Cases
- **Ex. 3-1 (One-test binary search):** Rewrite `binsearch` with only one comparison inside the `while` loop; benchmark against the two-test version.
- **Ex. 3-2 (`escape(s, t)` & `unescape(s, t)`):** Convert `\n`, `\t`, etc. to visible two-character escapes and back using `switch`.
- **Ex. 3-3 (`expand(s1, s2)`):** Expand shorthand ranges like `a-z`, `a-b-c`, `a-z0-9`, `-a-z` (preserving leading/trailing `-`). *Edge cases:* invalid reverse ranges (`z-a`), mismatched classes (`a-9`).
- **Ex. 3-4 (`itoa` for `INT_MIN`):** Fix K&R's `itoa` so it handles `INT_MIN` (`-(2^(w-1))`) without signed overflow on two's-complement hardware.
- **Ex. 3-5 (`itob(n, s, b)`):** Convert integer `n` into base `b` (`2 <= b <= 36`) string representation in `s`.
