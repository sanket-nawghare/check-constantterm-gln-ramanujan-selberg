# Discrepancy record · The determinant-one subgroup

[Mathematical reconstruction](implementation.md)

No discrepancy found. The determinant kernel is the usual special linear group with its usual topology for the stated fields. The Haar application receives a locally compact Hausdorff topological group. Neither prerequisite had a discrepancy to inherit.

## Mathematical check

Let $u$ forget the inverse and let $d$ be the units-valued determinant. Equality of units is detected on underlying scalars, so

$$
\ker d=\{g:\det u(g)=1\}=(\det\circ u)^{-1}(\{1\}).
$$

The right side is closed by the scalar continuity check. Conversely, $\det A=1$ gives $A^{-1}=\operatorname{adj}(A)$, so the kernel misses no determinant-one matrices. Intersecting compact neighborhoods with this closed set gives the required subgroup topology.

**Verification scope** · Mathematical and pinned-source check. Lean was not rerun.
