# GNU Scientific Library (GSL v2.7) Production Patterns

## 1. Safe Initialization & Zero-Copy `gsl_matrix_view` LU Solve (GSL Ch. 3, 8, 14)

Wraps plain C arrays with `gsl_matrix_view_array` / `gsl_vector_view_array` so only the `gsl_permutation` hits the heap, with `gsl_set_error_handler_off()` preventing unexpected `abort()` calls:

```c
#include <gsl/gsl_errno.h>
#include <gsl/gsl_linalg.h>
#include <gsl/gsl_matrix.h>
#include <gsl/gsl_vector.h>

/* Solves A[n x n] * x = b in-place (overwrites a_data with LU); returns GSL_SUCCESS (0) or error code */
int solve_lu_gsl(size_t n, double *a_data, const double *b_data, double *x_data)
{
    gsl_set_error_handler_off(); /* CRITICAL: return error codes instead of abort() */

    gsl_matrix_view A = gsl_matrix_view_array(a_data, n, n);
    gsl_vector_const_view b = gsl_vector_const_view_array(b_data, n);
    gsl_vector_view x = gsl_vector_view_array(x_data, n);

    gsl_permutation *p = gsl_permutation_alloc(n);
    if (p == NULL) {
        return GSL_ENOMEM;
    }

    int signum = 0;
    int status = gsl_linalg_LU_decomp(&A.matrix, p, &signum);
    if (status == GSL_SUCCESS) {
        status = gsl_linalg_LU_solve(&A.matrix, p, &b.vector, &x.vector);
    }

    gsl_permutation_free(p);
    return status;
}
```

### Slicing Submatrices Without Copying (`tda` Stride — GSL §8.4.5)
- `gsl_matrix_view sub = gsl_matrix_submatrix(M, row0, col0, n_rows, n_cols);`
- `sub.matrix.tda` automatically holds `M->tda` (the physical row stride of parent `M`), so any GSL or `gsl_blas_*` call mutates the exact rectangular window in-place!

---

## 2. 1D Root Finding with Brent's Method (`<gsl/gsl_roots.h>`, GSL Ch. 36)

```c
#include <gsl/gsl_errno.h>
#include <gsl/gsl_math.h>
#include <gsl/gsl_roots.h>

int find_root_brent(double (*fn)(double x, void *params), void *params,
                    double x_lo, double x_hi, double epsabs, double epsrel,
                    size_t max_iter, double *out_root)
{
    gsl_function F = { .function = fn, .params = params };
    const gsl_root_fsolver_type *T = gsl_root_fsolver_brent;
    gsl_root_fsolver *s = gsl_root_fsolver_alloc(T);
    if (s == NULL) {
        return GSL_ENOMEM;
    }

    int status = gsl_root_fsolver_set(s, &F, x_lo, x_hi);
    if (status != GSL_SUCCESS) {
        gsl_root_fsolver_free(s);
        return status; /* e.g., GSL_EINVAL if endpoints do not straddle zero */
    }

    for (size_t iter = 0; iter < max_iter; iter++) {
        status = gsl_root_fsolver_iterate(s);
        if (status != GSL_SUCCESS) {
            break;
        }
        double r = gsl_root_fsolver_root(s);
        double a = gsl_root_fsolver_x_lower(s);
        double b = gsl_root_fsolver_x_upper(s);
        status = gsl_root_test_interval(a, b, epsabs, epsrel);
        if (status == GSL_SUCCESS) {
            *out_root = r;
            break;
        }
        if (status != GSL_CONTINUE) {
            break;
        }
    }

    gsl_root_fsolver_free(s);
    return status;
}
```

---

## 3. Adaptive Quadrature (`QAGS`, GSL Ch. 17) & ODE Driver (`odeiv2`, GSL Ch. 29)

### Adaptive Integration (`gsl_integration_qags`)
1. Allocate reusable workspace once: `gsl_integration_workspace *w = gsl_integration_workspace_alloc(1000);`
2. Integrate `gsl_function F` on `[a, b]` with absolute + relative error tolerances:
   `gsl_integration_qags(&F, a, b, 0.0, 1e-9, 1000, w, &result, &abserr);`
3. Free workspace with `gsl_integration_workspace_free(w)`.

### ODE System Driver (`<gsl/gsl_odeiv2.h>`)
1. Define RHS `int rhs(double t, const double y[], double dydt[], void *params)` returning `GSL_SUCCESS`.
2. Populate `gsl_odeiv2_system sys = { rhs, jacobian_or_null, dim, params };`.
3. Allocate adaptive driver:
   `gsl_odeiv2_driver *d = gsl_odeiv2_driver_alloc_y_new(&sys, gsl_odeiv2_step_rk8pd, h_init, epsabs, epsrel);`
4. Advance `t` toward `t1`: `int status = gsl_odeiv2_driver_apply(d, &t, t1, y);`
5. Always release with `gsl_odeiv2_driver_free(d)`.

---

## 4. Reproducible & Multithreaded Random Number Generation (GSL Ch. 18)

- Never call `gsl_rng_env_setup()` concurrently or share one `gsl_rng *` across threads!
- Allocate one generator per worker thread (`gsl_rng *r = gsl_rng_alloc(gsl_rng_mt19937);`) and seed each worker with a distinct deterministic seed (`gsl_rng_set(r, base_seed + thread_id)`—avoid seed `0` on older LCGs, though `mt19937` maps `0` safely to `4357`).
