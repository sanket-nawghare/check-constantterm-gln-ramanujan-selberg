# Local compactness of matrix spaces and their units

**Part** · Branch E
For a locally compact Hausdorff topological ring \(K\) that is a field and any finite \(n\), both \(M_n(K)\) and its unit group are locally compact Hausdorff. The unit group for the fields in the Haar branch has the usual topology of \(\mathrm{GL}_n(K)\).

The entrywise identification \(M_n(K)=K^{n^2}\) is a homeomorphism for the product topology. Finite products of compact neighborhoods are compact neighborhoods, so local compactness follows from the [base-field part](../local_compactness_of_base_fields/implementation.md). This is the product instance used at line 15. [Lean construction](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/Results/AllFields/HaarMeasure/Main.lean#L14-L16)

In Lean, the units carry the topology induced by \(A\mapsto(A,A^{-1})\). Its image is the closed subset of \(M_n(K)^2\) defined by \(AB=BA=I\). Matrix multiplication is continuous entrywise and the identity singleton is closed. This image is locally compact and Hausdorff. Multiplication and inversion are continuous on it by the formulas for multiplying pairs and swapping the two coordinates. For the base fields in this branch, inversion on invertible matrices is continuous in the usual subspace topology by \(A^{-1}=\operatorname{adj}(A)/\det A\). Therefore the two topologies agree on \(\mathrm{GL}_n(K)\). [Mathlib units topology and closed embedding](https://leanprover-community.github.io/mathlib4_docs/Mathlib/Topology/Algebra/Group/Units.html)

[Discrepancy record](descrepancies.md)
