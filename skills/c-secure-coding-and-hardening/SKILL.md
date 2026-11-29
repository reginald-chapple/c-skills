---
name: c-secure-coding-and-hardening
description: >-
  Guides vulnerability-free C development and binary exploit hardening based on
  the SEI CERT C Coding Standard (2016) and ANSSI Rules for Secure C Language
  Software Development (ANSSI-PA-073, 2022): pre-condition integer overflow
  checks, TOCTOU-safe descriptor I/O, secret zeroization immune to dead-store
  elimination, constant-time comparison, CSPRNGs, and GCC/Clang + ELF/Mach-O
  hardening flags (-fstack-protector-strong, _FORTIFY_SOURCE, PIE, Full RELRO).
  Use when writing security-sensitive C, parsing untrusted input, handling
  cryptographic secrets, or hardening production C builds.
---

# Secure C Coding & Binary Hardening (SEI CERT C + ANSSI)

Vulnerability prevention and exploit mitigation synthesized from the **SEI CERT C Coding Standard (2016)** and **ANSSI — *Rules for Secure C Language Software Development* (ANSSI-PA-073, 24/03/2022, Etalab Open Licence v2.0)**.

## High-Priority Security Rules

### 1. Eliminating Exploitable Integer Overflows (`INT30-C`, `INT32-C`, `INT33-C`)
- **Never test signed overflow *after* performing the operation:** `if (a + b < a)` on signed `int` is **undefined behavior**—optimizing compilers assume signed overflow cannot happen and delete the check!
- **Validate *before* the operation or use compiler overflow intrinsics** (`__builtin_add_overflow`, `__builtin_mul_overflow`, or C23 `<stdckdint.h>` `ckd_add`/`ckd_mul`):
  - Especially critical before allocation math (`count * elem_size + hdr_size`) to prevent heap buffer overflows from wrapped tiny allocations!
- **Division/modulo trap (`INT33-C`):** Guard against both `b == 0` **and** two's-complement `a == INT_MIN && b == -1` (which overflows signed `int` and raises `SIGFPE`!).

### 2. Sensitive Data Isolation, Erasure & Side-Channels (`MSC06-C`, `MEM03-C`, ANSSI §15.4)
- **Partition secrets (ANSSI §15.4):** Never reuse a single scratch buffer for both secret keys and public IVs/nonces (partial overwrites leak trailing key bytes!).
- **Defeat dead-store elimination (`MSC06-C`):** Calling `memset(secret, 0, sizeof(secret));` on a local buffer right before return is routinely **optimized out** by GCC/Clang at `-O2`! Use `explicit_bzero()`, C11 Annex K `memset_s()`, or a `volatile unsigned char *` wipe helper.
- **Constant-time secret comparison:** Never compare HMACs, tokens, or passwords with `memcmp()` or `strcmp()`—early-exit byte comparisons leak secret prefixes via timing side-channels. XOR-accumulate all bytes in fixed time.
- **Never use `rand()` for security (`MSC30-C`):** Use OS CSPRNG APIs (`arc4random_buf()` on macOS/BSD/glibc 2.36+, `getrandom()` / `getentropy()` on Linux/POSIX).

### 3. File TOCTOU Races, Command Injection & Risky Constructs (`FIO45-C`, `ENV33-C`, ANSSI §8.2)
- **Eliminate TOCTOU (`FIO45-C`):** Never check a path with `stat()`/`access()` and then `open()` it (an attacker can swap in a symlink between the two syscalls). Instead:
  - Create exclusively with `open(path, O_WRONLY | O_CREAT | O_EXCL | O_NOFOLLOW | O_CLOEXEC, 0600)`.
  - Open existing files with `O_NOFOLLOW | O_CLOEXEC`, then validate ownership/mode/inode on the **descriptor** via `fstat(fd, &st)`.
- **Never call `system()` or `popen()` on untrusted data (`ENV33-C`):** Shell metacharacters enable command injection. Spawn binaries directly via `fork()` + `execve()` with an explicit argument vector and sanitized environment.
- **Ban VLAs (`-Wvla`, ANSSI Rule 85 / `ARR32-C`):** Attacker-controlled VLA lengths jump the stack pointer straight across guard pages (stack clash) or trigger `size <= 0` UB.
- **No side effects inside `sizeof` (`EXP44-C` / ANSSI Rule 162):** `sizeof(i++)` does not evaluate `i++` (except on VLAs, which should be banned).

### 4. Compiler & Linker Security Hardening (ANSSI §5.3 & App. B)
Compile at `-O2` (both required for `_FORTIFY_SOURCE` and improves dataflow security warnings!) with explicit exploit mitigations:
- **Stack canaries & clash protection:** `-fstack-protector-strong` `-fstack-clash-protection`
- **Checked libc wrappers:** `-D_FORTIFY_SOURCE=3` (or `=2` on older toolchains)
- **ASLR & Read-Only Relocations (Linux ELF):** `-fPIE -pie` `-Wl,-z,relro,-z,now` `-Wl,-z,noexecstack`
- **Control-Flow Integrity (CFI):** `-fcf-protection=full` (x86_64) or `-mbranch-protection=standard` (ARM64 PAC/BTI)
- **Zero uninitialized stack/padding leaks:** `-ftrivial-auto-var-init=zero`
- **No executable stack trampolines (ANSSI Rule 42):** Never use GCC nested functions; guard with `-Wtrampolines`.

## Verification Workflow

```sh
# 1. Security-focused static analysis & strict warnings
cc -std=c17 -O2 -Wall -Wextra -Wpedantic -Werror -Wformat=2 -Wconversion \
   -Wsign-conversion -Wcast-qual -Wcast-align -Wundef -Wvla -Wshadow \
   -fstack-protector-strong -ftrivial-auto-var-init=zero -c target.c

# 2. Verify binary hardening flags on built executables (checksec / readelf / otool)
readelf -l -d ./app 2>/dev/null | grep -E 'GNU_STACK|BIND_NOW|GNU_RELRO' || otool -hv ./app
```

## References
- [SEI CERT C Safe Arithmetic, TOCTOU-Free I/O & Subprocess Patterns](./references/cert-c-safe-arithmetic-and-io.md) — Compile-verified overflow-checked allocators, `INT32-C` pre-checks, `FIO45-C` descriptor validation, and `ENV33-C` safe process exec.
- [Secret Erasure, Constant-Time Crypto Helpers & Hardening Flags](./references/secrets-crypto-and-compiler-hardening.md) — Dead-store-proof zeroization, constant-time `ct_memeq`, OS CSPRNGs, and full Linux/macOS GCC/Clang hardening flags (with ANSSI-PA-073 attribution).
