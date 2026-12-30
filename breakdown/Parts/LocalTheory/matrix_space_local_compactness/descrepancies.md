# Discrepancy record · Local compactness of matrix spaces and their units

[Mathematical reconstruction](implementation.md)

No discrepancy found. The product instance applies for each base field. The graph-of-inversion topology agrees with the usual invertible-matrix topology for these fields. The determinant-one step can use local compactness and Hausdorffness of the unit group.

## Mathematical check

For $M=M_n(K)$ the graph used by the topology of units is

$$
U=\{(A,B)\in M^2:AB=BA=I\},\qquad
\operatorname{pr}_1^{-1}(A)=(A,\operatorname{adj}(A)/\det A)
$$

where the inverse map is from invertible matrices to $U$. The two equations define a closed set, so local compactness follows from that of $M^2$. For the local fields in the conclusion, division by a nonzero scalar is continuous. This last fact justifies agreement with the usual matrix subspace topology.

**Verification scope** · Mathematical and pinned-source check. Lean was not rerun.
