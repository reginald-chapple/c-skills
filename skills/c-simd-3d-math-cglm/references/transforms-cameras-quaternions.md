# 3D Transforms, Cameras, Clipspaces, Quaternions & Culling (`cglm`)

## 1. Complete TRS Model + Camera View + Vulkan/Metal `[0, 1]` MVP Pipeline

Demonstrates clean Struct API chaining, radian conversion, quaternion rotation, and explicit `_rh_zo` `[0, 1]` depth projection:

```c
#define CGLM_CLIPSPACE_INCLUDE_ALL
#include <cglm/struct.h>

typedef struct {
    vec3s position;
    versors rotation; /* [x, y, z, w] unit quaternion */
    vec3s scale;
} Transform3D;

mat4s compute_mvp_vulkan(const Transform3D *t,
                         vec3s cam_eye, vec3s cam_target,
                         float fov_deg, float aspect, float near_z, float far_z)
{
    /* 1. Model matrix: M = T * R * S (scales mesh first, rotates, then translates) */
    mat4s model = glms_translate_make(t->position);
    model = glms_quat_rotate(model, t->rotation);
    model = glms_scale(model, t->scale);

    /* 2. Right-handed [0, 1]-clipspace View matrix */
    vec3s world_up = { { 0.0f, 1.0f, 0.0f } };
    mat4s view = glms_lookat_rh_zo(cam_eye, cam_target, world_up);

    /* 3. Right-handed [0, 1] depth Perspective matrix (Metal / Vulkan / WebGPU) */
    mat4s proj = glms_perspective_rh_zo(glm_rad(fov_deg), aspect, near_z, far_z);

    /* Vulkan clip-space has +Y pointing down; flip row 1, col 1 for Vulkan only */
    proj.col[1].y *= -1.0f;

    return glms_mat4_mulN((mat4s *[]){ &proj, &view, &model }, 3);
}
```
*Depth-buffer precision tip (`cam.rst`):* Never set `near_z` tiny like `0.0001f` with `far_z = 100000.0f` in 32-bit `float` perspective matrices—`far / near` ratios above $10^4$ destroy depth precision and cause severe Z-fighting (use `[0, 1]` depth + reverse-Z or `glm_perspective_infinite` for large worlds).

---

## 2. Quaternion (`versor`) Recipes & Pitfalls (`<cglm/quat.h>`)

- **Component order (`[x, y, z, w]`):**
  - `q[0] = x`, `q[1] = y`, `q[2] = z` (imaginary vector $\hat{u}\sin(\theta/2)$), **`q[3] = w`** (real scalar $\cos(\theta/2)$).
  - Use `glm_quat_init(q, x, y, z, w)` or `glm_quatv(q, angle_rad, axis_vec3)` (which normalizes `axis` automatically!).
- **Rotating a vector directly without building a `mat4`:**
  ```c
  /* Fast quaternion-vector rotation: dest = q * v * q^-1 */
  glm_quat_rotatev(q, v, dest);
  ```
- **Interpolating rotations (`nlerp` vs. `slerp`):**
  - `glm_quat_nlerp(q_from, q_to, t, q_out)` — normalized linear interpolation: fast, shortest-path aware, ideal for high-rate keyframe animation ticks.
  - `glm_quat_slerp(q_from, q_to, t, q_out)` — exact constant angular velocity spherical interpolation.
- **Preventing drift:** Repeatedly multiplying delta rotations (`glm_quat_mul(q, dq, q)`) accumulates `float` rounding error that introduces shear/scale—call `glm_quat_normalize(q)` periodically.

---

## 3. Frustum Culling & Ray Picking (`<cglm/frustum.h>`, `<cglm/box.h>`, `<cglm/ray.h>`)

### View-Frustum AABB Culling in 4 Lines
Extract the 6 frustum planes from `VP = Proj * View` once per frame, then cull world-space Axis-Aligned Bounding Boxes (`vec3 box[2] = { min_pt, max_pt }`) via SIMD:

```c
#include <cglm/cglm.h>
#include <stdbool.h>

bool is_aabb_visible(mat4 view_proj, vec3 aabb[2])
{
    vec4 planes[6];
    glm_frustum_planes(view_proj, planes);
    return glm_aabb_frustum(aabb, planes);
}
```

### Möller–Trumbore Ray-Triangle Intersection & Unproject
- Convert mouse pixel `(mx, my)` into a world-space ray by unprojecting `(mx, win_h - my, 0.0f)` and `(mx, win_h - my, 1.0f)` via `glm_unprojecti(win_pos, inv_vp, viewport_vec4, world_pt)` (`inv_vp` pre-inverted once with `glm_mat4_inv`).
- Test ray against triangles with `glm_ray_triangle(origin, direction, v0, v1, v2, &hit_distance)`.
