# Secret Zeroization, Constant-Time Helpers, and Compiler Hardening

*Compiler warning, security option, and sensitive-data isolation guidance incorporates recommendations from ANSSI, "Rules for Secure C Language Software Development" (ANSSI-PA-073, updated 24/03/2022, Etalab Open Licence v2.0), alongside SEI CERT C (2016).*

## 1. Dead-Store-Resistant Secret Zeroization (`MSC06-C` / ANSSI §15.4)

Standard `memset(key, 0, sizeof(key))` at the end of a function is removed by `-O2` dead-store elimination because the compiler proves `key` is never read again. Use platform explicit-wipe functions where available, falling back to a `volatile` byte write + compiler memory barrier:

```c
#include <stddef.h>
#include <stdint.h>
#include <string.h>

void secure_zero(void *ptr, size_t len)
{
    if (ptr == NULL || len == 0) {
        return;
    }
#if defined(__STDC_LIB_EXT1__)
    (void)memset_s(ptr, len, 0, len);
#else
    volatile uint8_t *vp = (volatile uint8_t *)ptr;
    while (len-- > 0) {
        *vp++ = 0U;
    }
#if defined(__GNUC__) || defined(__clang__)
    /* Prevent LTO/compiler from reasoning across this boundary */
    __asm__ __volatile__("" : : "r"(ptr) : "memory");
#endif
#endif
}
```
*Additional secret hygiene (ANSSI §15.4):*
- Keep secret keys, IVs, and plaintext/ciphertext in **distinct buffers**—never share a multi-purpose `work_buf` where shorter public writes leave trailing secret bytes intact.
- On POSIX servers handling long-lived keys, pin secret pages with `mlock(key_buf, key_len)` so keys are not paged to unencrypted swap, and exclude them from core dumps (`madvise(..., MADV_DONTDUMP)` on Linux or `setrlimit(RLIMIT_CORE, 0)`).

---

## 2. Constant-Time Byte Comparison (Preventing Timing Side-Channels)

Never verify authentication tags, HMACs, or secret tokens with `memcmp()`—it returns on the first differing byte, leaking how many prefix bytes an attacker guessed correctly:

```c
#include <stdbool.h>
#include <stddef.h>
#include <stdint.h>

bool ct_memeq(const void *a, const void *b, size_t len)
{
    const volatile uint8_t *pa = (const volatile uint8_t *)a;
    const volatile uint8_t *pb = (const volatile uint8_t *)b;
    uint8_t diff = 0U;

    for (size_t i = 0; i < len; i++) {
        diff |= (uint8_t)(pa[i] ^ pb[i]);
    }
    /* Returns true iff diff == 0 without data-dependent branches */
    return ((1U & ((diff - 1U) >> 8U)) != 0U);
}
```

---

## 3. Cryptographically Secure Randomness (`MSC30-C`)

Never use `<stdlib.h>` `rand()` / `srand(time(NULL))` for keys, nonces, session IDs, or ASLR/hash seeds:
- **macOS / *BSD / glibc 2.36+:** `arc4random_buf(buf, len);` (never fails, automatically seeded from kernel CSPRNG).
- **Linux (`<sys/random.h>`):** Loop `getrandom(buf, len, 0)` handling `EINTR` / short reads, or `getentropy(buf, len)` for `len <= 256`.

---

## 4. Production GCC & Clang Hardening Profiles (ANSSI §5.3 & App. B)

### Strict Security Warning Baseline (GCC & Clang)
```makefile
SEC_WARN := \
  -Wall -Wextra -Wpedantic -Werror \
  -Wformat=2 \
  -Wconversion -Wsign-conversion \
  -Wcast-qual -Wcast-align \
  -Wstrict-prototypes -Wmissing-prototypes \
  -Wshadow -Wundef -Wvla -Wwrite-strings
```
*(On GCC 12+, add `-Wtrampolines -Wlogical-op -Wduplicated-cond -Wduplicated-branches -Wformat-signedness -fanalyzer`; on Clang, add `-Wcomma -Wimplicit-fallthrough -Wthread-safety`.)*

### Scoped Warning Suppression Rule (ANSSI §5.2)
Never disable warnings globally to silence one third-party construct; scope tightly with `push`/`pop` and a mandatory rationale comment:
```c
#pragma GCC diagnostic push
#pragma GCC diagnostic ignored "-Wcast-qual"
/* Legacy C vendor API takes `char *` despite never mutating buffer (verified v2.4). */
vendor_send((char *)const_payload, payload_len);
#pragma GCC diagnostic pop
```

### Runtime Binary Exploit Mitigations

| Mitigation | Linux ELF (GCC / Clang) | macOS Mach-O (Apple Clang) | Purpose |
| :--- | :--- | :--- | :--- |
|Checked `libc` bounds | `-O2 -D_FORTIFY_SOURCE=3` | `-O2 -D_FORTIFY_SOURCE=2` | Traps buffer overflows in `memcpy`/`snprintf`/`fgets` |
| Stack canaries | `-fstack-protector-strong` | `-fstack-protector-strong` | Detects stack return-address overwrites before `ret` |
| Stack-clash guard | `-fstack-clash-protection` | *(guard pages automatic)* | Prevents large stack frames jumping past stack guard page |
| Auto-zero stack vars | `-ftrivial-auto-var-init=zero` | `-ftrivial-auto-var-init=zero` | Eliminates uninitialized-stack info leaks & wild pointers |
| ASLR executable | `-fPIE -pie` | *(PIE default on macOS)* | Randomizes code/data base addresses on every launch |
| Full RELRO (GOT R/O) | `-Wl,-z,relro,-z,now` | *(bound via `__DATA_CONST`)* | Resolves symbols at startup and marks GOT read-only |
| Non-executable stack | `-Wl,-z,noexecstack` | *(NX stack default)* | Blocks shellcode execution on the stack |
| Hardware CFI | `-fcf-protection=full` (x86) / `-mbranch-protection=standard` (ARM64) | `-mbranch-protection=standard` (ARM64e/ARM64) | Hardware shadow-stack / PAC + BTI against ROP/JOP |
