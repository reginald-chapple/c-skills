---
name: c-simd-3d-math-cglm
description: >-
  Guides SIMD-accelerated 2D/3D graphics, simulation, and robotics math in C
  using cglm (OpenGL Mathematics for C): 16/32-byte SIMD alignment rules, Array
  API (glm_*) vs type-safe Struct API (glms_*), column-major m[col][row] layout,
  TRS affine transform ordering, OpenGL [-1,1] vs Vulkan/Metal [0,1] clipspaces,
  [x,y,z,w] quaternions, frustum/AABB culling, and Apple simd interop. Use when
  writing 3D engines, games, physics/robotics transforms, OpenGL/Vulkan/Metal C
  renderers, or debugging cglm alignment crashes and transform bugs.
---

# C SIMD 3D Graphics, Robotics & Game Math (`cglm`)

High-performance SSE / AVX / ARM NEON / WASM SIMD 3D math in C distilled from the official **`cglm`** documentation and headers (MIT License).

> **Scope Distinction:** Use **`c-simd-3d-math-cglm`** for fixed-size 2D/3D/4D vectors, `mat3`/`mat4` transforms, cameras, frustums, rays, and quaternions (`float` SIMD). Use **`c-linear-algebra-blas-lapack`** for general $M \times N$ dense matrices, linear solvers, eigensystems, and SVD.

## Critical `cglm` Rules & Gotchas

### 1. Column-Major Layout (`m[col][row]`) & SIMD Alignment
- **Column-major indexing:** `mat4` is `typedef vec4 mat4[4]`—an array of **4 column vectors**, so **`m[col][row]`** accesses column `col`, row `row` (`m[3][0..2]` holds translation $t_x, t_y, t_z$). Pass `m[0]` (or `m` / `ms.raw`) directly to OpenGL/Vulkan/Metal uniform buffers without transposing.
- **16-byte / 32-byte SIMD alignment requirement:**
  - `vec4`, `versor` (quaternion), and `mat4` require **16-byte alignment** (`mat4` requires **32-byte alignment** when compiled with `-mavx`!).
  - **Heap allocation trap:** Standard `malloc()` only guarantees `max_align_t` (often 8 bytes on 32-bit, or 16 bytes on 64-bit—which still crashes 32-byte AVX `mat4`!). Allocate dynamic `mat4`/`vec4` arrays with C11 `aligned_alloc(_Alignof(mat4), size)` (where `size` is a multiple of alignment) or `posix_memalign`, **or** define `CGLM_ALL_UNALIGNED` globally.
  - **ABI consistency rule:** Set config macros (`CGLM_ALL_UNALIGNED`, `CGLM_FORCE_DEPTH_ZERO_TO_ONE`, `CGLM_FORCE_LEFT_HANDED`, `-mavx`) in your **build system** (`CFLAGS` / CMake) across *every* translation unit and linked library—never before a single `#include`.

### 2. Choosing Array API (`glm_*`) vs. Struct API (`glms_*`)
- **Inline Array API (`#include <cglm/cglm.h>`):**Mutates destination via out-parameter (`glm_mat4_mul(m1, m2, dest);` — safe even when `dest` aliases `m1` or `m2`!).
  - **Silent memory-corruption trap:** Because array parameters decay to `float *`, passing a `vec3` (12 bytes) to `glm_vec4_zero(v)` or `glm_vec4_normalize(v)` compiles without warning on some setups and **overwrites 4 bytes past the stack variable**! Read function prefixes (`glm_vec3_*` vs `glm_vec4_*`) carefully.
- **Inline Struct API (`#include <cglm/struct.h>`):** Value-semantic types (`vec3s`, `vec4s`, `mat4s`, `versors`) with `.x/.y/.z/.w` unions, `.raw` array bridge, and **full C compile-time type checking**:
  ```c
  mat4s mvp = glms_mat4_mul(proj, glms_mat4_mul(view, model));
  ```

### 3. Transform Multiplication Order (`T * R * S`) & `-ed` Post-Transforms
- **`_make` vs. accumulating functions:** `glm_translate_make(m, t)` initializes `m` from scratch; `glm_translate(m, t)` mutates an **already-initialized** matrix (initialize `m` with `GLM_MAT4_IDENTITY_INIT` or `glm_mat4_identity(m)` first!).
- **Standard TRS model matrix order:** `glm_translate`, `glm_rotate`, and `glm_scale` **right-multiply** ($M \leftarrow M \cdot T_{\text{new}}$). To scale a mesh first, rotate it second, and place it in world space third ($M = T \cdot R \cdot S$), call in **T -> R -> S** order:
  ```c
  mat4 model = GLM_MAT4_IDENTITY_INIT;
  glm_translate(model, pos);          /* 1. M = I * T     */
  glm_quat_rotate(model, rot, model); /* 2. M = T * R     */
  glm_scale(model, scale);            /* 3. M = T * R * S */
  ```
- **Post-transforms (`glm_translated`, `glm_rotated`, `glm_scaled`):** Left-multiply ($M \leftarrow T_{\text{new}} \cdot M$), appending a world-space offset *after* existing transforms.

### 4. Clipspace (`OpenGL` vs. `Vulkan` / `Metal`) & Quaternions (`[x, y, z, w]`)
- **Graphics API clipspace:** Default `cglm` targets OpenGL (`RH`, depth `[-1, 1]`). For **Vulkan, Metal, WebGPU, or D3D12** (`[0, 1]` depth), define `-DCGLM_FORCE_DEPTH_ZERO_TO_ONE` in build flags (or define `CGLM_CLIPSPACE_INCLUDE_ALL` and call `_rh_zo` / `_lh_zo` explicitly; flip `proj[1][1] *= -1.0f` for Vulkan's inverted Y).
- **Quaternion layout is `[x, y, z, w]` (`w` = real scalar at index `3`!):** Identity is `GLM_QUAT_IDENTITY_INIT` (`{0.0f, 0.0f, 0.0f, 1.0f}`). Reorder `[w, x, y, z]` quaternions from external formats (e.g., Blender/Eigen) on import! Always pass angles in **radians** (`glm_rad(deg_f)`).

## Build & Verification Commands

```sh
# Header-only inline usage: needs only -I<cglm/include> and -lm!
cc -std=c11 -O3 -Wall -Wextra -Wpedantic -Iinclude render_math.c -lm -o render_math
```

## References
- [`cglm` Alignment, Dynamic Allocation, Struct API & Apple SIMD Bridge](./references/cglm-alignment-and-apis.md) — Safe `aligned_alloc` patterns, Array vs. Struct API comparison, config macros, and macOS Metal `<simd/simd.h>` conversion.
- [3D Transforms, Cameras, Clipspaces, Quaternions & Ray/Frustum Culling](./references/transforms-cameras-quaternions.md) — Compile-verified TRS + camera MVP pipeline, Vulkan/Metal `[0,1]` depth setup, quaternion slerp/look-at, and AABB/frustum culling.
