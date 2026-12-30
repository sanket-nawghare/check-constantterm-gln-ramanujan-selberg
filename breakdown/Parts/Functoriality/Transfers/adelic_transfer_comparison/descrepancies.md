# Discrepancy record · Adelic transfer comparison

[Mathematical reconstruction](implementation.md)

**Inherited open input — OPEN-TR-01.** The conversion retains its stated unramified and almost-everywhere hypotheses. Its source proof uses the exact package.

## Mathematical check

For $w\mid v$, let $d_w$ be the residue degree and $e_w$ the ramification index. The exact induction predicate assumes all $e_w=1$ and supplied local parameters. Its polynomial calculation is

$$
\prod_{\zeta^{d_w}=b}(1-\zeta X)=1-bX^{d_w},
\qquad
\sum_{w\mid v}d_w=[L:F]\quad\text{when all }e_w=1.
$$

The degree therefore matches induction at unramified primes. In general $\sum_{w\mid v}e_wd_w=[L:F]$, so dropping the ramification hypothesis without a cofinite qualification would lose the degree check. Only finitely many primes ramify. The adelic conclusion retains the cofinite qualifier and the local input conditions.

**Effect on later steps** · The global datum and transfer-dependent spectral results may use only the transferred statements actually supplied by this bridge.

**Prerequisite records** · [Exact transfer package](../exact_transfers/descrepancies.md) · [Spherical Hecke comparison](../../../LocalTheory/satake_parameters/descrepancies.md)

**Verification scope** · Mathematical and pinned-source comparison. Lean was not rerun.
