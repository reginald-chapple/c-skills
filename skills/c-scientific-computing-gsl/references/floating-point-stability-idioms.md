# Pure-C IEEE-754 Numerical Stability Recipes

*Important compiler note:* Compile this file with `-O2` or `-O3`, **never `-ffast-math` / `-funsafe-math-optimizations`**, which violates IEEE-754 associativity and optimizes compensated-summation residuals to zero!

## 1. Neumaier Compensated Summation ($O(\varepsilon)$ Error Across Millions of Terms)

Improves classic Kahan summation to remain accurate even when a subsequent term `x[i]` is larger in magnitude than the running `sum`:

```c
#include <float.h>
#include <math.h>
#include <stdbool.h>
#include <stddef.h>

double sum_neumaier(const double *x, size_t n)
{
    double sum = 0.0;
    double c = 0.0; /* running compensation for lost low-order bits */

    for (size_t i = 0; i < n; i++) {
        double t = sum + x[i];
        if (fabs(sum) >= fabs(x[i])) {
            c += (sum - t) + x[i];
        } else {
            c += (x[i] - t) + sum;
        }
        sum = t;
    }
    return sum + c;
}
```

---

## 2. Cancellation-Free Real Quadratic Solver ($ax^2 + bx + c = 0$)

Avoids subtracting $-b$ and $\sqrt{b^2 - 4ac}$ when they have the same sign:

```c
/* Returns number of real roots (0, 1, or 2), ordered r1 <= r2 */
int solve_quadratic_real(double a, double b, double c, double *r1, double *r2)
{
    if (a == 0.0) {
        if (b == 0.0) {
            return 0;
        }
        *r1 = *r2 = -c / b;
        return 1;
    }

    double disc = fma(b, b, -4.0 * a * c);
    if (disc < 0.0) {
        return 0;
    }
    if (disc == 0.0) {
        *r1 = *r2 = -0.5 * b / a;
        return 1;
    }

    double q = -0.5 * (b + copysign(sqrt(disc), b));
    double x1 = q / a;
    double x2 = c / q;
    if (x1 > x2) {
        double tmp = x1;
        x1 = x2;
        x2 = tmp;
    }
    *r1 = x1;
    *r2 = x2;
    return 2;
}
```

---

## 3. Welford's Single-Pass Online Mean & Variance

Immune to the catastrophic cancellation of $\mathbb{E}[X^2] - (\mathbb{E}[X])^2$ when mean $\mu \gg \sigma$:

```c
typedef struct {
    size_t count;
    double mean;
    double m2;
} WelfordStats;

void welford_push(WelfordStats *st, double x)
{
    st->count++;
    double delta = x - st->mean;
    st->mean += delta / (double)st->count;
    double delta2 = x - st->mean;
    st->m2 += delta * delta2;
}

double welford_sample_variance(const WelfordStats *st)
{
    return (st->count > 1U) ? (st->m2 / (double)(st->count - 1U)) : 0.0;
}
```

---

## 4. Overflow/Underflow-Safe `logsumexp` ($\ln \sum_{i=0}^{n-1} e^{x_i}$)

Essential in log-likelihoods, Bayesian inference, and softmax layers where raw `exp(1000.0)` overflows to `INFINITY` and `exp(-1000.0)` underflows to `0.0`:

```c
double logsumexp(const double *x, size_t n)
{
    if (n == 0) {
        return -INFINITY;
    }
    double max_x = x[0];
    for (size_t i = 1; i < n; i++) {
        if (x[i] > max_x) {
            max_x = x[i];
        }
    }
    if (!isfinite(max_x)) {
        return max_x;
    }

    double sum = 0.0;
    for (size_t i = 0; i < n; i++) {
        sum += exp(x[i] - max_x);
    }
    return max_x + log1p(sum - 1.0 + 0.0); /* or max_x + log(sum) since sum >= 1.0 */
}
```
*(Note: since at least one term equals `exp(0.0) == 1.0`, `sum >= 1.0`, so `max_x + log(sum)` never takes `log(0)` and is completely free of underflow/overflow!)*
