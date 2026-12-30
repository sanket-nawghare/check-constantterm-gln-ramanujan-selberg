# Discrepancy record · Classical Hecke operators and adelisation

[Mathematical reconstruction](implementation.md)

**Open applicability of the adelic comparison.** The source identifies the relevant operator and projections, while the independent adelisation and modeled Ramanujan inputs carry OPEN-RAM-01, OPEN-LD-01 and OPEN-TR-01.

## Mathematical check

For $v\nmid\mathfrak n$, let $T_v$ be the normalized classical operator, $\mathcal A$ adelisation and $U_v$ the unnormalized adelic double-coset sum. The normalization to verify on the image is

$$
\mathcal A(T_v f)=q_v^{-1/2}U_v\mathcal A(f),\qquad
T_v f=b_v f,\qquad \mathcal A(f)\ne0.
$$

The attached polynomial is $X^2-b_vX+\chi(\mathfrak p_v)$. Its two unit-modulus roots imply $|b_v|\le2$. Conversely, the numerical bound alone cannot supply attachment or nonvanishing. The independent comparison must track the character term, the nonzero spectral projection and the normalization at every prime away from the level.

**Effect on later steps** · Qualifies G’s classical Hecke field. The principal-level Laplace argument does not require this Hecke comparison.

**Prerequisite records** · [Spherical normalization](../../LocalTheory/satake_parameters/descrepancies.md) · [Cuspidal spectrum](../../AutomorphicForms/cuspidal_spectrum/descrepancies.md) · [Modeled Ramanujan input](../../Ramanujan/global_temperedness/descrepancies.md)

**Verification scope** · Mathematical and pinned-source comparison. Lean was not rerun.
