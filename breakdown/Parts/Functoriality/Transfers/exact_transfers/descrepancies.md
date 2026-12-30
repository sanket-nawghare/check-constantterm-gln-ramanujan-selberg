# Discrepancy record · Exact transfers over number fields

[Mathematical reconstruction](implementation.md)

**Open construction — OPEN-TR-01.** The all-field automorphy input from the Artin head remains to be justified in ordinary mathematics. The intermediate exact-transfer theorem is conditional on that input.

## Mathematical check

Write $H$ for the all-fields Artin input. The conditional declaration gives

$$
H\Rightarrow\forall F,\quad C_2(F)\land
\big(\forall L/F,\ C_1(F,L)\land\mathrm{BC}(F,L)\big).
$$

The outputs for product, induction and base change have ranks $nm$, $n[L:F]$ and $n$, respectively, for input ranks $n,m$ as appropriate. In $C_2$ the extra unitarity and infinitesimal-character conclusions require at least one input tempered almost everywhere. A theorem limited to cyclic $L/F$ would leave the universal extension quantifier unchecked. OPEN-TR-01 concerns the independent proof of $H$ and its transfer inputs.

**Effect on later steps** · The adelic transfer bridge inherits OPEN-TR-01. This eventually affects branches A, B, C, D and G.

**Prerequisite records** · [Field and cuspidal model comparison](../../../Ramanujan/model_comparison/descrepancies.md)

**Verification scope** · Mathematical and pinned-source comparison. Lean was not rerun.
