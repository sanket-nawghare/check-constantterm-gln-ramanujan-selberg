# Construction of the global Langlands datum

**Prerequisites** · [Adelic transfer comparison](../../Transfers/adelic_transfer_comparison/implementation.md)

## Mathematical formulation

Write $\mathcal T$ for the adelic transfer package. The conclusion called **Tied** has the logical form

$$
\mathcal T\Longrightarrow
\exists D,\quad \mathrm{IsLanglands}(D)\land\mathrm{LocalParameterCompatibility}(D).
$$

One family of embeddings $\iota_p:\overline{\mathbb Q}\to\overline{\mathbb Q}_p$ must realize the chosen primes of the datum on algebraic integers,

$$
a\in P_p(D)\iff |\iota_p(a)|_p<1.
$$

For an attached pair $(\rho,Y)$ with local system $\gamma$, the finite comparison has the following trace form, suppressing the compatible embeddings and writing $\ell$ for the local element specified by the datum,

$$
R(\gamma,g)=\overline{\operatorname{tr}(\rho(\ell))}.
$$

The archimedean comparison uses the same $\rho$ on conjugates of $\iota(u)$ and, under the extra real-place condition, $j\iota(u)$. The key quantifier is that a single $D$ must work for all these comparisons. The displayed implication records the construction's target. Establishing existence independently remains open.

## Connection to the source

Starting with the adelic transfer theorem, the source feeds potential automorphy and completed-function comparisons into a family of finite parameters. It constructs the Weil and archimedean data, compares the archimedean shifts, verifies the functoriality laws, and packages the resulting datum with its compatibility evidence. This is the supply of a global witness for the universal compatibility implication downstream.

**Sources** · [Detailed predicates](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/AutomorphicForms/GeneralLinear/NumberFields/GaloisRepresentations/LanglandsGroupLocalParameters/Statement.lean#L11-L20) · [Datum construction](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/AutomorphicForms/GeneralLinear/NumberFields/GaloisRepresentations/LanglandsGroupLocalParameters/Main.lean#L11-L26) · [Comparison from transfers](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/AutomorphicForms/GeneralLinear/NumberFields/GaloisRepresentations/LanglandsGroupLocalParameters/FromTransfers.lean#L1-L4) · [Global assembly](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/GaussianModel/RankTwo/CombinedTheorems.lean#L17-L36)

[Discrepancy record](descrepancies.md)
