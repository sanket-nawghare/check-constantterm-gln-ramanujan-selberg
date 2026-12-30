# Discrepancy record · Eigenforms over a modeled number field

[Mathematical reconstruction](implementation.md)

**Open imported inputs.** The assembly and shape of the Hecke estimate are traced. It inherits OPEN-TR-01, OPEN-LD-01 and OPEN-RAM-01 for its global input and the open local criterion comparison for its local field.

## Mathematical check

For $1\le i\le n$ write $c_i=q_v^{i(n-i)/2}e_i(\alpha)$. Given unit-modulus parameters the triangle inequality gives

$$
q_v^{-i(n-i)/2}|c_i|\le
\sum_{\#S=i}\prod_{j\in S}|\alpha_j|=\binom ni.
$$

This is a one-way check. For example, $(\alpha_1,\alpha_2)=(2,-1/2)$ obeys $|e_1|\le2$ and $|e_2|=1$ without unit-modulus roots. This numerical example makes no claim of automorphic realization. Branch B still needs its parameter and local criterion inputs. Its spectral and coefficient fields also retain the [spectrum comparisons](../cuspidal_spectrum/descrepancies.md).

**Effect on later steps** · Branch B is accounted for at the source-assembly level. Its comparison with standard representations depends on the cited inputs.

**Prerequisite records** · [Cuspidal spectrum](../cuspidal_spectrum/descrepancies.md) · [Local exponent criterion](../../LocalTheory/casselman_criterion/descrepancies.md) · [Global modeled temperedness](../../Ramanujan/global_temperedness/descrepancies.md)

**Verification scope** · Mathematical and pinned-source comparison. Lean was not rerun.
