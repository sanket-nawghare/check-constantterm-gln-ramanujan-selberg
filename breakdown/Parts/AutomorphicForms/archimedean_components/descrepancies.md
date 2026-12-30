# Discrepancy record · Archimedean components of a cuspidal representation

[Mathematical reconstruction](implementation.md)

**Open identification — OPEN-COEF-01 and OPEN-RAM-01.** The coefficient and parameter comparisons must match the classical local factors. The modeled temperedness input also inherits OPEN-LD-01 and OPEN-TR-01.

## Mathematical check

For local finite vectors $u,w$, maps $T,T'$ and the component $\sigma$, the source compares a Petersson pairing with a local coefficient. Write $R$ for right translation and $j_v$ for local inclusion. The test for a usable scalar is

$$
\langle R(j_v(g))Tu,T'w\rangle
=c_{T,T'}\langle\sigma(g)u,w\rangle,\qquad
c_{T,T}=\frac{\|Tu\|_2^2}{\|u\|^2}>0
$$

where the second formula takes $g=1$, $w=u$ and a vector with nonzero Hilbert image. A vanishing mixed scalar would not allow division. The comparison must use the same Hilbert norm, local component and parameter as the classical realization. The scalar test alone cannot identify them.

**Effect on later steps** · These open comparisons qualify the interpretation of branch C as an assertion about the usual archimedean local factors.

**Prerequisite records** · [Archimedean temperedness](../../LocalTheory/archimedean_temperedness/descrepancies.md) · [Global modeled parameter](../../Ramanujan/global_temperedness/descrepancies.md) · [Hilbert realization](../cuspidal_spectrum/descrepancies.md)

**Verification scope** · Mathematical and pinned-source comparison. Lean was not rerun.
