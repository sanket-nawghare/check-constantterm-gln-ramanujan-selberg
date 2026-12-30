# Principal congruence levels

**Prerequisites** · [Congruence subgroup invariance and counterexample](../congruence_subgroup_invariance/implementation.md)

## Mathematical formulation

Let $\Gamma(N)\subseteq\Gamma\subseteq\mathrm{SL}_2(\mathbb Z)$ and let $p$ be the induced map from the principal-level quotient to $\Gamma\backslash\mathbb H$. Pullback preserves the differential equation,

$$
\Delta_{\mathbb H}(f\circ p)=(\Delta_{\mathbb H}f)\circ p=\lambda(f\circ p).
$$

In a cusp coordinate given by $\sigma\in\mathrm{SL}_2(\mathbb Z)$ write $F_y(x)=f(\sigma(x+iy))$. The translation period subgroup contains $N\mathbb Z$ by normality of $\Gamma(N)$. Its positive generator $h$ divides $N$, so

$$
\int_0^N F_y(x)\,dx=\frac Nh\int_0^h F_y(x)\,dx=0.
$$

Surjectivity of $p$ preserves nonvanishing. Thus a principal-level bound applies to the original eigenvalue.

## Connection to the source

For $\Gamma(N)$ the entrywise condition in Lean is $N\mid(\gamma-I)_{ab}$. A cusp form for any congruence subgroup restricts to a cusp form on a principal-level finite cover with the same eigenvalue. At each cusp, the larger translation interval on the cover is a whole number of copies of the original interval, which preserves the zero average. Branch D therefore has the required level quantifier. Branch G’s rational comparison instead requires a $\Gamma_0(N)$ character law.

**Sources** · [Principal-level predicate](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/Challenge.lean#L4164-L4173) · [Rational Gamma0 predicate](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/Challenge.lean#L31107-L31123) · [Principal-level formulation](https://publications.ias.edu/sites/default/files/Perspectives%20on%20the%20Analytic%20Theory%20of%20L-functions.pdf#page=10)

[Discrepancy record](descrepancies.md)
