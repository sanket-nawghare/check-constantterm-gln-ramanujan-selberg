# The classical weight-zero bound

**Prerequisites** · [Principal-level Maass lift](../classical_maass_forms/implementation.md) · [Unramified input to the every-place theorem](../../Ramanujan/unramified_bound/implementation.md) · [Transfers input](../../Functoriality/Transfers/adelic_transfer_comparison/implementation.md)

## Mathematical formulation

Let $N\ge1$ and let $0\ne f$ be a weight-zero Maass cusp eigenfunction on $\Gamma(N)\backslash\mathbb H$ with $\Delta_{\mathbb H}f=\lambda f$. The lift preserves the eigenvalue. The Laplace clause of D states

$$
\mathrm{LapFn}_n(N,c,\phi)\Rightarrow
\exists x\in\mathbb R,\quad c=x,\quad x\ge\frac{n^3-n}{24}.
$$

Substituting $n=2$, $c=\lambda$ and $\phi(g)=f(g\cdot i)$ gives

$$
\lambda\in\mathbb R,\qquad
\lambda\ge\frac{8-2}{24}=\frac14.
$$

For the hyperbolic alternative in G, setting $k=0$ makes $2\le\ell\le|k|$ impossible. The route through D applies directly to principal level and does not require a character law. The lower bound remains conditional here on the upstream spectral theorem.

## Connection to the source

Apply branch D in rank two to the lifted nonzero eigenfunction. The lower bound is $(2^3-2)/24=1/4$, with the same eigenvalue by the Casimir comparison. In the broader hyperbolic statement of G, weight zero also excludes the alternative with $2\leq\ell\leq |k|$, leaving the same lower bound. These routes avoid needing every principal-level eigenfunction to satisfy the rational $\Gamma_0(N)$ character law.

**Sources** · [Branch D inequality](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/Challenge.lean#L4274-L4275) · [Hyperbolic alternative in G](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/Challenge.lean#L30999-L31006) · [Hyperbolic deduction](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/Results/AllFields/ClassicalForms/SelbergBounds.lean#L151-L164) · [Published principal-level statement](https://publications.ias.edu/sites/default/files/Perspectives%20on%20the%20Analytic%20Theory%20of%20L-functions.pdf#page=10)

[Discrepancy record](descrepancies.md)
