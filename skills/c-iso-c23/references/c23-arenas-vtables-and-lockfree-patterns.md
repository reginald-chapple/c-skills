# C23 Systems Idioms: 3-Tier Arenas, Static VTables & Lock-Free SPSC/Triple Buffers

Compile-verified ISO C23 (`-std=c23`) architectural patterns synthesizing *Mastering C23* (Ch. 4, 6.4, 8.4, 11.1) with high-throughput data-oriented systems engineering.

## 1. Overflow-Checked 3-Tier Linear Arena (`perm`, `epoch`, By-Value `scratch`)

Eliminates per-object `malloc`/`free`, allocator lock contention, and dangling pointers by grouping allocations into three explicit lifetimes:
1. **`perm_arena` (`Arena *`):** Session-lifetime model weights, Cholesky factors, Sobol direction numbers, lookup tables.
2. **`epoch_arena` (`Arena *`):** Per-request output buffers, MCMC draws, and quantile sort workspaces—reclaimed in $O(1)$ via `arena_reset(&epoch)`.
3. **`scratch_arena` (`Arena` passed *by value*!):** Copied onto the callee's stack (`Arena scratch`); bump allocations inside the mathematical kernel unwind automatically at **zero runtime cost** when the function returns!

```c
#include <stdckdint.h>
#include <stddef.h>
#include <stdint.h>
#include <string.h>

typedef struct Arena {
    uint8_t *base;
    size_t   offset;
    size_t   capacity;
} Arena;

/* Overflow- and alignment-safe bump allocator (align must be a power of 2) */
[[nodiscard]]
static inline void *arena_alloc_aligned(Arena *a, size_t count, size_t elem_size, size_t align)
{
    if (a == nullptr || a->base == nullptr || (align & (align - 1u)) != 0u) {
        return nullptr;
    }
    size_t bytes = 0u;
    if (ckd_mul(&bytes, count, elem_size)) {
        return nullptr;
    }
    uintptr_t base_addr = (uintptr_t)a->base;
    uintptr_t curr_addr = 0u;
    if (ckd_add(&curr_addr, base_addr, (uintptr_t)a->offset)) {
        return nullptr;
    }
    uintptr_t mask = (uintptr_t)(align - 1u);
    uintptr_t aligned_addr = 0u;
    if (ckd_add(&aligned_addr, curr_addr, mask)) {
        return nullptr;
    }
    aligned_addr &= ~mask;

    size_t pad_plus_off = (size_t)(aligned_addr - base_addr);
    size_t next_offset = 0u;
    if (ckd_add(&next_offset, pad_plus_off, bytes) || next_offset > a->capacity) {
        return nullptr;
    }
    a->offset = next_offset;
    void *ptr = (void *)aligned_addr;
    if (bytes > 0u) {
        memset(ptr, 0, bytes); /* Deterministic zero-initialization */
    }
    return ptr;
}

static inline void arena_reset(Arena *a) { a->offset = 0u; }

/* Type-safe C23 helper macros: natural alignment vs 64-byte SIMD/cache-line SoA */
#define ARENA_NEW_ARRAY(arena_ptr, T, count) \
    ((T *)arena_alloc_aligned((arena_ptr), (count), sizeof(T), alignof(T)))

#define ARENA_NEW_SOA64(arena_ptr, T, count) \
    ((T *)arena_alloc_aligned((arena_ptr), (count), sizeof(T), 64u))
```

### Pass-by-Value Scratch Arena Conflict Rule
Never pass the **same** backing arena as both `Arena *out_arena` (persistent output) and `Arena scratch` (by-value temporary)! If a kernel bumps both `out_arena` and `scratch` against the same `base`, their offsets will collide and overwrite each other. Keep two distinct backing buffers (`epoch_arena` and `scratch_buf`), or alternate two scratch arenas (`scratch_a`, `scratch_b`) when a subroutine allocates its return slice in one arena while using the other for workspace.

---

## 2. Polymorphic Dispatch via Opaque State & Static `const` VTables

Follows David Hanson's two-struct separation (*C Interfaces and Implementations* / GSL `gsl_rng_type`) upgraded with C23 fixed-width enums, `nullptr`, and `[[nodiscard]]` status contracts:

```c
typedef enum [[nodiscard]] EngineStatus : int32_t {
    ENG_OK                =  0,
    ENG_ERR_INVALID_ARG   = -1,
    ENG_ERR_OUT_OF_MEMORY = -2,
    ENG_ERR_NON_POS_DEF   = -3,
    ENG_ERR_NON_CONVERGED = -4
} EngineStatus;

typedef enum TaskMode : uint8_t {
    TASK_STANDALONE = 1u << 0,
    TASK_PAIRWISE   = 1u << 1,
    TASK_CHOICE     = 1u << 2
} TaskMode;

struct ModelHandle;

typedef struct ModelVTable {
    const char   *name;
    uint8_t       supported_modes; /* Bitmask of TaskMode */
    size_t        state_bytes;
    size_t        state_align;
    EngineStatus (*fit)(struct ModelHandle *self, const double *restrict X_soa,
                        const double *restrict y, size_t n, size_t p,
                        Arena *perm_arena, Arena scratch);
    EngineStatus (*predict)(const struct ModelHandle *self, const double *restrict X_soa,
                            double *restrict out_mean, size_t k,
                            Arena *epoch_arena, Arena scratch);
} ModelVTable;

typedef struct ModelHandle {
    const ModelVTable *vtable; /* Offset 0: read-only static dispatch table */
    void              *state;  /* Arena-allocated concrete parameter struct */
} ModelHandle;

[[nodiscard]]
static inline EngineStatus model_init(ModelHandle *out,
                                      const ModelVTable *vt,
                                      Arena *perm_arena)
{
    if (out == nullptr || vt == nullptr || perm_arena == nullptr) {
        return ENG_ERR_INVALID_ARG;
    }
    void *st = nullptr;
    if (vt->state_bytes > 0u) {
        st = arena_alloc_aligned(perm_arena, 1u, vt->state_bytes,
                                 vt->state_align > 0u ? vt->state_align : alignof(max_align_t));
        if (st == nullptr) return ENG_ERR_OUT_OF_MEMORY;
    }
    *out = (ModelHandle){ .vtable = vt, .state = st };
    return ENG_OK;
}
```

---

## 3. False-Sharing-Free Lock-Free Concurrency (`<stdatomic.h>` + `alignas(64)`)

### A. Cache-Line-Isolated SPSC Command Ring Buffer (UI -> Worker)
Isolating `write_idx` and `read_idx` onto separate `alignas(64)` cache lines with local cached shadow indices avoids cross-core MESI cache-line ping-pong on every push/pop:

```c
#include <stdatomic.h>

constexpr size_t CMD_RING_CAP = 256u; /* Must be a power of 2 */
static_assert((CMD_RING_CAP & (CMD_RING_CAP - 1u)) == 0u);

typedef struct CommandEvent {
    uint32_t option_id;
    uint32_t feature_idx;
    double   value;
    bool     is_causal_do;
} CommandEvent;

typedef struct SPSCRing {
    alignas(64) _Atomic size_t write_idx;
    size_t                     cached_read_idx;  /* Producer-private */
    alignas(64) _Atomic size_t read_idx;
    size_t                     cached_write_idx; /* Consumer-private */
    alignas(64) CommandEvent   slots[CMD_RING_CAP];
} SPSCRing;

[[nodiscard]]
static inline bool spsc_push(SPSCRing *q, CommandEvent ev)
{
    const size_t w = atomic_load_explicit(&q->write_idx, memory_order_relaxed);
    if (w - q->cached_read_idx == CMD_RING_CAP) {
        q->cached_read_idx = atomic_load_explicit(&q->read_idx, memory_order_acquire);
        if (w - q->cached_read_idx == CMD_RING_CAP) {
            return false; /* Ring full */
        }
    }
    q->slots[w & (CMD_RING_CAP - 1u)] = ev;
    atomic_store_explicit(&q->write_idx, w + 1u, memory_order_release);
    return true;
}

[[nodiscard]]
static inline bool spsc_pop(SPSCRing *q, CommandEvent *out)
{
    const size_t r = atomic_load_explicit(&q->read_idx, memory_order_relaxed);
    if (q->cached_write_idx == r) {
        q->cached_write_idx = atomic_load_explicit(&q->write_idx, memory_order_acquire);
        if (q->cached_write_idx == r) {
            return false; /* Ring empty */
        }
    }
    *out = q->slots[r & (CMD_RING_CAP - 1u)];
    atomic_store_explicit(&q->read_idx, r + 1u, memory_order_release);
    return true;
}
```

### B. Lock-Free Atomic Triple-Buffer Mailbox (Worker -> 60/120 Hz UI)
Publishes tear-free, wait-free state snapshots from a simulation worker to a rendering/telemetry thread using 3 pre-allocated buffer indices (`0`, `1`, `2`) and a single `_Atomic uint8_t` shared middle slot (`bit 7` = `NEW_DATA_FLAG`, `bits 0..1` = middle buffer index):

```c
constexpr uint8_t TB_INDEX_MASK = 0x03u;
constexpr uint8_t TB_FRESH_BIT  = 0x80u;

typedef struct TripleBuffer {
    alignas(64) _Atomic uint8_t middle_state; /* Shared atomic handoff byte */
    alignas(64) uint8_t         write_slot;   /* Owned exclusively by producer (init: 1) */
    alignas(64) uint8_t         read_slot;    /* Owned exclusively by consumer (init: 2) */
} TripleBuffer;

static inline void tb_init(TripleBuffer *tb)
{
    atomic_init(&tb->middle_state, 0u); /* Slot 0 starts in middle */
    tb->write_slot = 1u;
    tb->read_slot  = 2u;
}

/* Producer: call after writing full snapshot into slots[tb->write_slot] */
static inline void tb_publish(TripleBuffer *tb)
{
    uint8_t next_mid = (uint8_t)(tb->write_slot | TB_FRESH_BIT);
    uint8_t prev_mid = atomic_exchange_explicit(&tb->middle_state, next_mid, memory_order_acq_rel);
    tb->write_slot = (uint8_t)(prev_mid & TB_INDEX_MASK);
}

/* Consumer: swaps in latest published slot if fresh; returns current read_slot (0..2) */
static inline uint8_t tb_acquire_latest(TripleBuffer *tb, bool *out_updated)
{
    uint8_t mid = atomic_load_explicit(&tb->middle_state, memory_order_relaxed);
    if ((mid & TB_FRESH_BIT) == 0u) {
        if (out_updated != nullptr) *out_updated = false;
        return tb->read_slot;
    }
    uint8_t prev_mid = atomic_exchange_explicit(&tb->middle_state, tb->read_slot, memory_order_acq_rel);
    tb->read_slot = (uint8_t)(prev_mid & TB_INDEX_MASK);
    if (out_updated != nullptr) *out_updated = true;
    return tb->read_slot;
}
```
