# Exact transfers over number fields

**Prerequisites** · [Field and cuspidal model comparison](../../../Ramanujan/model_comparison/implementation.md)

## Mathematical formulation

For number fields $F$ and extensions $L/F$ write $d=[L:F]$. With $C_2$ denoting product transfer, $C_1$ induction and $\mathrm{BC}$ base change, the quantifiers are

$$
\forall F,\quad C_2(F)\ \land\
\forall L/F,\ \big(C_1(F,L)\land\mathrm{BC}(F,L)\big).
$$

Each input must admit a real isobaric sum $Y$ of the required rank. For forms $f,g$ over $F$ of ranks $n,m$ and $h$ over $L$ of rank $r$,

$$
\operatorname{rk}Y_{f\boxtimes g}=nm,\qquad
\operatorname{rk}Y_{\mathrm{Ind}\,h}=rd,\qquad
\operatorname{rk}Y_{\mathrm{BC}\,f}=n.
$$

Induction and base change require unitary outputs. For infinitesimal character multisets $I_\tau$ and embeddings $\sigma:L\to\mathbb C$ over $\tau:F\to\mathbb C$, the corresponding rules when the input characters are given are

$$
I_\tau(Y_{\mathrm{Ind}\,h})=\biguplus_{\sigma\mid\tau} I_\sigma(h),
\qquad I_\sigma(Y_{\mathrm{BC}\,f})=I_\tau(f).
$$

For the product, unitarity and the pairwise sum rule $I_\tau(Y)=\{a+b:a\in I_\tau(f), b\in I_\tau(g)\}$ are conditional on at least one input being tempered almost everywhere. The next part gives the finite-place rules. The existence of these sums is the substantive transfer input.

## Connection to the source

The exact package requires the product statement C2 over each number field and induction and base change over the extensions in its quantifiers. The proof passes from the Artin head to an admissible class of fields, uses modeled field transport to apply the product theorem, and invokes the induction and base-change result of the same head. The head is itself produced from ordinary and critical loci and auxiliary-field data. The cyclic base-change theorem can be used as a comparison for an individual cyclic case. The all-field package has substantially broader inputs and conclusions.

**Sources** · [Detailed predicates](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/AutomorphicForms/GeneralLinear/EveryPlace/Statement.lean#L139-L153) · [Exact package](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/Reciprocity/AllWeights/AutomorphicForms/Transfers/ExactStatement.lean#L4-L10) · [Construction from the Artin head](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/Reciprocity/AllWeights/AutomorphicForms/Transfers/ExactConditional.lean#L7-L17) · [Artin head construction](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/ArtinConjecture/AllFields/EveryField/Main.lean#L10-L19)

[Discrepancy record](descrepancies.md)
