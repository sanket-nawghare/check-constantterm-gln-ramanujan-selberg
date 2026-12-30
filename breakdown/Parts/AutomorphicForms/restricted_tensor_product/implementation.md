# Restricted tensor product and local factors

**Prerequisites** · [Spherical vectors and Hecke parameters](../../LocalTheory/satake_parameters/implementation.md)

## Mathematical formulation

Choose a finite set $S_0$ containing the infinite places and the exceptional finite places. For $v\notin S_0$ fix a nonzero spherical vector $e_v\in V_v$. For finite $S_0\subseteq S\subseteq T$ use the maps

$$
V_S=\bigotimes_{v\in S}V_v,\qquad
u\longmapsto u\otimes\bigotimes_{v\in T\setminus S}e_v,\qquad
V_{\mathrm{res}}=\varinjlim_S V_S.
$$

Write $m$ for the product map into $V$ and $q:V\to V/W$ for the quotient. The two algebraic checks are

$$
m(V_{\mathrm{res}})+W=V,\qquad m(u)\in W\Rightarrow u=0.
$$

Thus $q\circ m$ is a bijection. For a local action $A_v$, equivariance reads $(q\circ m)(A_v u)=A_v(q\circ m)(u)$. This identifies the algebraic modules before any Hilbert completion.

## Connection to the source

Use one local module at each finite, real and complex place, with a reference spherical vector at almost every finite place. The algebraic restricted product is spanned by tensors that differ from the reference tensor at finitely many places. The repository’s product map is onto the global quotient $V/W$, injective on the restricted product modulo $W$, and equivariant for finite translations and archimedean Lie and compact actions. These assertions supply the algebraic factorization, as opposed to merely listing local constituents. The classical Hilbert-space interpretation also needs compatibility of the model and its invariant inner product.

**Sources** · [Restricted product and factorization](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/Results/AllFields/RestrictedTensorProducts/Statement.lean#L54-L92) · [Factorization proof](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/Results/AllFields/RestrictedTensorProducts/FlathTheorem.lean#L84-L132) · [Flath comparison, Getz–Hahn §7](https://services.math.duke.edu/~jgetz/aut_reps.pdf)

[Discrepancy record](descrepancies.md)
