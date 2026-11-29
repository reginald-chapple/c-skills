# Naming, Formatting, and Documentation Reference (CMU/NetBSD + NASA SEL-94-003)

## Naming Conventions Summary

| Element | Recommended Style | Example | Source / Rationale |
| :--- | :--- | :--- | :--- |
| Local variables | `lower_snake_case` | `retry_cnt`, `timeout_msecs` | CMU §1, NASA §2.4.3 — include units (`_msecs`, `_bytes`, `_lbs`) |
| Standard short loop/temp names | `i, j, k` (indices), `n` (counts), `c` (chars), `p, q` (ptrs), `s` (strings) | `for (size_t i = 0; i < n; i++)` | NASA §2.4.1 — universally recognized idioms |
| File-private / global vars | Prefix unavoidable globals with `g_`; prefer file-scope `static` | `static int s_init;`, `Logger g_log;` | CMU §1 — makes non-local scope immediately visible |
| Functions | Verb phrases in `lower_snake_case` (or `PascalCase` if matching a NASA-style codebase) | `check_for_errors()`, `is_hit_retry_limit()` | CMU §1, NASA §5.1 — pick one convention per repo and stay consistent |
| Structs & fields | Noun `struct` name; optional member prefix; fields ordered by alignment | `struct softc { uint64_t sc_id; int sc_fd; uint8_t sc_flags; };` | CMU §1 (NetBSD `style(9)`) |
| Macros & constants | `UPPER_SNAKE_CASE` with package prefix to avoid collisions | `MYPKG_MAX_RETRIES` | CMU §1 & §5, NASA §2.4.3 |
| Enum labels | `UPPER_SNAKE_CASE`; first member = error/invalid sentinel (`0`) | `enum state { STATE_ERR = 0, STATE_OPEN, STATE_RUNNING };` | CMU §1 |
| Header guards | `UPPER_SNAKE_CASE`, **no leading or trailing underscores** | `MYPKG_BUFFER_H` (never `_BUFFER_H_`) | CMU §5 + ISO C reserved identifier rules |

### NASA Naming Pitfalls to Avoid (§2.4)
- **Shadowed ("hidden") variables:** Never declare a local variable with the same name as a global or outer-block variable.
- **Look-alike names:** Identifiers longer than 4 characters should differ by at least 2 characters (`sys_tst` vs `sys_s_tst`, not `systst` vs `sysstst`).
- **Misleading abbreviations:** Avoid abbreviations that spell unrelated English words (`in_char`, not `inch`).

---

## Formatting & Control-Flow Templates

### Bracing, `if`/`else if`, and `switch`
```c
if (rc == ERR_TIMEOUT) {
    handle_timeout();
} else if (rc == ERR_IO) {
    handle_io_error();
} else {
    /* Defensive catch-all for unhandled states */
    log_unexpected_status(rc);
}

switch (mode) {
case MODE_FAST:
    prepare_fast_path();
    /* fall through */
case MODE_STANDARD:
    {
        int local_step = compute_step();
        run_step(local_step);
    }
    break;
default:
    return ERR_INVALID_MODE;
}
```
*Note on Yoda conditions (`if (6 == err)` from CMU §2):* Useful when compiling without warnings, though modern `-Wparentheses` (included in `-Wall`) catches `if (err = 6)` automatically, allowing natural `if (err == 6)` readability.

### Multi-Level Cleanup with `goto` (CMU §2, NASA §7.4.1)
Reserve `goto` for single-direction cleanup/error teardown; place the label at column 1:
```c
int process_file(const char *path)
{
    int rc = -1;
    FILE *fp = NULL;
    char *buf = NULL;

    fp = fopen(path, "rb");
    if (fp == NULL) {
        goto cleanup;
    }
    buf = malloc(BUF_BYTES);
    if (buf == NULL) {
        goto cleanup;
    }

    /* main work */
    rc = 0;

cleanup:
    free(buf);
    if (fp != NULL) {
        fclose(fp);
    }
    return rc;
}
```

---

## Documentation & Commenting Style (CMU §3, NASA §2.3 & §5.1)

### API Declaration Header (Doxygen-Compatible, in `.h`)
```c
/**
 * @brief Parse a timeout specification into milliseconds.
 *
 * @param spec         Null-terminated input string (e.g., "250ms" or "2s").
 * @param out_msecs    Output pointer receiving the parsed duration in ms.
 * @return 0 on success, -1 if @p spec is malformed or overflows.
 */
int parse_timeout_msecs(const char *spec, uint32_t *out_msecs);
```

### Gotcha Tags (CMU §3)
Put the tag first with a single-line summary, author, and date so automated scans can triage stale workarounds:
```c
/* @todo (2026-11-29, rc) Replace linear scan with binary search if table > 64 entries. */
/* @bug  (2026-11-29, rc) Upstream firmware drops packets > 512 bytes; chunking here. */
```

### Modern C Notes on 1990s Style Advice
- **Do not** wrap `return` values in parentheses (`return val;`, not `return (val);` from older NASA examples).
- **Do not** cast the return value of `malloc()` in C (`char *p = malloc(n);`).
- **Do not** use `register` (CMU §5 / NASA §5.4)—modern compilers handle register allocation automatically.
- Use `clang-format` with a project `.clang-format` file for mechanical consistency, while still authoring intentional whitespace and paragraphing yourself.
