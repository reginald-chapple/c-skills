---
name: c-embedded-and-firmware
description: >-
  Guides bare-metal, microcontroller, and safety-critical embedded C firmware:
  memory-mapped I/O (volatile peripheral registers, W1C hazards, memory
  barriers), Interrupt Service Routines (ISRs, critical sections, lock-free SPSC
  ring buffers), deterministic static memory (no post-init heap, no VLAs, no
  recursion, Flash const placement), Object-Oriented Programming in C (first-
  member super inheritance and ROM vtables), and bare-metal Design by Contract
  assertions (Quantum Leaps QL-C:2022 & MISRA-aligned practices). Use when
  writing MCU/SoC/Raspberry Pi drivers, firmware state machines, or safety-
  critical C.
---

# Embedded, Bare-Metal, and Safety-Critical Firmware C

Hardware-near C engineering synthesized from MISRA-C-aligned embedded practices and Quantum Leaps' *Embedded C/C++ Coding Style (QL-C/C++:2022, GFDL-1.3)*.

## Core Firmware Engineering Rules

### 1. Memory-Mapped I/O (`volatile`) & Register Discipline
- **Qualify every hardware register access `volatile`** so the compiler never caches, reorders across `volatile` accesses, merges, or elides hardware reads/writes:
  - Read/write peripheral register: `volatile uint32_t *`
  - Read-only hardware status register: `const volatile uint32_t *` (`const` prevents accidental software writes; `volatile` forces fresh hardware reads!).
- **Never use C bit-fields to map hardware registers:** Bit-field bit ordering, padding, and access width (byte vs. 32-bit bus transaction!) are implementation-defined. Use explicit `<stdint.h>` unsigned masks and shifts with `U` suffixes (`(1UL << 5U)`).
- **Beware Write-1-to-Clear (`W1C`) status registers:** Doing `REG->STATUS |= IRQ_FLAG;` reads all set status bits and writes `1` back to *every* active flag—accidentally clearing unrelated pending interrupts! Write directly: `REG->STATUS = IRQ_FLAG;`.
- **`volatile` != CPU memory barrier or atomicity:** Out-of-order CPUs (ARM Cortex-M7/A-series, RISC-V) can still reorder non-`volatile` RAM DMA buffer writes relative to a `volatile` peripheral "start DMA" register write—insert explicit hardware barriers (`__DMB()` / `__DSB()`) before triggering DMA.

### 2. Interrupt Service Routines (ISRs) & Shared State
- **Keep ISRs short, deterministic, and non-blocking:** Never sleep, busy-wait on slow peripherals, call `malloc`/`free`, or call non-reentrant `stdio` functions inside an ISR.
- **Mark ISR-shared variables `volatile`** so main-loop polling loops (`while (!g_rx_ready) {}`) aren't hoisted into infinite loops under `-O2`.
- **Prevent torn reads/writes:** A 64-bit counter (or multi-field struct) updated in an ISR on a 32-bit MCU can tear mid-read in `main()`. Guard multi-word accesses with brief interrupt-masking critical sections, or use a single-producer/single-consumer (SPSC) ring buffer for byte/event passing.

### 3. Deterministic Memory & ROM/Flash Placement
- **No dynamic heap (`malloc`/`free`) after initialization** in safety-critical or long-running firmware (prevents heap fragmentation and non-deterministic allocation latency). Allocate statically or from fixed-size block pools.
- **Ban VLAs (`-Wvla`) and unbounded recursion (`-fstack-usage`):** Stack RAM on MCUs is tiny (often 2–16 KB) with no MMU guard page—stack overflow silently corrupts `.bss`/`.data`!
- **Put immutable tables and vtables in Flash/ROM:** Qualify lookup tables and vtables `static const` so the linker places them in `.rodata` (Flash) instead of copying them into scarce SRAM (`.data`).

### 4. Object-Oriented C & Firmware Design by Contract (QL-C:2022)
- **Encapsulation & Single Inheritance in C:** Model classes as structs whose methods take `ClassName * const me` first. Embed the base struct `Parent super;` as the **very first member** of `Child`—ISO C (§6.7.2.1) guarantees zero leading padding before the first member, making `(Parent *)child_ptr` strictly legal!
- **Polymorphism via `const` ROM vtables:** Store a `const MyVtbl *vptr;` inside the base struct pointing to a `static const` function-pointer table in Flash (costs 1 pointer in RAM per object, zero RAM per method).
- **Bare-metal assertions (`REQUIRE` / `ENSURE` / `ALLEGE`):** Desktop `assert()` calls `fprintf(stderr, ...)` + `abort()`, pulling in heavy `stdio` and leaving motors/heaters running! Route firmware contract failures to a custom `on_assert_fault(module, line)` hook that puts hardware into a **safe state**, logs compactly, and triggers a controlled reset/halt.

## Verification Workflow

```sh
# Enforce zero VLAs, strict fixed-width conversions, and emit per-function stack usage (.su files)
cc -std=c11 -Os -Wall -Wextra -Wpedantic -Wvla -Wconversion -Wsign-conversion \
   -Wundef -Wcast-qual -fstack-usage -c driver.c
```

## References
- [MMIO Hardware Registers, `volatile`, Barriers & ISR Concurrency](./references/mmio-volatile-and-isr.md) — Peripheral struct mapping, W1C register safety, critical sections, and lock-free ISR SPSC ring buffer.
- [OOP in C (`super` + ROM Vtables) & Bare-Metal Design by Contract](./references/oop-in-c-and-dbc.md) — Compile-verified inheritance/polymorphism in pure C and fault-safe embedded assertion macros (adapted from QL-C:2022, GFDL-1.3).
