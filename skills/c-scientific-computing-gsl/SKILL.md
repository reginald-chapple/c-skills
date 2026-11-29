---
name: c-scientific-computing-gsl
description: >-
  Guides IEEE-754 floating-point numerical stability in C (catastrophic
  cancellation, Kahan/Neumaier summation, Welford variance, logsumexp, C99
  math.h helpers) and scientific computing with the GNU Scientific Library
  (GSL v2.7: disabling default abort handler, zero-copy gsl_matrix_view slices,
  root finding, QAGS quadrature, ODE ivp solvers, nonlinear least squares, and
  scientific RNGs). Use when writing numerical algorithms, physics/engineering
  simulations, statistical routines, or GSL programs in C.
---

# C Numerical Stability & Scientific Computing (IEEE-754 + GSL)

Floating-point accuracy idioms and GNU Scientific Library (**GSL Release 2.7**) workflows distilled from `gsl-ref.pdf` and classic numerical analysis.

## Core Numerical & GSL Rules

### 1. IEEE-754 Floating-Point Stability in C
- **Guard against catastrophic cancellation:** Subtracting two nearly equal floating-point numbers destroys leading significant bits:
  - **Quadratic roots ($ax^2 + bx + c = 0$):** Never compute both roots with $(-b \pm \sqrt{b^2 - 4ac}) / (2a)$ when $b^2 \gg |4ac|$—compute the sign-matched root $q = -\frac{1}{2}(b + \operatorname{copysign}(\sqrt{b^2 - 4ac}, b))$, then $x_1 = q / a$ and $x_2 = c / q$!
  - **Sample variance:** Never use the textbook two-term pass $\sum x_i^2 - \frac{1}{n}(\sum x_i)^2$ (can even go negative due to cancellation!)—use **Welford's single-pass recurrence**.
  - **Use C99 `<math.h>` cancellation/overflow-safe primitives:** `log1p(x)` for $\ln(1+x)$ near $0$, `expm1(x)` for $e^x - 1$ near $0$, `hypot(x, y)` for $\sqrt{x^2 + y^2}$ without $x^2$ overflow/underflow, and `fma(a, b, c)` for single-rounding $ab + c$.
- **Compensated summation:** Summing millions of `double`s in a naive `sum += x[i]` loop loses $O(N \varepsilon_{\text{mach}})$ accuracy; **Kahan / Neumaier compensated summation** keeps error at $O(\varepsilon_{\text{mach}})$ independent of $N$!
- **Propagate & check `NaN` / `Inf`:** Note `NaN != NaN` is always `true`; validate inputs and solver outputs with `isfinite(x)` (`<math.h>`). Never enable `-ffast-math` in code that relies on `isnan()`, `isfinite()`, signed zero, or compensated summation (`-ffast-math` algebraically optimizes away Kahan's compensation term!).

### 2. Critical GSL Production Rules (GSL Manual Ch. 2–3, 8)
- **Rule #1 — Disable GSL's default `abort()` error handler at startup (GSL §3.3):**
  - By default, **any** GSL runtime error (including normal non-convergence or domain errors!) prints a message and calls `abort()`!
  - Always call **`gsl_set_error_handler_off();`** in `main()` (or library init) and check `int status = gsl_...(); if (status != GSL_SUCCESS)` using `gsl_strerror(status)`.
- **Link an optimized CBLAS instead of `-lgslcblas` (GSL §2.2):**
  - GSL ships a basic reference `-lgslcblas`, but allows drop-in replacement at link time with OpenBLAS or Apple Accelerate:
    ```sh
    # Linux (OpenBLAS replaces -lgslcblas!)
    cc -std=c11 -O2 sim.c -lgsl -lopenblas -lm -o sim
    ```
- **Use `gsl_matrix_view` / `gsl_vector_view` for zero-copy C array interop (GSL §8.4.5):**
  - Wrap existing stack/heap/mmap `double[]` arrays via `gsl_matrix_view_array(buf, rows, cols)` or `gsl_matrix_view_array_with_tda(buf, rows, cols, physical_row_stride)` (`tda` = GSL's row-major leading dimension). Views live on the stack and require **zero `free` calls**.
- **Bounds checking toggle:** Compile with `-DGSL_RANGE_CHECK_OFF` (alongside `-DHAVE_INLINE`) only in profiled release hot paths after testing thoroughly with GSL's default range checks enabled.

### 3. Choosing the Right GSL Numerical Solver

| Domain | Header | Recommended GSL Solver | Why |
| :--- | :--- | :--- | :--- |
| 1D Root Finding ($f(x) = 0$) | `<gsl/gsl_roots.h>` | `gsl_root_fsolver_brent` | Combines bisection safety with inverse quadratic speed; requires no derivatives |
| 1D Numerical Integration | `<gsl/gsl_integration.h>` | `gsl_integration_qags` (`qagi` for $\pm\infty$) | Gauss-Kronrod adaptive quadrature with Wynn $\epsilon$-extrapolation; handles integrable singularities |
| ODE Initial Value Problems | `<gsl/gsl_odeiv2.h>` | `gsl_odeiv2_step_rk8pd` (non-stiff) / `msbdf` (stiff) | Adaptive step control; stiff chemical/circuit ODEs require implicit `msbdf`/`bsimp` + Jacobian |
| Nonlinear Least Squares | `<gsl/gsl_multifit_nlinear.h>` | Levenberg-Marquardt (`gsl_multifit_nlinear_trust`) | Robust trust-region curve fitting with analytic or finite-difference Jacobians |
| Scientific RNGs | `<gsl/gsl_rng.h>` | `gsl_rng_mt19937` / `gsl_rng_ranlxs2` | Reproducible, uncorrelated streams; allocate **one `gsl_rng *` per thread** (never share across threads without locking) |

## Verification Workflow

```sh
# Compile numerical C without -ffast-math so IEEE-754 & compensated math stay exact!
cc -std=c11 -O2 -Wall -Wextra -Wpedantic -Wfloat-equal -Wdouble-promotion \
   $(pkg-config --cflags gsl 2>/dev/null) solver.c \
   $(pkg-config --libs gsl 2>/dev/null || echo "-lm") -o solver
```

## References
- [Pure-C Floating-Point Stability Recipes](./references/floating-point-stability-idioms.md) — Compile-verified Neumaier compensated sum, cancellation-free quadratic roots, Welford online mean/variance, `logsumexp`, and Brent-style hybrid tolerances.
- [GSL Zero-Copy Views, Root Finding, Quadrature & ODE Blueprints](./references/gsl-views-solvers-and-odes.md) — Production `gsl_set_error_handler_off()` patterns for matrix views, Brent roots, `QAGS` integration, `odeiv2` systems, and thread-safe `gsl_rng`.
