---
name: c-linear-algebra-blas-lapack
description: >-
  Guides dense linear algebra in C using CBLAS, LAPACKE, OpenBLAS, and macOS
  Accelerate, grounded in computational linear algebra (SML, Roberts SVD-first
  LA, Thulasidas LA4CS): flat 1D row-major vs column-major strides (lda/ldb),
  choosing LU vs Cholesky vs QR vs SVD instead of matrix inversion or RREF,
  condition numbers and regularization, workspace queries, and OpenBLAS thread
  control. Use when writing matrix math, calling BLAS/LAPACK from C, solving
  linear/least-squares/eigen/SVD systems, or debugging leading-dimension bugs.
---

# C Dense Linear Algebra: Matrix Layouts, CBLAS, LAPACKE & OpenBLAS

Production C matrix computing synthesized from **Reference CBLAS & LAPACKE**, **OpenBLAS**, **SML (Qaqish)**, and **SVD-first Computational Linear Algebra (Roberts; Thulasidas; Roman)**.

## Core Numerical & C Layout Principles

### 1. Never Invert Matrices or Use Textbook RREF in Floating-Point
- **Solve, don't invert:** Never compute $A^{-1}$ (`dgetri`) just to multiply $x = A^{-1}b$—factoring $A$ and solving $Ax = b$ (`dgesv` / `dpotrs`) is **2–3x faster** and avoids severe rounding error amplification.
- **Avoid RREF (Gauss-Jordan) on noisy floats:** Small pivot perturbations flip rank decisions catastrophically. Measure numerical rank and conditioning via **Singular Value Decomposition (SVD)**: condition number $\kappa_2(A) = \sigma_{\max} / \sigma_{\min}$ warns that roughly $\log_{10}(\kappa_2(A))$ decimal digits of accuracy are lost (`double` has ~15.9 digits; $\kappa_2 > 10^{12}$ is severely ill-conditioned).
- **Pick the right factorization for your matrix structure:**
  - **Symmetric Positive-Definite (SPD — covariance, Gram $A^T A + \lambda I$, FEM):** Cholesky (`dpotrf` + `dpotrs`) — **half the flops** of LU and no pivoting needed!
  - **General square nonsingular ($n \times n$):** LU with partial pivoting (`dgesv` / `dgetrf` + `dgetrs`).
  - **Overdetermined least squares ($\min \|Ax - b\|_2$, $m > n$):** Householder QR (`dgels`) — avoids squaring the condition number ($\kappa(A^T A) = \kappa(A)^2$!) that plagues normal equations.
  - **Rank-deficient, ill-conditioned, PCA, low-rank compression, or pseudoinverse:** Divide-and-Conquer SVD (`dgesdd` / `dgelsd`) or Tikhonov ridge regularization $(A^T A + \lambda I)x = A^T b$.

### 2. Contiguous 1D Buffers & Leading Dimensions (`lda`)
- **Never represent dense matrices as `double **` (array of row pointers):** Pointer-chasing breaks BLAS/LAPACK ABI compatibility and ruins SIMD/cache prefetching. Allocate a single contiguous `double *data` array of `rows * cols` elements.
- **Master `Order` and Leading Dimension (`ld` = physical stride between adjacent rows or columns):**
  - **`CblasRowMajor` / `LAPACK_ROW_MAJOR` (`m` rows $\times$ `n` cols):** Element $(i, j)$ is at `A[i * lda + j]`, where **`lda >= n`** (number of columns in the parent allocation).
  - **`CblasColMajor` / `LAPACK_COL_MAJOR` (`m` rows $\times$ `n` cols):** Element $(i, j)$ is at `A[j * lda + i]`, where **`lda >= m`** (number of rows in the parent allocation).
- **Critical `LAPACKE` performance secret:** Underlying Fortran LAPACK kernels are column-major. Passing `LAPACK_ROW_MAJOR` to `LAPACKE_*` causes LAPACKE to **`malloc` temporary buffers and transpose your matrices on entry and exit**! For large matrices or tight loops, store matrices in **`LAPACK_COL_MAJOR`** and use `LAPACKE_*_work` with caller-allocated workspace (`lwork = -1` query) for **zero internal `malloc`s**.
- **Guard against in-place aliasing (`SML` rule):** Never pass the same pointer as both input and output (`cblas_dgemm(..., A, ..., B, ..., A, ...)` is illegal UB!).

### 3. OpenBLAS Threading, LP64 vs. ILP64 & Linking
- **Prevent $N^2$ thread explosion:** OpenBLAS is multithreaded internally. If your C application already parallelizes outer work with `pthreads` or OpenMP, call `openblas_set_num_threads(1)` at startup (or set `OPENBLAS_NUM_THREADS=1`) so 16 app threads don't each spawn 16 BLAS threads!
- **LP64 vs. ILP64 ABI:** Standard `cblas.h`/`lapacke.h` (`LP64`) uses 32-bit `int`/`lapack_int` (max dimension/stride $< 2^{31}-1$). Only link `64_` / `ILP64` builds when single matrix dimensions/strides exceed 2 billion, and match headers (`cblas_64.h` / `-DLAPACK_ILP64`) strictly.
- **Check `info` return codes:** On `LAPACKE_*`, `info == 0` is success, `info < 0` means argument `-info` was illegal, and `info > 0` indicates a numerical failure (singular factor $U_{ii} = 0$ in LU, non-positive-definite matrix in Cholesky, or non-convergence in SVD/eigen).

## Build & Verification Commands

```sh
# Linux / Homebrew OpenBLAS + LAPACKE
cc -std=c11 -O3 -Wall -Wextra $(pkg-config --cflags openblas lapacke) linalg.c \
   $(pkg-config --libs lapacke openblas) -lm -o linalg

# macOS native hardware AMX acceleration (zero external install!)
cc -std=c11 -O3 -DACCELERATE_NEW_LAPACK -Wall -Wextra linalg.c \
   -framework Accelerate -o linalg
```

Always verify numerical solves by computing the relative residual $\|Ax - b\|_2 / (\|A\|_F \|x\|_2 + \|b\|_2)$—a valid solve should sit near $O(\varepsilon_{\text{mach}} \cdot \kappa(A))$.

## References
- [Matrix Strides, Submatrix Views, CBLAS & OpenBLAS Guide](./references/matrix-layout-and-cblas.md) — Visual `lda` submatrix slicing, `cblas_dgemm` cheatsheet, OpenBLAS extensions/threading, and a pure-C cache-blocked GEMM fallback.
- [LAPACKE Factorizations, Least Squares, Eigensystems & SVD](./references/lapacke-decompositions-and-svd.md) — Complete C patterns for `dgesv`, `dpotrf`/`dpotrs`, `dgels`, `dsyevd`, `dgesdd`, and `_work` zero-allocation workspace queries.
