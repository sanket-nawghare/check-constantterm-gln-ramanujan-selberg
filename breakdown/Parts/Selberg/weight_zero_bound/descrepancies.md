# Discrepancy record · The classical weight-zero bound

[Mathematical reconstruction](implementation.md)

**SEL-LEVEL-01 does not block D’s deduction.** The explicit mismatch is in the rational comparison. The mathematical implication of branch D is checked, while the upstream justification of its unramified and transfer inputs carries OPEN-GAUSS-01 and OPEN-TR-01.

## Mathematical check

Write $\Lambda_N$ for the cuspidal weight-zero spectrum of $\Gamma(N)$ and $\Lambda_{M,\chi}$ for the corresponding character spectrum of $\Gamma_0(M)$. The [change of level and projection](../principal_congruence_levels/descrepancies.md#mathematical-check) and restriction give

$$
\Lambda_N\subseteq\bigcup_{\chi\bmod N^2}\Lambda_{N^2,\chi}
\subseteq\Lambda_{N^2}.
$$

Thus a uniform bound for all character levels transfers to principal levels even though a given eigenfunction can fail the character law. This inclusion concerns eigenvalues only. Independently, D applied to the original lift gives

$$
\lambda\in\Lambda_N\ \Longrightarrow\
\lambda\ge\frac{2^3-2}{24}=\frac14
\quad\text{assuming D}.
$$

Neither deduction proves the upstream spectral estimate. In G the weight-zero alternative $2\le\ell\le0$ is empty.

**Effect on later steps** · The classical Selberg conclusion follows from the assembled Lean statement through D, with the proof audit of the shared upstream inputs still open.

**Prerequisite records** · [Principal-level Maass lift](../classical_maass_forms/descrepancies.md) · [Unramified input to the every-place theorem](../../Ramanujan/unramified_bound/descrepancies.md) · [Transfers input](../../Functoriality/Transfers/adelic_transfer_comparison/descrepancies.md)

**Verification scope** · Mathematical and pinned-source comparison. Lean was not rerun.
