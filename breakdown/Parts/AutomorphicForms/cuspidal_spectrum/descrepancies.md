# Discrepancy record · Cuspidal spectrum and spectral projections

[Mathematical reconstruction](implementation.md)

**Open spectrum-model comparison.** The projection and polarization arguments are supported given the cuspidal Hilbert decomposition. Independent identification of the imported model and coefficient hypotheses remains open. The spectral comparison inherits OPEN-COEF-01, OPEN-TR-01 and, where the every-place result is used, OPEN-GAUSS-01.

## Mathematical check

For the orthogonal projections $P_j$ of the cuspidal decomposition and a joint eigenvector $f\ne0$, the needed implication is

$$
\sum_j\|P_jf\|^2=\|f\|^2>0,\quad
T P_j f=P_j T f=\lambda P_j f
\quad\Longrightarrow\quad
\exists j,\ P_j f\ne0,\ T P_j f=\lambda P_j f.
$$

For an unbounded differential operator, the displayed commutation requires preservation of its domain. The norm identity guarantees at least one nonzero summand, with no finiteness conclusion. The finite expansion in the linked proof and the identification of the quotient pairing require the specific spectral input. Polarization also needs diagonal estimates for the sums of vectors being polarized.

**Effect on later steps** · Carries the spectral model and its upstream open checks into the eigenform assembly and classical bounds.

**Prerequisite records** · [Local factors](../restricted_tensor_product/descrepancies.md) · [Transfer-dependent spectrum inputs](../../Functoriality/Transfers/adelic_transfer_comparison/descrepancies.md) · [Every-place spectral input](../../Ramanujan/unramified_bound/descrepancies.md)

**Verification scope** · Mathematical and pinned-source comparison. Lean was not rerun.
