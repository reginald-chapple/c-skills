# Object-Oriented Programming in C & Bare-Metal Design by Contract

*Adapted with attribution from Miro Samek / Quantum Leaps, "Embedded C/C++ Coding Style (QL-C/C++:2022)" (https://www.state-machine.com), licensed under GNU FDL v1.3 or later.*

## 1. Encapsulation, Single Inheritance & ROM Vtables in Pure C

### Why First-Member Inheritance Is Strictly Legal in ISO C
ISO C11 §6.7.2.1p15 guarantees that a pointer to a structure object, suitably converted, points to its initial member (and vice versa) with **zero leading padding**. Embedding `Sensor super;` as the first field of `TempSensor` gives zero-overhead single inheritance, and placing `SensorVtbl` in `static const` keeps the virtual table in Flash/ROM instead of scarce SRAM:

```c
#include <stdint.h>

typedef struct sensor Sensor;

/* Virtual table stored in Flash/ROM (.rodata) */
typedef struct {
    int32_t (*read_milliunits)(Sensor const * const me);
} SensorVtbl;

/* Base "class" */
struct sensor {
    SensorVtbl const *vptr; /* ROM vtable pointer */
    uint16_t channel_id;
};

static inline void Sensor_ctor(Sensor * const me, SensorVtbl const *vptr, uint16_t channel_id)
{
    me->vptr = vptr;
    me->channel_id = channel_id;
}

/* Polymorphic late-bound dispatch */
static inline int32_t Sensor_read(Sensor const * const me)
{
    return (*me->vptr->read_milliunits)(me);
}

/* Derived "class": embeds `Sensor super` as FIRST member */
typedef struct {
    Sensor super;           /* MUST be first member for safe upcasting! */
    int32_t offset_mc;      /* calibration offset in millidegrees C */
} TempSensor;

static int32_t TempSensor_read_milliunits_(Sensor const * const me)
{
    TempSensor const * const self = (TempSensor const *)me; /* safe downcast inside override */
    int32_t raw_adc = (int32_t)self->super.channel_id * 100; /* placeholder hardware read */
    return raw_adc + self->offset_mc;
}

void TempSensor_ctor(TempSensor * const me, uint16_t channel_id, int32_t offset_mc)
{
    static SensorVtbl const vtbl = {
        .read_milliunits = &TempSensor_read_milliunits_
    };
    Sensor_ctor(&me->super, &vtbl, channel_id);
    me->offset_mc = offset_mc;
}
```
Callers holding `TempSensor ts;` invoke base polymorphic APIs via `Sensor_read(&ts.super)` (or explicit `(Sensor const *)&ts`).

---

## 2. Firmware-Friendly Design by Contract Assertions

Desktop `<assert.h>` expands `__FILE__` paths (wasting kilobytes of Flash string space when repeated hundreds of times) and calls `fprintf` + `abort()`. Firmware Design by Contract defines one compact per-file module string (`FW_DEFINE_MODULE("uart_drv")`) and invokes a custom non-returning fault handler:

```c
#include <stdbool.h>

#if defined(__GNUC__) || defined(__clang__)
#define FW_NORETURN __attribute__((noreturn))
#else
#define FW_NORETURN
#endif

/* Implemented once per board: disable actuators/PWM, log module+line to NVRAM, reset/halt */
FW_NORETURN void fw_on_assert_fault(char const *module, int line);

#define FW_DEFINE_MODULE(name_) static char const s_fw_module_[] = name_

#ifndef FW_NASSERT
    #define FW_ASSERT(expr_) \
        ((expr_) ? (void)0 : fw_on_assert_fault(s_fw_module_, __LINE__))

    /* FW_ALLEGE always evaluates `expr_` even when assertions are compiled out! */
    #define FW_ALLEGE(expr_) FW_ASSERT(expr_)
#else
    #define FW_ASSERT(expr_) ((void)0)
    #define FW_ALLEGE(expr_) ((void)(expr_))
#endif

/* Semantic Design-by-Contract aliases */
#define FW_REQUIRE(precond_)  FW_ASSERT(precond_)  /* Precondition check at entry */
#define FW_ENSURE(postcond_)  FW_ASSERT(postcond_) /* Postcondition check before return */
#define FW_INVARIANT(inv_)    FW_ASSERT(inv_)      /* Class / loop invariant */
#define FW_ERROR()            fw_on_assert_fault(s_fw_module_, __LINE__)
```

**Why `FW_ALLEGE` prevents Heisenbugs:** If an expression has required side effects (`bool ok = hal_init();`), wrapping it in standard `assert(hal_init())` **deletes the call** in `NDEBUG` release builds! Either assign to a `bool` variable first or use `FW_ALLEGE`.
