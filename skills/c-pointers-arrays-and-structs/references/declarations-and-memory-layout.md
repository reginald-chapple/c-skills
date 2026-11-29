# Complex Declarations, Pointer-Array Semantics & Memory Layout (K&R2 Ch. 5–6)

## Decoding Complicated Declarations (K&R2 §5.12, p. 122)

C declarations mirror expression syntax—postfix operators (`[]`, `()`) have **higher precedence** than prefix `*`.

### Simplified Declarator Grammar (K&R `dcl`)
```text
dcl:        optional *'s  direct-dcl
direct-dcl: name
          | ( dcl )
          | direct-dcl()
          | direct-dcl[ optional size ]
```

### Worked Examples from K&R2 p. 122

| Declaration | Reading (inside-out, right-then-left) |
| :--- | :--- |
| `char **argv` | `argv`: pointer to pointer to `char` |
| `int (*daytab)[13]` | `daytab`: pointer to array[13] of `int` |
| `int *daytab[13]` | `daytab`: array[13] of pointer to `int` |
| `void *comp(void)` | `comp`: function returning pointer to `void` |
| `void (*comp)(void)` | `comp`: pointer to function returning `void` |
| `char (*(*x())[])()` | `x`: function returning pointer to array[] of pointer to function returning `char` |
| `char (*(*x[3])())[5]` | `x`: array[3] of pointer to function returning pointer to array[5] of `char` |

### Simplifying with `typedef` & Why `typedef` != `#define` (K&R2 §6.7, Expert C Ch. 3, p. 75)
Instead of writing raw nested declarators:
```c
typedef int (*CompareFn)(const void *, const void *);
typedef void (*SignalHandler)(int);

SignalHandler register_handler(int sig, SignalHandler handler);
```
**Two subtle ways `typedef` differs from `#define`:**
1. `#define` allows extra type specifiers (`#define INT int` -> `unsigned INT x;` works); `typedef` is an encapsulated type (`typedef int Int;` -> `unsigned Int x;` is illegal).
2. `typedef` applies to **every** declarator on a line (`typedef char *CharPtr; CharPtr a, b;` makes both pointers), whereas `#define CHAR_PTR char *` expands `CHAR_PTR a, b;` to `char *a, b;` (`b` is just a `char`!).

### The Full `cdecl` Precedence Ring (with `const` / `volatile`, Expert C Ch. 3, p. 70)
To decode something like `char * const *(*next)(void);`:
1. Start at the identifier (`next`).
2. Look right: if `[size]`, say *"array of"*; if `(params)`, say *"function returning"*. Stop at `)`.
3. Look left: resolve `*` (*"pointer to"*), `const` (*"read-only"*), or `volatile` (*"volatile"*). Stop at `(`.
4. Step out of `( ... )` and repeat steps 2–3 until only the leftmost base type (`char`) remains.
   - Result: `next` is a *pointer to a function `(void)` returning a pointer to a `const` pointer to `char`*.

### C's 4 Separate Identifier Namespaces (Expert C Ch. 3, p. 75)
1. `goto` statement labels
2. `struct`, `union`, and `enum` **tags** (all three share *one* tag namespace)
3. Member names (each `struct`/`union` has its own independent member namespace)
4. Ordinary identifiers (variables, functions, `typedef` names, `enum` constants)

---

## Pointer vs. Array Comparison & The Catastrophic `extern` Mismatch

| Aspect | `char a[] = "abc";` | `const char *p = "abc";` |
| :--- | :--- | :--- |
| Storage | 4-byte mutable array on stack/static storage | Pointer variable + read-only string literal |
| `sizeof(...)` | `4` (includes `'\0'`) | `sizeof(char *)` (typically 8 on 64-bit) |
| Reassignable? | No (`a = other;` is a compile error) | Yes (`p = other;` is valid) |
| Mutating elements | Legal (`a[0] = 'A';`) | **Undefined behavior** (write to literal) |
| As function param | Decays to `char *` | Already `const char *` |

### The Cross-File `extern char *a` vs. `char a[]` Crash (Expert C Ch. 4, pp. 89–92)
**Defining an array in one `.c` file and declaring it as a pointer in another is NOT interchangeable—it crashes immediately:**
```c
/* file1.c: defines an array of characters at symbol address ` mango ` */
char mango[100] = "hello";

/* file2.c: WRONG! Declares `mango` as a pointer instead of `extern char mango[];` */
extern char *mango;
char c = mango[0]; /* CRASH (SIGSEGV / SIGBUS)! */
```
**Why it crashes at the machine level:**
- Array subscript `a[i]` (when declared `char a[]`): compiler takes the symbol's **address** `addr(a)`, adds `i`, and reads the byte there (`'h'`).
- Pointer subscript `p[i]` (when declared `char *p`): compiler loads the **pointer value stored at `addr(p)`**—which reinterprets the ASCII bytes `"hell..."` (`0x6c6c6568...`) as a memory address—adds `i`, and dereferences that bogus address!
- **Rule:** Match external declarations identically via a shared `.h` file (`extern char mango[];`).

### Exact Parameter Decay Table (Expert C Ch. 10, p. 227)
Only the **outermost** array dimension of a function parameter decays to a pointer:

| Argument Passed | Rewritten Parameter Type | Notes |
| :--- | :--- | :--- |
| `char a[9]` | `char *a` | 1D array -> pointer to element |
| `char a[2][3]` | `char (*a)[3]` | Array of arrays -> pointer to array[3] (**NOT** `char **`) |
| `char *a[4]` | `char **a` | Array of pointers -> pointer to pointer |
| `char **a` | `char **a` | Pointer unchanged |

*Why `char **` cannot accept `char a[2][3]`:* `a[r][c]` on `char (*a)[3]` computes `*(base + r*3 + c)` with zero intermediate pointers, whereas `char **` expects an array of row pointers in memory. For runtime-sized 2D matrices in C99+, pass dimensions before the VLA parameter (`void f(size_t rows, size_t cols, double m[rows][cols])`) or index a flat 1D buffer (`m[r * cols + c]`).

---

## Command-Line Argument Parsing Idiom (K&R2 §5.10)

Standard K&R flag parser handling bundled single-letter flags (e.g., `find -xn pattern`):

```c
int except = 0, number = 0;

while (--argc > 0 && (*++argv)[0] == '-') {
    int c;
    while ((c = *++argv[0]) != '\0') {
        switch (c) {
        case 'x': except = 1; break;
        case 'n': number = 1; break;
        default:
            fprintf(stderr, "find: illegal option %c\n", c);
            return 1;
        }
    }
}
/* Remaining positional args start at *argv, count is argc */
```
Note operator precedence: `(*++argv)[0]` advances `argv` first, then reads its first char; `*++argv[0]` advances the string pointer `argv[0]` (because `[]` binds tighter than prefix `*` and `++`).

---

## Struct Alignment, Unions & Bit-Fields (K&R2 §6.3, §6.8–6.9)

### Struct Padding & `sizeof`
```c
/* Poor layout: padding inserted after a and c -> typically 24 bytes on 64-bit */
struct loose {
    char a;
    double b;
    char c;
};

/* Compact layout: fields ordered by decreasing alignment -> typically 16 bytes */
struct tight {
    double b;
    char a;
    char c;
};
```
Always inspect offsets with `offsetof(struct tight, c)` from `<stddef.h>`, and compute static array element counts with:
```c
#define ARRAY_LEN(arr) (sizeof(arr) / sizeof((arr)[0]))
```

### Tagged Union Pattern (Ch. 6.8)
```c
enum val_type { VAL_INT, VAL_DOUBLE, VAL_STR };

struct sym_value {
    enum val_type type;
    union {
        int ival;
        double fval;
        char *sval;
    } u;
};
```
Only read the union member that matches `type` (the member most recently written).

### Bit-Field Portability Checklist (Ch. 6.9)
- Always declare bit-fields as `unsigned int` (or `_Bool` in C99+)—plain `int` bit-fields have implementation-defined signedness.
- You **cannot** take the address (`&`) of a bit-field, nor form arrays of bit-fields.
- Layout direction (left-to-right vs right-to-left) and padding across word boundaries are implementation-defined: never serialize a bit-field struct directly to disk or network sockets.
