# Discrepancy record · Continuity of the determinant

[Mathematical reconstruction](implementation.md)

No discrepancy found. Continuity applies to the units topology used in Lean. The parent can take the preimage of the closed singleton of the determinant value 1.

## Mathematical check

For the projection $u$ from matrix units to matrices, the scalar determinant used for closedness is

$$
d(g)=\sum_{\sigma\in S_n}\operatorname{sgn}(\sigma)
\prod_{i=1}^n u(g)_{i,\sigma(i)}.
$$

This uses continuous projections and finite ring operations. Continuity of inversion on the ambient ring is unnecessary. At $n=0$ the single empty product is $1$, so the closed fiber is the whole group.

**Verification scope** · Mathematical and pinned-source check. Lean was not rerun.
