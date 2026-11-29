# LAPACKE Decompositions, Least Squares, Eigensystems & SVD

## 1. Routine Selection Quick Map (`<lapacke.h>`)

Prefix conventions: `s` (`float`), `d` (`double`), `c` (`float _Complex`), `z` (`double _Complex`).

| Problem | Matrix Property | Routine | Notes |
| :--- | :--- | :--- | :--- |
| Solve $AX = B$ | Square general ($n \times n$) | `LAPACKE_dgesv` | Overwrites `A` with $L\backslash U$, `B` with $X$; check `info == 0` |
| Solve $AX = B$ (reuse factor) | Square general | `LAPACKE_dgetrf` + `LAPACKE_dgetrs` | Factor once $O(\frac{2}{3}n^3)$, solve each new RHS in $O(n^2)$ |
| Solve $AX = B$ | Symmetric Positive-Definite ($A = A^T \succ 0$) | `LAPACKE_dpotrf` + `LAPACKE_dpotrs` | Cholesky $A = LL^T$ (`'L'`) or $U^T U$ (`'U'`); `info > 0` proves $A \not\succ 0$! |
| Least squares $\min \|Ax - b\|_2$ | Full-rank rectangular ($m \ge n$) | `LAPACKE_dgels` | Householder QR (`trans = 'N'`); `b` (length $\max(m,n)$) overwritten by $x$ |
| Least squares (rank-deficient) | Any $m \times n$ (possibly singular) | `LAPACKE_dgelsd` | Minimum-norm solution via SVD; reports numerical `rank` given `rcond` |
| Eigenvalues & eigenvectors | Real symmetric ($A = A^T$) | `LAPACKE_dsyevd` | Divide-and-conquer; eigenvalues returned ascending in `w[n]` (all real!) |
| Eigenvalues & eigenvectors | General non-symmetric | `LAPACKE_dgeev` | Eigenvalues may be complex conjugate pairs (`wr[n]`, `wi[n]`) |
| Singular Value Decomposition | Any $m \times n$: $A = U \Sigma V^T$ | `LAPACKE_dgesdd` | `jobz = 'S'` computes thin $U$ ($m \times k$) & $V^T$ ($k \times n$), $k=\min(m,n)$; singular values descending in `s[k]` |

---

## 2. SVD Condition Number, Numerical Rank & Pseudoinverse Solve

Following Roberts (*Linear Algebra Reformed*) and Golub & Van Loan, use thin SVD (`LAPACKE_dgesdd` with `'S'`) to diagnose ill-conditioning and solve rank-deficient systems cleanly without forming $A^{-1}$:
- Given $A = U \Sigma V^T$ with singular values $\sigma_0 \ge \sigma_1 \ge \dots \ge \sigma_{k-1} \ge 0$:
  - **2-norm:** $\|A\|_2 = \sigma_0$
  - **Condition number:** $\kappa_2(A) = \sigma_0 / \sigma_{k-1}$ (infinite if $\sigma_{k-1} == 0$)
  - **Numerical rank:** count of $\sigma_i > \text{tol}$, where standard default tolerance is $\text{tol} = \max(m, n) \cdot \varepsilon_{\text{mach}} \cdot \sigma_0$ (`DBL_EPSILON` $\approx 2.22 \times 10^{-16}$).
  - **Truncated SVD / Moore-Penrose solve** ($x^+ = V \Sigma^+ U^T b$): project $y = U^T b$, scale $y_i \leftarrow ( \sigma_i > \text{tol} ) ? (y_i / \sigma_i) : 0$, and reconstruct $x = V y$ (or for **Tikhonov ridge regularization** with parameter $\lambda > 0$, use smooth filter $\frac{\sigma_i}{\sigma_i^2 + \lambda} y_i$).

```c
#include <float.h>
#include <lapacke.h>
#include <stddef.h>

/* Compute thin SVD of column-major A[m x n] (overwritten!), returning condition number in *out_cond */
int svd_thin_colmajor(lapack_int m, lapack_int n, double *A, lapack_int lda,
                      double *s, double *U, lapack_int ldu,
                      double *VT, lapack_int ldvt,
                      lapack_int *out_rank, double *out_cond)
{
    lapack_int k = (m < n) ? m : n;
    lapack_int info = LAPACKE_dgesdd(LAPACK_COL_MAJOR, 'S', m, n, A, lda, s, U, ldu, VT, ldvt);
    if (info != 0) {
        return (int)info;
    }

    double max_mn = (double)((m > n) ? m : n);
    double tol = max_mn * DBL_EPSILON * s[0];
    lapack_int rank = 0;
    for (lapack_int i = 0; i < k; i++) {
        if (s[i] > tol) {
            rank++;
        }
    }
    *out_rank = rank;
    *out_cond = (k > 0 && s[k - 1] > 0.0) ? (s[0] / s[k - 1]) : (1.0 / 0.0);
    return 0;
}
```

---

## 3. Zero-Allocation Hot Loops: `LAPACKE_*_work` Workspace Query

High-level `LAPACKE_dgesdd` allocates and frees scratch arrays internally on every call. In real-time loops or multithreaded workers, call the middle-level `_work` variant with `lwork = -1` **once** during initialization to query the optimal workspace size, allocate scratch buffers once, and reuse them across thousands of calls:

```c
#include <lapacke.h>
#include <stdlib.h>

int query_and_alloc_qr_work(lapack_int m, lapack_int n, double **out_work, lapack_int *out_lwork)
{
    double work_query = 0.0;
    /* Pass lwork = -1: LAPACK computes optimal block-tuned workspace size in work_query */
    lapack_int info = LAPACKE_dgeqrf_work(LAPACK_COL_MAJOR, m, n, NULL, m, NULL, &work_query, -1);
    if (info != 0) {
        return -1;
    }
    lapack_int lwork = (lapack_int)work_query;
    if (lwork < 1) {
        lwork = 1;
    }
    double *work = malloc((size_t)lwork * sizeof(*work));
    if (work == NULL) {
        return -1;
    }
    *out_work = work;
    *out_lwork = lwork;
    return 0;
}
```
