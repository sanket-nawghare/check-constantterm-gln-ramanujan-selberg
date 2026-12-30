# Discrepancy record · Congruence subgroup invariance

[Mathematical reconstruction and counterexample](implementation.md)

## SEL-LEVEL-01 · The two invariance hypotheses cover different forms

**Confirmed mismatch of scope.** The rational comparison in branch G starts from `IsMaassForm 0 χ μ f`, which requires `Gamma0 N` equivariance with a Dirichlet character. The published claim includes all weight-zero cusp eigenfunctions at principal levels. The reconstruction gives a principal-level eigenfunction excluded by the rational predicate at every level because translation by one changes the function. [Rational predicate](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/Challenge.lean#L31107-L31112) · [Comparison field](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/Challenge.lean#L31119-L31123) · [Published claim](https://publications.ias.edu/sites/default/files/Perspectives%20on%20the%20Analytic%20Theory%20of%20L-functions.pdf#page=10)

**Effect on the parent and final assembly.** This blocks directly substituting an arbitrary principal-level eigenfunction into G’s rational comparison. The counterexample concerns the input to G’s rational comparison and makes no claim about its Laplace eigenvalue relative to the bound. D uses a distinct principal-level predicate. The [classical Maass lift](../classical_maass_forms/implementation.md) verifies that a classical principal-level eigenfunction gives a rank-two `LapFn` with the same eigenvalue, including the cusp condition and Laplacian normalization. The [assembly assessment](../../Assembly/ramanujan_selberg/descrepancies.md) records the effect on the final claim. [D’s principal congruence invariance](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/Challenge.lean#L4166-L4171) · [D’s eigenfunction predicate](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/Challenge.lean#L4231-L4235)

**Verification scope** · Mathematical counterexample to the reverse coverage implication. The linked lift supplies the comparison for D’s statement. The upstream proof of D has its own open items.
