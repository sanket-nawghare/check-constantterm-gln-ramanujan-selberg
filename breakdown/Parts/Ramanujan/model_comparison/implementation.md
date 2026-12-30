# Cuspidal model and transport

**Prerequisites** · [Restricted tensor product](../../AutomorphicForms/restricted_tensor_product/implementation.md)

## Mathematical formulation

Write $G=\mathrm{GL}_n$, $\mathbb A=\mathbb A_F$ and $Z$ for the center. In the classical realization, a vector $\varphi$ with unitary central character $\omega$ satisfies

$$
\varphi(\gamma zg)=\omega(z)\varphi(g),\quad
\gamma\in G(F),\ z\in Z(\mathbb A),\quad |\omega(z)|=1.
$$

For each proper rational parabolic with unipotent radical $U$, cuspidality requires

$$
\varphi_U(g)=\int_{U(F)\backslash U(\mathbb A)}\varphi(ug)\,du=0
\quad\text{for every }g.
$$

In the cuspidal model $W=0$, so $V/W\simeq V$. For an adelic group identification $\iota$ induced by a field isomorphism, transport is $T\varphi=\varphi\circ\iota^{-1}$. Substitution gives $T R(g)=R(\iota(g))T$ for right translations. The constant term stays zero under transport of the measure. Identifying the full classical space with the model requires the further comparisons in the record.

## Connection to the source

The model consists of spaces of adelic functions with specified smoothness, compact finiteness, automorphy, and vanishing constant terms. A cusp representation has positive rank and $W=0$, so it is realized in the function space $V$. The central modulus-one condition supplies the unitary central character. The transport theorem first chooses the adelic group model, then moves along the number-field isomorphism, with local and unitary comparisons. This gives the representation to which the modeled global temperedness theorem can be applied.

**Sources** · [Definition of the modeled cuspidal representation](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/Challenge.lean#L8611-L8667) · [Two-way transport](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/Functoriality/Statements/AutomorphicForms/ModelComparison/CuspForms.lean#L60-L87)

[Discrepancy record](descrepancies.md)
