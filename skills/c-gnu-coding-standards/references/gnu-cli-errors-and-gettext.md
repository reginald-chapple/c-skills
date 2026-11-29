# GNU CLI (`getopt_long`), Error Formatting, and `gettext` (GNU §4.4, §4.8, §5.8)

## 1. Standards-Compliant `getopt_long` Skeleton (`--help` & `--version`)

GNU CLI invariants (§4.8):
- `--help` and `--version` write to **`stdout`**, ignore all other options, and return `EXIT_SUCCESS` (`0`)—unless writing to `stdout` itself fails!
- `--version` line 1 uses the **canonical** program/package name (never `argv[0]`), with the version number after the final space so scripts can parse it easily.
- Check `ferror (stdout)` / `fclose (stdout)` before exiting so redirected full-disk errors (`ENOSPC`) aren't silently swallowed!

```c
#include <errno.h>
#include <getopt.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

#define PROGRAM_NAME "myfilter"
#define PACKAGE_NAME "GNU mypkg"
#define VERSION_STR  "1.0.0"

/* Meaning-named option flags (GNU §5.4), NOT option-letter names.  */
static int ignore_case_flag = 0;

static const struct option long_options[] =
{
  { "ignore-case", no_argument,       NULL, 'i' },
  { "output",      required_argument, NULL, 'o' },
  { "help",        no_argument,       NULL, 'h' },
  { "version",     no_argument,       NULL, 'v' },
  { NULL,          0,                 NULL, 0   }
};

static void
print_version (void)
{
  printf ("%s (%s) %s\n", PROGRAM_NAME, PACKAGE_NAME, VERSION_STR);
  printf ("Copyright (C) 2026 Free Software Foundation, Inc.\n");
  printf ("License GPLv3+: GNU GPL version 3 or later <https://gnu.org/licenses/gpl.html>.\n");
  printf ("This is free software: you are free to change and redistribute it.\n");
  printf ("There is NO WARRANTY, to the extent permitted by law.\n");
}

static void
print_help (void)
{
  printf ("Usage: %s [OPTION]... [FILE]...\n", PROGRAM_NAME);
  printf ("Filter input lines to standard output.\n\n");
  printf ("  -i, --ignore-case      ignore case distinctions in patterns\n");
  printf ("  -o, --output=FILE      write output to FILE instead of stdout\n");
  printf ("  -h, --help             display this help and exit\n");
  printf ("  -v, --version          output version information and exit\n\n");
  printf ("Report bugs to: <bug-mypkg@gnu.org>\n");
  printf ("%s home page: <https://www.gnu.org/software/mypkg/>\n", PACKAGE_NAME);
  printf ("General help using GNU software: <https://www.gnu.org/gethelp/>\n");
}

int
parse_cli (int argc, char *const argv[], const char **out_path)
{
  int optc;
  while ((optc = getopt_long (argc, argv, "io:hv", long_options, NULL)) != -1)
    {
      switch (optc)
        {
        case 'i':
          ignore_case_flag = 1;
          break;
        case 'o':
          *out_path = optarg;
          break;
        case 'h':
          print_help ();
          exit (EXIT_SUCCESS);
        case 'v':
          print_version ();
          exit (EXIT_SUCCESS);
        default:
          fprintf (stderr, "Try '%s --help' for more information.\n", PROGRAM_NAME);
          exit (EXIT_FAILURE);
        }
    }
  return optind;
}
```

---

## 2. GNU Standard Error Message Formats (GNU §4.4)

Never start the diagnostic `message` with a capital letter (unless it is a proper noun/acronym) and **do not end it with a period**:

| Context | Exact Format | Example |
| :--- | :--- | :--- |
| Compiler / linter (line only) | `sourcefile:lineno: message` | `parse.c:42: undeclared identifier 'tok'` |
| Compiler / linter (with col) | `sourcefile:lineno:column: message` | `parse.c:42:15: expected ';' before '}'` |
| Span / range location | `file:l1.c1-l2.c2: message` | `cfg.ini:10.5-10.12: invalid port range` |
| Non-interactive CLI syscall | `prog: file: strerror` | `myfilter: data.txt: Permission denied` |
| Interactive / subcommand tool | `prog:subcmd: message` | `dbctl:import: premature end of input` |

*Quote characters (§5.10):* In the C/POSIX locale (ASCII), quote strings with straight single quotes `'like this'` (never asymmetric ASCII `` `foo' `` from 1980s fonts); in UTF-8 locales via `gettext`, curly quotes `‘like this’` may be localized.

---

## 3. Internationalization with GNU `gettext` (GNU §5.8)

```c
/* Typical convenience macro when <libintl.h> is enabled: */
#if ENABLE_NLS
# include <libintl.h>
# define _(msgid) gettext (msgid)
#else
# define _(msgid) (msgid)
#endif
```

- **Translate whole sentences, never fragments:**
  - **Wrong:** `printf (_("%s is full\n"), is_disk ? _("disk") : _("memory"));` (fails in languages with gender/case inflection).
  - **Right:**
    ```c
    if (is_disk)
      printf (_("The disk is full\n"));
    else
      printf (_("Memory is exhausted\n"));
    ```
- **Use `ngettext` for plurals:** Languages have 1, 2, 3, or 6 plural forms—use `ngettext ("Found %lu match\n", "Found %lu matches\n", count)`.
