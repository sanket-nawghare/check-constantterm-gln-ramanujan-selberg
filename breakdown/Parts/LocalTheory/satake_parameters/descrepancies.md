# Discrepancy record · Spherical Hecke action and Satake parameters

[Mathematical reconstruction](implementation.md)

**No normalization discrepancy found.** Applying this comparison to a standard global representation still requires identifying its local spherical component with the modeled component.

## Mathematical check

For a fixed vector modulo the subspace $W$, write $c_i$ for the eigenvalue of the unnormalized double coset. The source relation and its polynomial consequence are

$$
T_i\phi-c_i\phi\in W,\quad \phi\notin W,\qquad
\prod_{j=1}^n(1-\alpha_j X)=
\sum_{i=0}^n(-1)^i q^{-i(n-i)/2}c_iX^i,\quad c_0=1 .
$$

Thus the normalized coefficients determine the multiset of nonzero parameters. In rank two $c_1=\sqrt q(\alpha_1+\alpha_2)$ and $c_2=\alpha_1\alpha_2$. The quotient relation becomes a vector equality for cuspidal $W=0$. The identification of this vector with a classical local factor remains separate.

**Effect on later steps** · Provides the spherical parameter comparison for the unramified bound. It contributes no new discrepancy.

**Prerequisite records** · [Unramified parameter norms](../unramified_parameter_norms/descrepancies.md)

**Verification scope** · Mathematical and pinned-source comparison. Lean was not rerun.
