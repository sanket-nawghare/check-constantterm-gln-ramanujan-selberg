# Nonzero classical eigenform existence

**Prerequisites** · [Classical Hecke comparison](../classical_hecke/implementation.md) · [Cuspidal realization](../../AutomorphicForms/cuspidal_spectrum/implementation.md)

## Mathematical formulation

For a number field $F$ and every weight function $k$ on its real places with values in $\mathbb Z$, the selected existence statement is

$$
\exists\,\mathfrak n\ne0,\chi,\mu,f,b,\qquad
f\in S_k(\mathfrak n,\chi;\mu),\quad f\ne0,\quad
T_v f=b_v f\quad(v\nmid\mathfrak n).
$$

Here $S_k$ denotes the source's families satisfying the Maass and transformation laws. The stronger construction chooses a two-dimensional irreducible Artin representation $r$ with the specified signs at real conjugations $c_w$ and uses

$$
\det r(c_w)=(-1)^{k(w)},\qquad
\mu_w=\frac{[F_w:\mathbb R]^2}{4}
=\begin{cases}1/4&w\text{ real},\\1&w\text{ complex}.\end{cases}
$$

The Artin comparison supplies the eigenform at this particular $\mu$. Allowing $\mu$ to vary gives the requested existential statement. The construction of $r$ and the comparison are inputs to this deduction.

## Connection to the source

For the prescribed weights, the argument chooses a rank-two dihedral Galois representation with compatible archimedean signs. It applies the Artin comparison to obtain an attached cuspidal representation, selects a nonzero vector of the indicated weight and level, and descends it to a simultaneous eigenform. The selected existence clause keeps the nonzero eigenform witness. It projects from the quarter construction even though the separate endpoint theorem is a sibling clause.

**Sources** · [Nonzero eigenform condition](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/Challenge.lean#L31026-L31035) · [Dihedral and sign input](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/Results/AllFields/EigenvalueQuarter/Dihedral.lean#L7-L11) · [Back construction and nonemptiness](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/Results/AllFields/EigenvalueQuarter/Main.lean#L71-L89) · [Selected existence field](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/Results/AllFields/ClassicalForms/Main.lean#L39-L45)

[Discrepancy record](descrepancies.md)
