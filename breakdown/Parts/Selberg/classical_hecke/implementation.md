# Classical Hecke operators and adelisation

**Prerequisites** · [Spherical normalization](../../LocalTheory/satake_parameters/implementation.md) · [Cuspidal spectrum](../../AutomorphicForms/cuspidal_spectrum/implementation.md) · [Modeled Ramanujan input](../../Ramanujan/global_temperedness/implementation.md)

## Mathematical formulation

Write $\mathfrak p=\mathfrak p_v\nmid\mathfrak n$, $q=\#(\mathcal O_F/\mathfrak p)$ and $f_{\mathfrak a}$ for the component indexed by a fractional ideal. With $\iota$ the mixed embedding and $\beta$ running through representatives, the normalized operator is

$$
(T_v f)_{\mathfrak a}(P)=q^{-1/2}\left(
\sum_{\beta\in\mathfrak a/\mathfrak a\mathfrak p}
f_{\mathfrak a\mathfrak p}(P+(\iota(\beta),0))
+\chi(\mathfrak p)f_{\mathfrak a/\mathfrak p}(P)\right).
$$

For $T_v f=b_v f$, the attached representation has Satake roots $\alpha_v,\beta_v$ determined with multiplicity by

$$
X^2-b_vX+\chi(\mathfrak p)=(X-\alpha_v)(X-\beta_v).
$$

Thus $b_v=\alpha_v+\beta_v$ and $\alpha_v\beta_v=\chi(\mathfrak p)$. Applying the unit-modulus result gives $|b_v|\le2$. The attachment step is what identifies the roots of this classical polynomial with the local parameters.

## Connection to the source

At a place away from the level, the classical operator is a finite coset sum and a character contribution, divided by $\sqrt q$. The proof identifies its eigendata with the finite adelic Hecke action by adelising the form, decomposing the resulting cusp form, and using the operator comparison. It applies the modeled Ramanujan conclusion to the attached representation to get unit modulus of the resulting Satake roots. The weight and eigenvalue data are preserved through the maps used in this argument.

**Sources** · [Operator, level and eigenvalue definitions](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/Challenge.lean#L31021-L31035) · [Adelisation and Hecke assembly](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/Results/AllFields/AdelicFamilies/HeckeDictionary.lean#L130-L176)

[Discrepancy record](descrepancies.md)
