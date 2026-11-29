# K&R2 Chapters 5–6 Curated Deep-Dive Exercises

## Chapter 5: Pointers, Arrays & Declarations
- **Ex. 5-1 & 5-2 (`getint` / `getfloat`):** Fix `getint` so a lone `+` or `-` not followed by a digit is pushed back onto input rather than treated as `0`; write `getfloat`.
- **Ex. 5-3 – 5-5 (Pointer string library):** Write pointer-based `strcat(s, t)`, `strend(s, t)` (returns `1` if `t` occurs at the end of `s`), and bounded `strncpy`, `strncat`, `strncmp`.
- **Ex. 5-8 & 5-9 (`day_of_year` / `month_day`):** Add bounds validation and rewrite the 2D array lookup using pointer arithmetic instead of indexing.
- **Ex. 5-10 (`expr` CLI RPN evaluator):** Evaluate a reverse-Polish expression passed directly via `argc`/`argv` (e.g., `expr 2 3 4 + '*'`).
- **Ex. 5-13 (`tail -n`):** Print the last `n` lines of stdin (default `10`) using a ring buffer of line pointers without wasting memory on discarded lines.
- **Ex. 5-14 – 5-16 (Generic `sort` with function pointers):** Extend K&R's line sorter with `-r` (reverse), `-f` (case-fold), and `-d` (directory order), combining flags cleanly through comparator selection.
- **Ex. 5-18 – 5-20 (`dcl` / `undcl`):** Add error recovery to `dcl`, eliminate redundant parentheses in `undcl`, and extend `dcl` to support function parameter types and `const`.

## Chapter 6: Structures, Trees & Hash Tables
- **Ex. 6-1 (Robust `getword`):** Upgrade `getword` to handle underscores, string constants, comments, and preprocessor lines accurately.
- **Ex. 6-3 (Cross-referencer):** Build a BST mapping each distinct word to a linked list of line numbers where it occurs, ignoring common noise words.
- **Ex. 6-4 (Frequency-sorted word list):** Collect distinct words in a tree, then sort them in descending frequency order using `qsort`.
- **Ex. 6-5 (`undef(name)`):** Implement deletion from K&R's chained hash table (`hashtab`), properly unlinking head and middle nodes and freeing `name`, `defn`, and the `nlist` node without leaks.
- **Ex. 6-6 (Mini `#define` preprocessor):** Combine `getword`, `lookup`, and `install` into a simple object-like `#define` macro expander for C input.
