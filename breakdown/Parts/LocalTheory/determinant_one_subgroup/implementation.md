# The determinant-one subgroup

**Part** · Branch E

**Prerequisites** · [Local compactness of matrix units](../matrix_space_local_compactness/implementation.md) and [continuity of the determinant](../determinant_continuity/implementation.md).

## Mathematical formulation

Set $G=\mathrm{GL}_n(K)$ and $d(A)=\det A$. Multiplicativity yields

$$
H=\ker(d:G\to K^\times)=\{A\in G:d(A)=1\}=\mathrm{SL}_n(K),
\qquad d(AB^{-1})=d(A)d(B)^{-1}.
$$

Continuity of the scalar determinant and closedness of $\{1\}$ make $H$ closed in $G$. For every $h\in H$ choose a compact neighborhood $C$ in $G$. Then

$$
h\in H\cap\operatorname{int}_G C\subseteq H\cap C,
\qquad H\cap C\ \text{compact}.
$$

The first set is open in $H$, so this verifies local compactness in the subgroup topology.

## Connection to the source

The determinant is a group homomorphism $\mathrm{GL}_n(K)\to K^\times$. Its kernel consists of the invertible matrices whose determinant in $K$ equals $1$. Conversely, a matrix with determinant $1$ is invertible, so the kernel identifies with the usual $\mathrm{SL}_n(K)$. The equality of units can be checked on their underlying scalars. This is the equality Lean uses to express the kernel by the continuous scalar determinant. [Lean kernel equality](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/Results/AllFields/HaarMeasure/Main.lean#L16-L21)

The preimage of $\{1\}\subset K$ is closed. A closed subspace of a locally compact Hausdorff space is locally compact and Hausdorff, since one can intersect a compact neighborhood with the closed subspace. The group operations are the restrictions of the continuous operations of $\mathrm{GL}_n(K)$. Thus the kernel is a locally compact Hausdorff topological group with the standard topology on $\mathrm{SL}_n(K)$.

[Discrepancy record](descrepancies.md)
