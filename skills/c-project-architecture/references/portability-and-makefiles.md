# Portability Isolation and Multi-Target Makefiles (NASA SEL-94-003 Ch. 3.6, 8 & 9)

## 1. Isolating Platform-Dependent Code (NASA §8.1)

Keep core business logic 100% portable ISO C and push OS/hardware dependencies behind a thin interface:

```text
project/
├── README.md               # Architecture, build flags (-D...), platform files
├── Makefile
├── include/
│   ├── app.h               # Portable domain interface
│   └── hal_timer.h         # Abstract platform interface (e.g., uint64_t hal_now_msecs(void);)
├── src/
│   ├── main.c              # Entry point only
│   ├── app.c               # Portable core logic (never #includes <unistd.h> or GPIO regs)
│   └── platform/
│       ├── hal_timer_posix.c   # macOS / Linux implementation (clock_gettime)
│       └── hal_timer_rpi.c     # Embedded / bare-metal timer implementation
└── tests/
    └── test_app.c          # Links app.c with a deterministic mock timer
```

### Centralized Platform Header (`platform.h`)
When preprocessor guards are unavoidable, centralize them in one header rather than scattering `#ifdef` blocks across `.c` files:
```c
#ifndef MYPKG_PLATFORM_H
#define MYPKG_PLATFORM_H

#if defined(__APPLE__) || defined(__linux__)
#define MYPKG_POSIX 1
#else
#define MYPKG_POSIX 0
#endif

#if defined(__GNUC__) || defined(__clang__)
#define MYPKG_PRINTF_FMT(fmt_idx, first_arg) __attribute__((format(printf, fmt_idx, first_arg)))
#else
#define MYPKG_PRINTF_FMT(fmt_idx, first_arg)
#endif

#endif /* MYPKG_PLATFORM_H */
```

---

## 2. Clean Multi-Target `Makefile` Blueprint (Modernized from NASA §3.6 & §9.1)

Supports automatic header dependency tracking (`-MMD -MP`), debug/sanitizer builds, and multiple executables sharing common module object files:

```makefile
CC       ?= cc
STD      ?= -std=c11
WARN     := -Wall -Wextra -Wpedantic -Wshadow -Wconversion -Wstrict-prototypes -Wmissing-prototypes
OPT      ?= -O2
CPPFLAGS := -Iinclude -MMD -MP
CFLAGS   := $(STD) $(WARN) $(OPT)
LDFLAGS  :=
LDLIBS   :=

# Toggle sanitizers with: make SAN=1
ifeq ($(SAN),1)
CFLAGS  += -g -O1 -fsanitize=address,undefined -fno-omit-frame-pointer
LDFLAGS += -fsanitize=address,undefined
endif

BUILD_DIR := build

COMMON_SRCS := src/ringbuf.c src/app.c
COMMON_OBJS := $(patsubst %.c,$(BUILD_DIR)/%.o,$(COMMON_SRCS))

APP_OBJS    := $(BUILD_DIR)/src/main.o $(COMMON_OBJS)
TEST_OBJS   := $(BUILD_DIR)/tests/test_app.o $(COMMON_OBJS)
ALL_DEPS    := $(APP_OBJS:.o=.d) $(TEST_OBJS:.o=.d)

.PHONY: all test clean

all: $(BUILD_DIR)/myapp

$(BUILD_DIR)/myapp: $(APP_OBJS)
	$(CC) $(LDFLAGS) $^ $(LDLIBS) -o $@

$(BUILD_DIR)/test_app: $(TEST_OBJS)
	$(CC) $(LDFLAGS) $^ $(LDLIBS) -o $@

$(BUILD_DIR)/%.o: %.c
	@mkdir -p $(dir $@)
	$(CC) $(CPPFLAGS) $(CFLAGS) -c $< -o $@

test: $(BUILD_DIR)/test_app
	./$(BUILD_DIR)/test_app

clean:
	rm -rf $(BUILD_DIR)

-include $(ALL_DEPS)
```

**Why `-MMD -MP` matters:** NASA §3.6 emphasizes explicit header dependencies so changing a `.h` file reliably rebuilds every `.c` file that includes it; `-MMD -MP` auto-generates accurate `.d` dependency rules without manual maintenance drift.
