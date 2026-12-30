# Discrepancy record · Archimedean compatibility and vanishing exponents

[Mathematical reconstruction](implementation.md)

**Arithmetic step checked.** The global archimedean character identity and its comparison with the standard parameter remain open under OPEN-LD-01. OPEN-TR-01 is inherited.

## Mathematical check

For shifted exponents $z=t+k/2$ with $k\in\mathbb Z$, equality of the trace at $2\pi i$ and $0$ yields

$$
0=\sum_z(1-\cos(4\pi\operatorname{Re}z))
\Rightarrow 2\operatorname{Re}z\in\mathbb Z\ \text{for every }z.
$$

There is no cancellation because each term is nonnegative. Hence $2\operatorname{Re}t=2\operatorname{Re}z-k$ is integral, and $|\operatorname{Re}t|<1/2$ forces zero. This leaves the trace identity, the strict estimate and the recovery of every real exponent after restriction to complex parameters as the inputs to verify.

**Effect on later steps** · Provides modeled vanishing of the archimedean real exponents for the global temperedness and component branches.

**Prerequisite records** · [Global datum](../datum_construction/descrepancies.md) · [Archimedean parameter normalization](../../../LocalTheory/archimedean_temperedness/descrepancies.md)

**Verification scope** · Mathematical and pinned-source comparison. Lean was not rerun.
