# Continuity of the determinant

**Part** · Branch E
For a topological commutative field \(K\), the determinant \(M_n(K)\to K\) is continuous in the entrywise product topology. It is a finite sum, indexed by permutations of \(n\) elements, of signed products of continuous entry projections. This also covers \(n=0\), where the determinant is the constant \(1\). The composition with the continuous projection from matrix units to their underlying matrices is continuous.

Lean applies precisely this composition via the continuous underlying-matrix map of units and the determinant continuity lemma. [Lean use](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/Results/AllFields/HaarMeasure/Main.lean#L16-L20) · [Mathlib determinant continuity](https://leanprover-community.github.io/mathlib4_docs/Mathlib/Topology/Instances/Matrix.html)

[Discrepancy record](descrepancies.md)
