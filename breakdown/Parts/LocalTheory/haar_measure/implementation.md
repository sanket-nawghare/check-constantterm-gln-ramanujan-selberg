# Haar measure on the special linear groups in branch E

**Part** · Branch E
**Prerequisites** · [The determinant-one subgroup](../determinant_one_subgroup/implementation.md) and [Haar existence](../haar_existence/implementation.md).

Let \(K\) be any finite completion of any number field, or \(K=\mathbb R,\mathbb C\), and let \(n\) be a natural number. The determinant-one subgroup \(\mathrm{SL}_n(K)\) has its usual locally compact Hausdorff group topology. Equip it with the Borel \(\sigma\)-algebra and apply the Haar existence theorem to obtain a left Haar measure. At \(n=0\) the group is trivial and the same assertion holds.

Lean gives the kernel its Borel space structure, chooses Mathlib’s Haar measure, then applies that construction at each finite completion and at the two archimedean base fields. The resulting statement is the Haar clause of the six-part declaration. [Lean Haar application](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/Results/AllFields/HaarMeasure/Main.lean#L21-L25) · [Projection in the main declaration](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/Results/Main.lean#L127-L130)

[Discrepancy record](descrepancies.md)
