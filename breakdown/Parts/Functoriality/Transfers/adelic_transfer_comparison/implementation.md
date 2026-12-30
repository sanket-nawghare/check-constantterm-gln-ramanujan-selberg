# Adelic transfer comparison

**Prerequisites** · [Exact transfer package](../exact_transfers/implementation.md) · [Spherical Hecke comparison](../../../LocalTheory/satake_parameters/implementation.md)

## Mathematical formulation

Let $A_v(f)$ denote a supplied Satake multiset and $d_w=[\kappa(w):\kappa(v)]$ for $w\mid v$ in $L/F$. All lists below count multiplicities. Product and base change require

$$
\begin{aligned}
A_v(Y_{f\boxtimes g})&=\{ab:a\in A_v(f),\ b\in A_v(g)\},\\
A_w(Y_{\mathrm{BC}\,f})&=\{a^{d_w}:a\in A_v(f)\}.
\end{aligned}
$$

For induction of $h$ over $L$, put $P_v(Y,X)=\prod_{a\in A_v(Y)}(1-aX)$. At all but finitely many $v$, given the input multisets at every $w\mid v$,

$$
P_v(Y_{\mathrm{Ind}\,h},X)
=\prod_{w\mid v}\prod_{b\in A_w(h)}(1-bX^{d_w}).
$$

Indeed each $b$ contributes all roots of $Z^{d_w}-b$, whose factors multiply to $1-bX^{d_w}$. The exact induction statement assumes ramification index one above $v$. Discarding the finitely many ramified primes gives the cofinite version.

## Connection to the source

The adelic comparison translates products and base change into statements on local Satake parameters at the places where those parameters are supplied. For base change it raises the parameters to the residue degree. For induction it uses the polynomial comparison and retains the cofinite qualification in its conclusion. The source rewrites the coefficient data as the corresponding local polynomials and assembles the three converted clauses. These local comparisons are narrower than unrestricted compatibility at every ramified place.

**Sources** · [Three adelic transfer predicates](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/AutomorphicForms/GeneralLinear/BridgeTransfers/Equivalence.lean#L12-L19) · [Equivalence of transfer presentations](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/AutomorphicForms/GeneralLinear/BridgeTransfers/Equivalence.lean#L119-L156) · [Conversion of the exact package](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/Reciprocity/AllWeights/AutomorphicForms/Transfers/OfExact.lean#L18-L23)

[Discrepancy record](descrepancies.md)
