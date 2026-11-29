# Standard File, Header, and Function Templates (NASA SEL-94-003 Ch. 3–5)

## 1. Public Module Header Template (`ringbuf.h`)

Implements information hiding using an **opaque struct pointer** so callers cannot couple to internal fields:

```c
/**
 * @file ringbuf.h
 * @brief Fixed-capacity byte ring buffer module.
 */
#ifndef MYPKG_RINGBUF_H
#define MYPKG_RINGBUF_H

#include <stdbool.h>
#include <stddef.h>
#include <stdint.h>

#ifdef __cplusplus
extern "C" {
#endif

typedef struct ringbuf RingBuf;

/**
 * @brief Allocate a ring buffer holding up to @p capacity_bytes bytes.
 * @return Newly allocated buffer, or NULL on allocation failure / zero capacity.
 */
RingBuf *ringbuf_create(size_t capacity_bytes);

/** @brief Release all resources associated with @p rb (safe on NULL). */
void ringbuf_destroy(RingBuf *rb);

/** @brief Push one byte; returns false if the buffer is full. */
bool ringbuf_push(RingBuf *rb, uint8_t byte);

/** @brief Pop one byte into @p out_byte; returns false if empty. */
bool ringbuf_pop(RingBuf *rb, uint8_t *out_byte);

#ifdef __cplusplus
}
#endif

#endif /* MYPKG_RINGBUF_H */
```

---

## 2. Module Implementation Template (`ringbuf.c`, NASA Figure 4 Layout)

```c
/**
 * @file ringbuf.c
 * @brief Implementation of the fixed-capacity byte ring buffer.
 */

/* 1. Own header first: proves ringbuf.h is self-contained and matches definitions */
#include "ringbuf.h"

/* 2. Standard / system headers (alphabetical) */
#include <stdlib.h>

/* 3. Internal types & constants */
struct ringbuf {
    uint8_t *data;
    size_t cap;
    size_t head;
    size_t tail;
    size_t len;
};

/* 4. Internal static helper prototypes */
static size_t next_index(size_t idx, size_t cap);

/* 5. Public API functions */
RingBuf *ringbuf_create(size_t capacity_bytes)
{
    RingBuf *rb = NULL;

    if (capacity_bytes == 0) {
        return NULL;
    }

    /* Allocate control block and backing array */
    rb = malloc(sizeof(*rb));
    if (rb == NULL) {
        return NULL;
    }

    rb->data = malloc(capacity_bytes);
    if (rb->data == NULL) {
        free(rb);
        return NULL;
    }

    rb->cap = capacity_bytes;
    rb->head = 0;
    rb->tail = 0;
    rb->len = 0;
    return rb;
}

void ringbuf_destroy(RingBuf *rb)
{
    if (rb == NULL) {
        return;
    }
    free(rb->data);
    free(rb);
}

bool ringbuf_push(RingBuf *rb, uint8_t byte)
{
    if (rb == NULL || rb->len == rb->cap) {
        return false;
    }
    rb->data[rb->tail] = byte;
    rb->tail = next_index(rb->tail, rb->cap);
    rb->len++;
    return true;
}

bool ringbuf_pop(RingBuf *rb, uint8_t *out_byte)
{
    if (rb == NULL || out_byte == NULL || rb->len == 0) {
        return false;
    }
    *out_byte = rb->data[rb->head];
    rb->head = next_index(rb->head, rb->cap);
    rb->len--;
    return true;
}

/* 6. Internal static helpers */
static size_t next_index(size_t idx, size_t cap)
{
    return (idx + 1u == cap) ? 0u : idx + 1u;
}
```

---

## 3. Include Ordering Convention (CMU/NetBSD + NASA §4.3)

1. Module's own header (`"module.h"`) — catches missing includes in the header immediately.
2. OS / kernel / POSIX headers (`<sys/types.h>`, `<unistd.h>`, `<fcntl.h>`).
3. ISO C standard library headers (`<errno.h>`, `<stdint.h>`, `<stdio.h>`, `<stdlib.h>`, `<string.h>`).
4. Third-party library headers.
5. Local project headers (`"util.h"`, `"config.h"`).

Sort headers alphabetically within each group and separate groups with a blank line.

---

## 4. Zero-Defect Opaque Handle + Magic Cookie Validation (*Writing Bug-Free C Code* Ch. 4–5)

Opaque `typedef struct ringbuf *RingBufHandle;` pointers already give **compile-time type checking** (unlike `void *` handles, passing a `TimerHandle` to `ringbuf_push` is a compiler error).

To catch **dangling/double-freed handles and wild pointers at runtime**, pair the private struct with a 32-bit `magic` tag that is poisoned before `free()`:

```c
#define RINGBUF_MAGIC 0x52425546u /* 'RBUF' */
#define RINGBUF_DEAD  0xDEADBEEFu

/* Inside ringbuf.c: */
/* 1. In ringbuf_create():  rb->magic = RINGBUF_MAGIC; */
/* 2. At top of methods:    assert(rb != NULL && rb->magic == RINGBUF_MAGIC); */
/* 3. In ringbuf_destroy(): assert(rb->magic == RINGBUF_MAGIC);
 *                          rb->magic = RINGBUF_DEAD; // traps double-free & UAF immediately!
 *                          memset(rb->data, 0xDD, rb->cap); // debug poison
 */
```
