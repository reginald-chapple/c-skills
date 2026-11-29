# Matrix Strides (`lda`), CBLAS, OpenBLAS & Pure-C Blocked GEMM

## 1. Understanding `Order` and Leading Dimension (`lda`) Once and For All

Suppose a parent matrix of `M_alloc` rows $\times$ `N_alloc` columns is allocated in a flat 1D array, and you want BLAS to operate on an `m` $\times$ `n` **submatrix** starting at `(row0, col0)`:

| Storage Order | Element `(i, j)` Offset | Submatrix Base Pointer | `lda` Requirement |
| :--- | :--- | :--- | :--- |
| **`CblasRowMajor`** | `i * lda + j` | `&parent[row0 * N_alloc + col0]` | `lda = N_alloc` (**must be `>= n`**) |
| **`CblasColMajor`** | `j * lda + i` | `&parent[col0 * M_alloc + row0]` | `lda = M_alloc` (**must be `>= m`**) |

> **Why `lda` exists:** `lda` is the stride in elements from `(i, j)` to the **next row** (in row-major) or **next column** (in col-major). When operating on a full non-sliced matrix, `lda == n` (row-major) or `lda == m` (col-major).

### `cblas_dgemm` Parameter Cheatsheet ($C \leftarrow \alpha \,\text{op}(A)\,\text{op}(B) + \beta C$)

Where $\text{op}(A)$ is $M \times K$, $\text{op}(B)$ is $K \times N$, and $C$ is $M \times N$:

```c
cblas_dgemm(
    order,      /* CblasRowMajor or CblasColMajor */
    transA,     /* CblasNoTrans, CblasTrans, or CblasConjTrans */
    transB,     /* CblasNoTrans, CblasTrans, or CblasConjTrans */
    M,          /* rows of op(A) and C */
    N,          /* cols of op(B) and C */
    K,          /* cols of op(A) / rows of op(B) (contraction dim) */
    alpha,      /* scalar multiplier on op(A)*op(B) */
    A, lda,     /* RowMajor: lda >= (NoTrans ? K : M) | ColMajor: lda >= (NoTrans ? M : K) */
    B, ldb,     /* RowMajor: ldb >= (NoTrans ? N : K) | ColMajor: ldb >= (NoTrans ? K : N) */
    beta,       /* scalar multiplier on existing C (WARNING: pass 0.0 if C is uninitialized/NaN!) */
    C, ldc      /* RowMajor: ldc >= N                 | ColMajor: ldc >= M */
);
```
*Subtle NaN trap:* In IEEE-754, `0.0 * NaN` is `NaN`, **except** BLAS explicitly specifies that when `beta == 0.0`, `C` need not be initialized and is overwritten directly rather than read! If `beta != 0.0`, `C` **must** be initialized first.

---

## 2. OpenBLAS Runtime & Extension Essentials (`OpenBLAS/docs/`)

- **Thread count control in C:**
  ```c
  /* Call before spawning worker pthreads to prevent thread oversubscription */
  openblas_set_num_threads(1);
  ```
  Environment equivalents: `OPENBLAS_NUM_THREADS=1` (pthreads build), `OMP_NUM_THREADS=1` (OpenMP build), or `OPENBLAS_DEFAULT_NUM_THREADS=1` (either).
- **Useful OpenBLAS C extensions:**
  - `cblas_daxpby(n, alpha, x, incx, beta, y, incy)` -> $y \leftarrow \alpha x + \beta y$ in one pass.
  - `cblas_domatcopy(order, trans, rows, cols, alpha, src, lda, dst, ldb)` -> fast SIMD out-of-place matrix transpose/scale.
  - `cblas_dgemm_batch` / `cblas_dgemm_batch_strided` -> amortizes call overhead across many small matrices (attention heads, batched 3D/robotics transforms).
  - `openblas_set_xerbla(handler)` -> thread-safe callback overriding default error-print behavior on invalid BLAS parameters.

---

## 3. Pure-C Cache-Friendly `i-k-j` Tiled GEMM (Zero-Dependency Fallback)

When building standalone embedded or dependency-free C binaries without BLAS, **never** write naive `i-j-k` triple loops (`B[k * n + j]` strides across rows on every inner step!). Reordering to `i-k-j` (with `restrict` and tile blocking) streams both `B[k, :]` and `C[i, :]` with unit stride so GCC/Clang auto-vectorizes into AVX2 / ARM NEON FMA instructions:

```c
#include <stddef.h>

#define GEMM_TILE 64U

/* Computes C[M x N] += A[M x K] * B[K x N] in row-major order; C must not alias A or B */
void matmul_add_rowmajor(size_t M, size_t N, size_t K,
                         const double *restrict A, size_t lda,
                         const double *restrict B, size_t ldb,
                         double *restrict C, size_t ldc)
{
    for (size_t i0 = 0; i0 < M; i0 += GEMM_TILE) {
        size_t imax = (i0 + GEMM_TILE < M) ? (i0 + GEMM_TILE) : M;
        for (size_t k0 = 0; k0 < K; k0 += GEMM_TILE) {
            size_t kmax = (k0 + GEMM_TILE < K) ? (k0 + GEMM_TILE) : K;
            for (size_t j0 = 0; j0 < N; j0 += GEMM_TILE) {
                size_t jmax = (j0 + GEMM_TILE < N) ? (j0 + GEMM_TILE) : N;

                for (size_t i = i0; i < imax; i++) {
                    double *restrict c_row = &C[i * ldc];
                    for (size_t k = k0; k < kmax; k++) {
                        double a_ik = A[i * lda + k];
                        const double *restrict b_row = &B[k * ldb];
                        for (size_t j = j0; j < jmax; j++) {
                            c_row[j] += a_ik * b_row[j];
                        }
                    }
                }
            }
        }
    }
}
```
