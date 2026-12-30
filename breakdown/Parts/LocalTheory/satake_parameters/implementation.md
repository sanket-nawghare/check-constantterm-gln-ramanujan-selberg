# Spherical Hecke action and Satake parameters

**Prerequisites** · [Unramified parameter norms](../unramified_parameter_norms/implementation.md)

## Mathematical formulation

Write $K=\mathrm{GL}_n(\mathcal O_v)$, $d_i=\operatorname{diag}(\varpi I_i,I_{n-i})$, and $\mu(K)=1$. For a spherical eigenvector $u\ne0$, choose representatives $g_r$ with $Kd_iK=\bigsqcup_r g_rK$. Then

$$
T_i u=\int_{Kd_iK}\pi(g)u\,d\mu(g)
=\sum_r\pi(g_r)u=\lambda_i u.
$$

Right $K$-invariance of $u$ makes the integrand constant on each coset. The normalized Satake comparison gives $\lambda_i=q^{i(n-i)/2}e_i(\alpha_1,\ldots,\alpha_n)$. Expanding the product recovers the multiset, including multiplicities,

$$
\prod_{j=1}^n(1-\alpha_j X)
=1+\sum_{i=1}^n(-1)^i q^{-i(n-i)/2}\lambda_i X^i.
$$

In rank two the eigenvalues are $\sqrt q(\alpha_1+\alpha_2)$ and $\alpha_1\alpha_2$.

## Connection to the source

Let $F_v$ be a finite completion with residue cardinality $q$, and normalize Haar measure so that $K=\mathrm{GL}_n(\mathcal O_v)$ has mass one. For the double coset of $\operatorname{diag}(\varpi I_i,I_{n-i})$, convolution on a $K$-fixed vector is the sum over the right $K$-cosets. This is the orbit sum in Lean. The normalized Satake transform of this minuscule double coset is $q^{i(n-i)/2}e_i$. Lean uses the same factor, written $(\sqrt q)^{i(n-i)}$. The local comparison identifies the Hecke multiset with the unramified parameter multiset. The norm calculation applies after that identification.

**Sources** · [Modeled Hecke action](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/Challenge.lean#L3972-L3979) · [Local representation comparison](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/Functoriality/SmallRank/AutomorphicForms/GeneralLinearGroups/StrongMultiplicityOne.lean#L13-L23) · [Unitary normalization, Gross](https://people.math.harvard.edu/~gross/preprints/sat.pdf#page=16)

[Discrepancy record](descrepancies.md)
