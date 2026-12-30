# Unramified bounds and the Gaussian-model input

**Prerequisites** · [Modeled temperedness for A](../global_temperedness/implementation.md) · [Spherical Hecke comparison](../../LocalTheory/satake_parameters/implementation.md)

There are two proof routes. In A, match the normalized spherical Hecke multiset to the modeled local parameter. Its zero twist implies unit modulus by the local norm calculation. The every-place theorem instead takes an unramified input from the Gaussian model. The Gaussian theorem uses the rank-two result and the beyond-degree-one input, then the base-change and Kuznetsov estimates and induction on lower ranks. The every-place comparison transports this unramified bound to its own cusp-function predicates.

**Sources** · [Local deduction in A](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/Results/Clauses/NumberFields/ReciprocityModels/RamanujanGrandRiemann.lean#L29-L39) · [Gaussian-model rank assembly](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/GaussianModel/Ramanujan/Main.lean#L6-L13) · [Rank induction and Kuznetsov step](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/GaussianModel/Ramanujan/BaseChange/Main.lean#L8-L23) · [Use in the every-place theorem](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/AutomorphicForms/GeneralLinear/EveryPlace/Theorem.lean#L6-L12)

[Discrepancy record](descrepancies.md)
