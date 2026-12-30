# Discrepancy record · Finite-place compatibility and vanishing exponents

[Mathematical reconstruction](implementation.md)

**Arithmetic step checked.** OPEN-LD-01 remains for the matched character identity and its precise applicability at each place. OPEN-TR-01 is inherited through the datum.

## Mathematical check

For a block $(\rho,j,t)$ with $j\ge0$, matching its top expanded exponent to a circle weight $m\in\mathbb Z$ gives

$$
t+\frac j2=\frac m2,\qquad
|t|<\frac12\ \Rightarrow\ |m-j|<1\ \Rightarrow\ m=j.
$$

Thus $t=0$. At $m=j+1$ the equality instead gives $t=1/2$, showing exactly why a weak bound would fail. The strict estimate is a separate input from the Casselman normalization. One must verify the character identity, injectivity and strict estimate for each contributing block.

**Effect on later steps** · Provides modeled vanishing of the finite twists for global temperedness, conditional on the linked inputs.

**Prerequisite records** · [Global datum](../datum_construction/descrepancies.md) · [Local exponent conditions](../../../LocalTheory/casselman_criterion/descrepancies.md)

**Verification scope** · Mathematical and pinned-source comparison. Lean was not rerun.
