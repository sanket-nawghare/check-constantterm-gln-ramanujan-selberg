# Congruence subgroup invariance

**Part** · Branches D and G

## Mathematical formulation

Let $V_N$ be the space of weight-zero Maass cusp forms invariant under $\Gamma(N)$ and $W_{N,\chi}$ the space with the $\Gamma_0(N)$ character law. For a fixed level,

$$
\gamma\in\Gamma(N)\ \Longrightarrow\ d\equiv1\pmod N
\ \Longrightarrow\ f(\gamma z)=\chi(d)f(z)=f(z)
\quad(f\in W_{N,\chi}).
$$

Thus $W_{N,\chi}\subseteq V_N$. The example below proves a stronger failure of the converse. For $g(z)=f(z/p)$ its period-$p$ Fourier coefficient is

$$
\frac1p\int_0^p g(x+ipy_0)e^{-2\pi i mx/p}\,dx
=\int_0^1 f(u+iy_0)e^{-2\pi i mu}\,du\ne0.
$$

If $g$ had period one, splitting into unit intervals would introduce the factor $\sum_{r=0}^{p-1}e^{-2\pi i mr/p}=0$. Hence $g\in V_p$ but $g\notin\bigcup_{N,\chi}W_{N,\chi}$. This tests the transformation law only.

## Connection to the source

This leaf compares the classical invariance hypotheses before any Laplacian or adelic comparison. For $N\geq1$, write
$$
\Gamma(N)=\left\{\gamma\in\mathrm{SL}_2(\mathbb Z):\gamma\equiv I\bmod N\right\},
\qquad
\Gamma_0(N)=\left\{\begin{pmatrix}a&b\\c&d\end{pmatrix}\in\mathrm{SL}_2(\mathbb Z):c\equiv0\bmod N\right\}.
$$
The published principal-level Selberg statement applies to every weight-zero Maass cusp eigenfunction on $\Gamma(N)\backslash\mathbb H$. The group-side predicate in D explicitly uses principal congruence invariance. The explicit rational upper-half-plane predicate used in the comparison in G instead requires $f(\gamma z)=\chi(d)f(z)$ on $\Gamma_0(N)$ at weight zero. A form satisfying that law is invariant on $\Gamma(N)$, because $d\equiv1\bmod N$ there. [Published principal-level formulation](https://publications.ias.edu/sites/default/files/Perspectives%20on%20the%20Analytic%20Theory%20of%20L-functions.pdf#page=10) · [D’s principal-level predicate](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/Challenge.lean#L4166-L4173) · [G’s rational predicate and comparison](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/Challenge.lean#L31107-L31123)

## The reverse implication fails

Choose a nonzero weight-zero Maass cusp eigenfunction $f$ for $\mathrm{SL}_2(\mathbb Z)$. Such functions exist by Selberg’s Weyl law. Since its constant Fourier coefficient is zero, there is a height $y_0>0$ and a frequency $m\ne0$ for which the $m$-th coefficient of $x\mapsto f(x+iy_0)$ is nonzero. Choose a prime $p$ not dividing $m$, and set $g(z)=f(z/p)$. [Weyl law and the level-one spectrum](https://sites.math.rutgers.edu/~sdmiller/sl3/sl3spectrum.pdf#page=7) · [Weight-zero Maass Fourier expansion and cusp conditions](https://aimath.org/~kaur/publications/38.pdf#page=11)

Let $S=\operatorname{diag}(1,p)$, which acts on $\mathbb H$ by $z\mapsto z/p$. For $\gamma=\begin{pmatrix}a&b\\c&d\end{pmatrix}\in\Gamma(p)$,
$$
S\gamma S^{-1}=\begin{pmatrix}a&b/p\\pc&d\end{pmatrix}\in\mathrm{SL}_2(\mathbb Z).
$$
The conjugate subgroup contains $\Gamma(p^2)$, as is seen by conjugating the latter back, so it has finite index in $\mathrm{SL}_2(\mathbb Z)$. Therefore $g$ is $\Gamma(p)$-invariant. The hyperbolic isometry $S$ preserves the eigenvalue. Pullback of $f$ to the finite-index subgroup preserves cuspidality, since the constant term over the larger cusp period is an integral number of copies of the original zero constant term. Transport by $S$ then makes $g$ a Maass cusp eigenfunction on $\Gamma(p)$.

At height $p y_0$, the function $x\mapsto g(x+ipy_0)=f(x/p+iy_0)$ has nonzero coefficient of frequency $m/p$ in its period-$p$ Fourier series. A period-one function has only the frequencies $j/p$ with $p\mid j$ in that series. Thus $g(z+1)\ne g(z)$ as functions. But $T=\begin{pmatrix}1&1\\0&1\end{pmatrix}$ belongs to $\Gamma_0(N)$ for every $N$, and its multiplier under any Dirichlet character is $\chi(1)=1$. So this $g$ does not directly meet the rational $\Gamma_0(N)$-with-character predicate for any level $N$.

[Discrepancy record](descrepancies.md)
