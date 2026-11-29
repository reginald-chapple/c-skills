# GCC/Clang Compilation Pipeline & GDB / LLDB Debugging Guide (C in a Nutshell Ch. 18 & 20)

## 1. The 4-Stage C Compilation Pipeline

```text
source.c ──(-E: Preprocessor)──> source.i ──(-S: Compiler)──> source.s ──(-c: Assembler)──> source.o ──(Linker)──> binary
```

| Goal | Command |
| :--- | :--- |
| Expand macros only (debug tricky `#define`s) | `cc -std=c11 -Iinclude -E file.c` |
| List all predefined & active `#define` macros | `cc -std=c11 -dM -E - < /dev/null \| sort` |
| Inspect optimized assembly & check vectorization | `cc -std=c11 -O2 -S -fverbose-asm file.c -o -` |
| Generate `compile_commands.json` / `.d` deps | `cc -MMD -MP -c file.c` |
| Debug build (preserve locals & inline frames) | `cc -std=c11 -g3 -O0 file.c -o app` (or `-Og` on GCC) |

---

## 2. Side-by-Side GDB (Linux) & LLDB (macOS) Cheatsheet

| Task | GDB (`gdb ./app`) | LLDB (`lldb ./app`) |
| :--- | :--- | :--- |
| Run with CLI arguments | `run -v input.txt` | `run -v input.txt` |
| Break at function | `break parse_packet` | `b parse_packet` |
| Break at `file:line` | `break ringbuf.c:42` | `b ringbuf.c:42` |
| Conditional breakpoint | `break ringbuf.c:42 if len > 1024` | `br s -f ringbuf.c -l 42 -c 'len > 1024'` |
| Hardware **write watchpoint** (catch memory corruption!) | `watch rb->len` | `watchpoint set variable rb->len` |
| Watch raw memory address | `watch *(uint32_t *)0x10040020` | `watchpoint set expression -- (uint32_t *)0x10040020` |
| Step into / Step over / Step out | `s` / `n` / `finish` | `s` / `n` / `finish` |
| Backtrace (all threads) | `bt` (`thread apply all bt full`) | `bt` (`bt all`) |
| Inspect frame `N` & local vars | `frame 2` then `info locals` | `f 2` then `fr v` |
| Print expression / struct | `p *rb` | `p *rb` |
| Print dynamic array (`N` items) | `p *rb->data@16` | `parray 16 rb->data` |
| Dump 32 bytes in hex at `ptr` | `x/32xb ptr` | `memory read -f x -s 1 -c 32 ptr` |
| Disassemble current function | `disassemble /m` | `disassemble --frame --mixed` |

---

## 3. Debugging Heisenbugs, Crashes & Sanitizers

1. **Catch sanitizer faults directly inside GDB/LLDB:**
   ```sh
   ASAN_OPTIONS=abort_on_error=1 UBSAN_OPTIONS=print_stacktrace=1:halt_on_error=1 lldb ./app
   ```
   When ASan or UBSan triggers, `abort_on_error=1` hands control straight to the debugger with the live call stack intact.
2. **Postmortem Core Dump Triage (Linux):**
   ```sh
   ulimit -c unlimited
   ./app                 # crashes and writes core / core.<pid>
   gdb ./app core -ex "thread apply all bt full" -ex "quit"
   ```
3. **macOS Crash Logs:** When a binary crashes outside LLDB on macOS, inspect `~/Library/Logs/DiagnosticReports/<binary>-*.ips` for exact crashing thread registers, fault address (`FAR`), and symbolicated frames (`atos`).
