# Discrepancy record · Congruence subgroup invariance

[Mathematical reconstruction and counterexample](implementation.md)

## SEL-LEVEL-01 · The two invariance hypotheses cover different forms

**Confirmed mismatch of scope.** The rational comparison in branch G starts from `IsMaassForm 0 χ μ f`, which requires `Gamma0 N` equivariance with a Dirichlet character. The published claim includes all weight-zero cusp eigenfunctions at principal levels. The reconstruction gives a principal-level eigenfunction excluded by the rational predicate at every level because translation by one changes the function. [Rational predicate](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/Challenge.lean#L31107-L31112) · [Comparison field](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/Challenge.lean#L31119-L31123) · [Published claim](https://publications.ias.edu/sites/default/files/Perspectives%20on%20the%20Analytic%20Theory%20of%20L-functions.pdf#page=10)

## Mathematical check

For $N\ge1$ let $V_N(\lambda)$ denote the weight-zero cuspidal $\lambda$-eigenspace for $\Gamma(N)$ and $W_{N,\chi}(\lambda)$ the one with character $\chi(d)$ on $\Gamma_0(N)$. Restriction gives $W_{N,\chi}(\lambda)\subseteq V_N(\lambda)$ since $d\equiv1\pmod N$ on $\Gamma(N)$. Every character space is fixed by $T:z\mapsto z+1$.

Take a level-one cusp eigenfunction $f$ with a nonzero Fourier coefficient $a_m(y)$ for $m\ne0$, choose a prime $p\nmid m$, and put $g(z)=f(z/p)$. The [conjugation and cusp check](implementation.md#the-reverse-implication-fails) places $g$ in $V_p(\lambda)$. Its period-$p$ coefficient satisfies

$$
\frac1p\int_0^p g(x+ipy)e^{-2\pi i mx/p}\,dx=a_m(y)\ne0.
$$

If $g$ were fixed by $T$, splitting this integral into $p$ unit intervals would give a factor $\sum_{j=0}^{p-1}e^{-2\pi i mj/p}=0$. Hence

$$
g\in V_p(\lambda),\qquad g\notin\bigcup_{M,\chi}W_{M,\chi}(\lambda).
$$

This separates individual functions. The [level-change argument](../principal_congruence_levels/descrepancies.md#mathematical-check) shows that the same eigenvalue can occur on another function satisfying a character law.

**Effect on the parent and final assembly.** This blocks directly substituting an arbitrary principal-level eigenfunction into G’s rational comparison. The counterexample concerns the input to G’s rational comparison and makes no claim about its Laplace eigenvalue relative to the bound. D uses a distinct principal-level predicate. The [classical Maass lift](../classical_maass_forms/implementation.md) verifies that a classical principal-level eigenfunction gives a rank-two `LapFn` with the same eigenvalue, including the cusp condition and Laplacian normalization. The [assembly assessment](../../Assembly/ramanujan_selberg/descrepancies.md) records the effect on the final claim. [D’s principal congruence invariance](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/Challenge.lean#L4166-L4171) · [D’s eigenfunction predicate](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/Challenge.lean#L4231-L4235)

**Verification scope** · Mathematical counterexample to the reverse coverage implication. The linked lift supplies the comparison for D’s statement. The upstream proof of D has its own open items.
