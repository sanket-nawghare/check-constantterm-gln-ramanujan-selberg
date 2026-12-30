# Discrepancy record · Casselman exponent criterion

[Mathematical reconstruction](implementation.md)

**Open theorem-level comparison.** The normalization and weak inequality agree. The full matching of the maximal-parabolic tests to the segment criterion and imported decay estimates remains open.

## Mathematical check

For the upper parabolic of type $(i,n-i)$ and $a_i=\operatorname{diag}(\varpi I_i,I_{n-i})$, conjugation multiplies each of $i(n-i)$ coordinates by $\varpi$. With $|\varpi|=q^{-1}$ the test on an unnormalized Jacquet eigenvalue $c$ is

$$
\delta_P(a_i)^{-1/2}|c|\le1
\iff q^{i(n-i)/2}|c|\le1
\iff |c|\le q^{-i(n-i)/2}.
$$

Equality is allowed. The remaining comparison for the generic unitary representations in the source is between these inequalities for **all** relevant $i,c$ and vanishing of all real segment twists. The modulus calculation alone gives neither the list of exponents nor the coefficient decay theorem.

**Effect on later steps** · Branch B can use this as its modeled local criterion. Its independent reconstruction still depends on the maximal-parabolic and segment comparison.

**Prerequisite records** · [Haar measures on special linear groups](../haar_measure/descrepancies.md)

**Verification scope** · Mathematical and pinned-source comparison. Lean was not rerun.
