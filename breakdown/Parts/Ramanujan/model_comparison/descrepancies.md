# Discrepancy record · Cuspidal model and transport

[Mathematical reconstruction](implementation.md)

**Open model alignment — OPEN-RAM-01.** Verify that an arbitrary standard cuspidal unitary representation is represented by the precise modeled (V), and that the Petersson and local comparisons use the same factors. The existence of admissible local data is addressed in the repository, so this is an identification question.

## Mathematical check

Let $\Pi$ be an arbitrary classical unitary cuspidal representation and $\Pi_{\mathrm{fin}}$ its smooth, archimedean compact-finite vectors. The required model comparison includes

$$
\forall\Pi\ \exists\pi,T,\quad
T:\Pi_{\mathrm{fin}}\xrightarrow{\sim}V_\pi,\quad W_\pi=0,
\qquad T(Au)=A\,T(u).
$$

Here $A$ ranges over finite adelic translations and archimedean Lie algebra and compact actions. The image must satisfy the model's growth, finiteness and constant-term conditions. A field isomorphism transports an existing model. Showing that every $\Pi$ has such a realization with the correct local factors is the outstanding quantifier in OPEN-RAM-01.

**Effect on later steps** · Until the identification is discharged, the modeled all-place statement cannot simply be read as the standard Ramanujan assertion.

**Prerequisite records** · [Restricted tensor product](../../AutomorphicForms/restricted_tensor_product/descrepancies.md)

**Verification scope** · Mathematical and pinned-source comparison. Lean was not rerun.
