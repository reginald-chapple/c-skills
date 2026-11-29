# MMIO Hardware Registers, `volatile`, and ISR Concurrency

## 1. Peripheral Register Block Mapping (CMSIS Style)

Map contiguous hardware register blocks using fixed-width `<stdint.h>` types and explicit reserved padding words—**never bit-fields**:

```c
#include <stdbool.h>
#include <stddef.h>
#include <stdint.h>

#define IO_RW volatile       /* Read/Write peripheral register */
#define IO_RO const volatile /* Read-Only status register */
#define IO_WO volatile       /* Write-Only command/clear register */

typedef struct {
    IO_RW uint32_t CTRL;        /* 0x00: Control register */
    IO_RO uint32_t STATUS;      /* 0x04: Hardware status (read-only) */
    IO_RW uint32_t IRQ_STAT;    /* 0x08: Interrupt status (Write-1-to-Clear!) */
    uint32_t       RESERVED0;   /* 0x0C: Reserved gap */
    IO_RW uint32_t TX_DATA;     /* 0x10: Transmit FIFO */
    IO_RO uint32_t RX_DATA;     /* 0x14: Receive FIFO */
} UartRegs;

/* Verify exact datasheet byte offsets at compile time! */
_Static_assert(offsetof(UartRegs, RX_DATA) == 0x14U, "UartRegs layout mismatch");

#define UART0_BASE ((uintptr_t)0x4000C000UL)
#define UART0      ((UartRegs *)UART0_BASE)

#define UART_CTRL_EN      (1UL << 0U)
#define UART_CTRL_BAUD_M  (0xFFUL << 8U)
#define UART_IRQ_RX_READY (1UL << 2U)
```

### Safe Register Idioms
```c
static inline void uart_set_baud_div(UartRegs *uart, uint8_t div)
{
    /* Read-modify-write ONCE in a local temp to avoid intermediate bus glitches */
    uint32_t ctrl = uart->CTRL;
    ctrl &= ~UART_CTRL_BAUD_M;
    ctrl |= ((uint32_t)div << 8U) & UART_CTRL_BAUD_M;
    uart->CTRL = ctrl | UART_CTRL_EN;
}

static inline void uart_ack_rx_irq(UartRegs *uart)
{
    /* W1C register: assign mask directly — NEVER use `|=`! */
    uart->IRQ_STAT = UART_IRQ_RX_READY;
}
```

---

## 2. ISR-to-Main Lock-Free SPSC Byte Ring Buffer

When an ISR produces bytes (`rx_isr_push`) and the main loop consumes them (`rx_main_pop`), using power-of-two capacity + monotonic `head`/`tail` indices avoids disabling interrupts on single-word atomic index architectures:

```c
#include <stdatomic.h>

#define RX_RING_SIZE 64U /* MUST be a power of two */
_Static_assert((RX_RING_SIZE & (RX_RING_SIZE - 1U)) == 0U, "RX_RING_SIZE must be power of 2");

typedef struct {
    uint8_t buf[RX_RING_SIZE];
    atomic_size_t head; /* written only by producer (ISR) */
    atomic_size_t tail; /* written only by consumer (main loop) */
} SpscRing;

/* Called inside UART RX ISR */
bool spsc_isr_push(SpscRing *r, uint8_t byte)
{
    size_t head = atomic_load_explicit(&r->head, memory_order_relaxed);
    size_t tail = atomic_load_explicit(&r->tail, memory_order_acquire);
    if ((head - tail) == RX_RING_SIZE) {
        return false; /* buffer full: drop & increment overrun counter */
    }
    r->buf[head & (RX_RING_SIZE - 1U)] = byte;
    atomic_store_explicit(&r->head, head + 1U, memory_order_release);
    return true;
}

/* Called in main superloop / RTOS task */
bool spsc_main_pop(SpscRing *r, uint8_t *out_byte)
{
    size_t tail = atomic_load_explicit(&r->tail, memory_order_relaxed);
    size_t head = atomic_load_explicit(&r->head, memory_order_acquire);
    if (tail == head) {
        return false; /* empty */
    }
    *out_byte = r->buf[tail & (RX_RING_SIZE - 1U)];
    atomic_store_explicit(&r->tail, tail + 1U, memory_order_release);
    return true;
}
```

---

## 3. Critical Sections for Multi-Word Shared State

When an ISR updates a struct or 64-bit timestamp read by `main()` on a target without lock-free 64-bit atomics, save and restore the prior interrupt-mask state (never unconditionally re-enable interrupts at exit, or nested critical sections break!):

```c
/* Platform intrinsics example (ARM Cortex-M CMSIS pattern):
 *   uint32_t primask = __get_PRIMASK();
 *   __disable_irq();
 *   ... copy shared struct quickly ...
 *   __set_PRIMASK(primask); // restores prior state safely even if called nested!
 */
```
