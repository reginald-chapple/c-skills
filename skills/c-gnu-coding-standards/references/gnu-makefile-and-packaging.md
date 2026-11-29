# GNU `Makefile`, `DESTDIR`, and Standard Targets Blueprint (GNU §7.2)

## Required GNU Conventions Summary

1. **Always start with `SHELL = /bin/sh` and `.SUFFIXES:`** (followed only by suffixes you actually use) so user environment `SHELL` or built-in implicit rules don't break builds.
2. **Include `-g` in default `CFLAGS` (`-g -O2`):** Debug symbols do not slow down normal execution and make field crash reports actionable.
3. **Never strip binaries in `make install`:** Provide a separate `install-strip` target using `INSTALL_PROGRAM='$(INSTALL) -s'`.
4. **Support `DESTDIR` staged installs:** Prepend `$(DESTDIR)` to every installation path (`$(DESTDIR)$(bindir)`), never set `DESTDIR` inside the `Makefile`, and never bake `$(DESTDIR)` into compiled binary strings!
5. **Use `INSTALL` / `INSTALL_PROGRAM` / `INSTALL_DATA`** instead of raw `cp`/`mkdir`.
6. **Support out-of-tree builds (`srcdir` / `VPATH`)** so `mkdir build && cd build && ../configure && make` works cleanly.

---

## Reference GNU `Makefile` Template

```makefile
SHELL = /bin/sh
.SUFFIXES:
.SUFFIXES: .c .o

PACKAGE = myfilter
VERSION = 1.0.0

srcdir      = .
VPATH       = $(srcdir)

# Standard GNU command variables (overridable on command line)
CC              = cc
CPPFLAGS        = -I$(srcdir)/include
CFLAGS          = -g -O2 -Wall -Wextra
LDFLAGS         =
LDLIBS          =
INSTALL         = install
INSTALL_PROGRAM = $(INSTALL)
INSTALL_DATA    = $(INSTALL) -m 644

# Standard GNU installation directory variables (GNU §7.2.5)
prefix      = /usr/local
exec_prefix = $(prefix)
bindir      = $(exec_prefix)/bin
libdir      = $(exec_prefix)/lib
includedir  = $(prefix)/include
datarootdir = $(prefix)/share
datadir     = $(datarootdir)
mandir      = $(datarootdir)/man
man1dir     = $(mandir)/man1

OBJS = main.o filter.o

# Required standard user targets (GNU §7.2.6)
.PHONY: all install install-strip uninstall clean mostlyclean distclean maintainer-clean check

all: $(PACKAGE)

$(PACKAGE): $(OBJS)
	$(CC) $(CFLAGS) $(LDFLAGS) -o $@ $(OBJS) $(LDLIBS)

.c.o:
	$(CC) $(CPPFLAGS) $(CFLAGS) -c $< -o $@

install: all
	$(INSTALL) -d "$(DESTDIR)$(bindir)" "$(DESTDIR)$(man1dir)"
	$(INSTALL_PROGRAM) $(PACKAGE) "$(DESTDIR)$(bindir)/$(PACKAGE)"
	if test -f "$(srcdir)/doc/$(PACKAGE).1"; then \
	  $(INSTALL_DATA) "$(srcdir)/doc/$(PACKAGE).1" "$(DESTDIR)$(man1dir)/$(PACKAGE).1"; \
	fi

install-strip:
	$(MAKE) INSTALL_PROGRAM='$(INSTALL_PROGRAM) -s' install

uninstall:
	rm -f "$(DESTDIR)$(bindir)/$(PACKAGE)" "$(DESTDIR)$(man1dir)/$(PACKAGE).1"

check: all
	$(srcdir)/tests/run-tests.sh ./$(PACKAGE)

mostlyclean:
	rm -f $(OBJS)

clean: mostlyclean
	rm -f $(PACKAGE)

distclean: clean
	rm -f config.status config.log config.h Makefile

maintainer-clean: distclean
	@echo "This command is intended for maintainers to use; it"
	@echo "deletes files that may need special tools to rebuild."
```

---

## Standard Clean Target Hierarchy (GNU §7.2.6)

| Target | Deletes | Keeps |
| :--- | :--- | :--- |
| `mostlyclean` | Intermediate `.o` files | Final binaries, libraries, `configure` outputs |
| `clean` | Everything built by `make all` | `configure` outputs (`Makefile`, `config.h`), shipped generated docs/parsers |
| `distclean` | Everything built by `./configure` + `make` | Source tarball contents (leaves tree identical to unpacked release) |
| `maintainer-clean` | Almost everything reconstructible | `configure` script itself |
