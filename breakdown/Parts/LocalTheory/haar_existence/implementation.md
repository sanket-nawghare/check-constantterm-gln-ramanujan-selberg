# Existence of left Haar measure

**Part** · Branch E

A locally compact Hausdorff topological group admits a nonzero regular left-invariant Borel measure, finite on compact sets and positive on nonempty open sets. This classical existence theorem is an input to the branch. [Columbia local class field theory notes, Theorem 7](https://www.math.columbia.edu/~chaoli/docs/ClassFieldTheory.html)

## Mathematical formulation

Let $G$ be locally compact and Hausdorff with continuous group operations. Fix a compact neighborhood $C$ of the identity. Haar existence supplies a regular Borel measure $\mu$ satisfying

$$
\begin{aligned}
\mu(C)&=1,\\
\mu(gE)&=\mu(E) &&(g\in G,\ E\text{ Borel}),\\
\mu(K)&<\infty &&(K\text{ compact}),\\
\mu(U)&>0 &&(U\text{ nonempty and open}).
\end{aligned}
$$

The normalization is possible because $0<\mu(C)<\infty$. For $h$ continuous with compact support, left invariance gives the integral identity

$$
\int_G h(g^{-1}x)\,d\mu(x)=\int_G h(x)\,d\mu(x).
$$

This step invokes Haar's theorem. The application to a matrix group only needs existence.

## Connection to the source

The pinned Mathlib construction first normalizes a left-invariant measure using a compact set with nonempty interior. It proves left invariance, regularity and the Haar measure instance for that construction. The definition of the measure used by the repository chooses such a compact set from local compactness. [Invariance and regularity](https://github.com/leanprover-community/mathlib4/blob/d13f23b723b8a846827a245b89c10fc7d3f11612/Mathlib/MeasureTheory/Measure/Haar/Basic.lean#L465-L501) · [Haar instance and chosen measure](https://github.com/leanprover-community/mathlib4/blob/d13f23b723b8a846827a245b89c10fc7d3f11612/Mathlib/MeasureTheory/Measure/Haar/Basic.lean#L510-L525)

[Discrepancy record](descrepancies.md)
