# Discrepancy record · Lift of principal-level Maass forms

[Mathematical reconstruction](implementation.md)

**Bridge checked for D.** SEL-LEVEL-01, inherited from the level comparison, blocks direct use of G’s rational character dictionary for all such forms, but the D lift has the required domain.

## Mathematical check

Let $n(x)$ denote upper unipotent translation and $g\cdot i=x_0+iy_0$. For every $\sigma\in\mathrm{SL}_2(\mathbb Z)$, normality gives $\sigma n(N)\sigma^{-1}\in\Gamma(N)$. For the lift $\phi(g)=f(g\cdot i)$ the required constant term is

$$
\int_0^N\phi(\sigma n(x)g)\,dx
=\int_{x_0}^{x_0+N} f(\sigma\cdot(u+iy_0))\,du=0.
$$

The cusp width divides $N$. The identity $\Delta_G\phi(g)=(\Delta_{\mathbb H}f)(g\cdot i)$ preserves the eigenvalue, and transitivity preserves nonvanishing. This checks D directly even when $f(z+1)\ne f(z)$. The [character projection](../principal_congruence_levels/descrepancies.md#mathematical-check) is a separate way to preserve the eigenvalue using a different function.

**Effect on later steps** · Supplies the passage from D’s formal inequality to the published weight-zero spectral bound. It does not independently establish the upstream proof of D.

**Prerequisite records** · [Level and cusp-width comparison](../principal_congruence_levels/descrepancies.md) · [Rank-two Casimir identity](../casimir_laplacian/descrepancies.md)

**Verification scope** · Mathematical and pinned-source comparison. Lean was not rerun.
