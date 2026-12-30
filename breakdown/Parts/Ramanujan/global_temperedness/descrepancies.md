# Discrepancy record · Global temperedness in the model

[Mathematical reconstruction](implementation.md)

**Inherited open inputs — OPEN-TR-01, OPEN-LD-01, OPEN-RAM-01 and OPEN-COEF-01.** The singleton projection and conditional transport are distinct from independently justifying the global inputs.

## Mathematical check

For the singleton family $[\pi]$, the union of local parameter multisets is the multiset of $\pi_v$ itself. The coefficient conclusion in the model has the following separate quantifiers, with $H_v=\mathrm{SL}_n(F_v)$ and $X$ the adelic quotient,

$$
\forall v\ \exists\,0\ne\phi_v\in V_\pi\ \exists\mu\
\forall\nu\ \forall p>2,\quad
\int_{H_v}\left|\int_X
\phi_v(y^{-1}j_v(h))\overline{\phi_v(y^{-1})}\,d\mu(y)
\right|^p d\nu(h)<\infty .
$$

Here $\mu$ is invariant probability, $\nu$ ranges over Haar measures, and $y$ in the integrand denotes a representative. A single vector uniform in $v$ is unnecessary. Identifying this integral with a Hilbert coefficient is the OPEN-COEF-01 step. The singleton projection cannot establish the parameter laws or classical realization.

**Effect on later steps** · Branches A and C inherit these open checks. The eigenform and Hecke arguments reuse the modeled zero-exponent result.

**Prerequisite records** · [Cuspidal model comparison](../model_comparison/descrepancies.md) · [Finite compatibility](../../Functoriality/LanglandsGroup/finite_compatibility/descrepancies.md) · [Archimedean compatibility](../../Functoriality/LanglandsGroup/archimedean_compatibility/descrepancies.md)

**Verification scope** · Mathematical and pinned-source comparison. Lean was not rerun.
