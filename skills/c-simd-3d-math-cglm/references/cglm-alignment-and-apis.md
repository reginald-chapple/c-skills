# `cglm` SIMD Alignment, API Modes, and Metal/SIMD Interop

## 1. Alignment Requirements & Safe Heap Allocation

| `cglm` Type | Underlying C Type | Default Alignment | Unaligned Mode (`CGLM_ALL_UNALIGNED`) |
| :--- | :--- | :---: | :---: |
| `vec2` | `float[2]` | 4 bytes | 4 bytes |
| `vec3` | `float[3]` | 8 bytes (or 4) | 4 bytes |
| `vec4` / `versor` | `float[4]` | **16 bytes** | 4 bytes |
| `mat3` | `vec3[3]` (9 floats) | 4 / 8 bytes | 4 bytes |
| `mat4` | `vec4[4]` (16 floats) | **16 bytes** (**32 bytes** w/ `-mavx`) | 4 bytes |

### Allocating Dynamic Arrays of `mat4` / `vec4` Safely (C11 `aligned_alloc`)
Never use plain `malloc()` for `mat4 *` when `-mavx` (32-byte alignment) or 32-bit targets (8-byte `malloc` alignment) are possible:

```c
#include <cglm/cglm.h>
#include <stdalign.h>
#include <stddef.h>
#include <stdint.h>
#include <stdlib.h>

mat4 *alloc_mat4_array(size_t count)
{
    const size_t align = alignof(mat4);
    if (count == 0 || count > SIZE_MAX / sizeof(mat4)) {
        return NULL;
    }
    size_t bytes = count * sizeof(mat4);
    /* C11 aligned_alloc requires `bytes` to be an integral multiple of `align` */
    size_t rem = bytes % align;
    if (rem != 0) {
        bytes += (align - rem);
    }
    return (mat4 *)aligned_alloc(align, bytes);
}
```
*Passing macro temporaries warning (`troubleshooting.rst`):* Avoid passing compound-literal macros like `GLM_VEC4_ONE` directly as function arguments on compilers (e.g., older MSVC) that drop typedef alignment on stack temporaries; copy into a local `vec4 one = GLM_VEC4_ONE_INIT;` variable instead.

---

## 2. Comparing `cglm`'s Three APIs

| API | Header | Prefix & Types | Best For |
| :--- | :--- | :--- | :--- |
| **Inline Array API** | `<cglm/cglm.h>` | `glm_*` (`vec3`, `mat4`, `versor`) | Maximum C89/C99 portability, zero struct wrapper, direct OpenGL/GLSL array semantics |
| **Inline Struct API** | `<cglm/struct.h>` | `glms_*` (`vec3s`, `mat4s`, `versors`) | Expression chaining (`glms_mat4_mul(P, V)`), `.x/.y/.z` fields, **compile-time `vec3s` vs `vec4s` type safety** |
| **Pre-compiled Call API** | `<cglm/call.h>` | `glmc_*` (links `-lcglm`) | FFI bindings (Python/Rust/Lua/Zig) or reducing binary size in cold paths |

### Mixing Struct API and Array API Seamlessly via `.raw`
```c
#include <cglm/struct.h>

mat4s build_normal_matrix(mat4s model_view)
{
    mat3s upper = glms_mat4_pick3(model_view);
    mat3s inv_t;
    /* Drop down to Array API via `.raw` whenever convenient */
    glm_mat3_inv(upper.raw, inv_t.raw);
    glm_mat3_transpose(inv_t.raw);
    return glms_mat4_ins3(inv_t, glms_mat4_identity());
}
```

---

## 3. Global Build-System Configuration Macros (`opt.rst`)

Define these in CMake (`target_compile_definitions`) or `Makefile` `CPPFLAGS`—**never per-file**:
- `-DCGLM_FORCE_DEPTH_ZERO_TO_ONE`: Switches default camera/projection clipspace Z from OpenGL `[-1, 1]` to **Vulkan / Metal / D3D `[0, 1]`**.
- `-DCGLM_FORCE_LEFT_HANDED`: Switches default coordinate system from right-handed to left-handed.
- `-DCGLM_CLIPSPACE_INCLUDE_ALL`: Exposes all explicit `_rh_no`, `_rh_zo`, `_lh_no`, `_lh_zo` functions simultaneously without changing defaults.
- `-DCGLM_ALL_UNALIGNED`: Uses unaligned SIMD loads/stores everywhere (useful when operating directly on packed network/file structs).
- `-DCGLM_DEFINE_PRINTS`: Keeps `glm_mat4_print` / `glm_vec3_print` active even when `DEBUG` is not defined.

---

## 4. Apple Metal `<simd/simd.h>` Interop (`<cglm/applesimd.h>`)

On macOS/iOS when feeding Metal shader `simd_float4x4` uniform structs, include `<simd/simd.h>` *before* `<cglm/applesimd.h>` and call the explicit conversion helpers (`glm_mat4_applesimd` / `glms_mat4_applesimd`—prefer the explicit functions over the `applesimd(x)` `_Generic` macro, which triggers Clang `-Wunreachable-code-generic-assoc` due to array-to-pointer decay on `mat4`):
```c
#ifdef __APPLE__
#include <simd/simd.h>
#include <cglm/applesimd.h>
/* Array API:  simd_float4x4 metal_m = glm_mat4_applesimd(cglm_m);   */
/* Struct API: simd_float4x4 metal_m = glms_mat4_applesimd(cglm_ms); */
#endif
```
