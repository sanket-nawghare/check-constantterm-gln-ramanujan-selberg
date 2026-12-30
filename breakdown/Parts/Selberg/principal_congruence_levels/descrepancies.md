# Discrepancy record · Principal congruence levels

[Mathematical reconstruction](implementation.md)

**Confirmed scope mismatch — SEL-LEVEL-01.** See the linked prerequisite for the explicit principal-level cusp form excluded by the rational predicate. The inclusion of invariance conditions works in the direction from the character law to principal invariance.

## Mathematical check

**A change of level preserves the eigenvalue.** Let $0\ne f$ be a weight-zero cusp eigenfunction for $\Gamma(N)$ of eigenvalue $\lambda$. Set $M=N^2$, $S=\operatorname{diag}(N,1)$ and $F(z)=f(Nz)$. For $\gamma\in\Gamma_1(M)$ we have $a,d\equiv1\pmod M$ and $M\mid c$, hence

$$
S\gamma S^{-1}=
\begin{pmatrix}a&Nb\\c/N&d\end{pmatrix}\in\Gamma(N).
$$

Thus $F$ is $\Gamma_1(M)$-invariant. The conjugated subgroup contains $\Gamma(N^3)$, as conjugating back shows, so it has finite index in $\Gamma(N)$. Pullback to this cover preserves zero constant terms by multiplying each cusp period by an integer. Transport by the hyperbolic isometry $S$ preserves cuspidality and $\lambda$.

The map $\gamma\mapsto d\bmod M$ identifies $A=\Gamma_0(M)/\Gamma_1(M)$ with $(\mathbb Z/M\mathbb Z)^\times$. Its kernel follows from $ad-bc=1$. For surjectivity choose $ad\equiv1\pmod M$, $c=M$ and $b=(ad-1)/M$. Choose representatives $\gamma_u$ and project onto characters,

$$
F_\chi(z)=\frac1{|A|}\sum_{u\in A}\overline{\chi(u)}F(\gamma_u z),
\qquad
F_\chi(\gamma z)=\chi(d)F_\chi(z)
\quad(\gamma\in\Gamma_0(M)).
$$

The transformation law follows by replacing $u$ by $ud$ in the sum. Each translate remains cuspidal since $\Gamma_1(M)$ is normal in $\Gamma_0(M)$, and the Laplacian commutes with the action. Character orthogonality gives

$$
F=\sum_{\chi\in\widehat A}F_\chi\ne0
\quad\Longrightarrow\quad
\exists\chi,\quad F_\chi\ne0,\quad \Delta F_\chi=\lambda F_\chi .
$$

For every integral cusp representative $\sigma$, $\sigma T^M\sigma^{-1}\in\Gamma(M)$, so the period-$M$ integral required by the rational predicate vanishes. Smoothness and cusp decay supply its growth condition. This is an independent mathematical reduction. It does not assert that the original $f$ satisfies the character law or that this reduction occurs in the Lean proof.

**Effect on later steps** · Direct substitution in G still fails for some forms. A uniform character-level bound suffices after the change of level above. D retains the original function and level.

**Prerequisite records** · [Congruence subgroup invariance and counterexample](../congruence_subgroup_invariance/descrepancies.md)

**Verification scope** · The level-change deduction is a mathematical argument added in this review. Lean was not rerun.
