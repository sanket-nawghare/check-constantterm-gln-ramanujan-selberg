# Lift of principal-level Maass forms

**Prerequisites** · [Level and cusp-width comparison](../principal_congruence_levels/implementation.md) · [Rank-two Casimir identity](../casimir_laplacian/implementation.md)

Given a nonzero weight-zero cusp eigenfunction \(f\) on \(\Gamma(N)\backslash\mathbb H\), set \(\phi(g)=f(g\cdot i)\) using the hyperbolic action on both determinant components. The lift is smooth, principal-congruence invariant on the left, and invariant on the right under orthogonal similitudes, which fix \(i\). Smoothness on the compact core and decay in the cusps give boundedness. The rank-two upper unipotent integral over a length-\(N\) interval vanishes by the zero Fourier constant term at the cusp. The Casimir calculation gives exactly the original eigenvalue. Thus \(\phi\) meets \(\texttt{LapFn}\) for branch D at that level.

**Sources** · [Group-side cusp predicate](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/Challenge.lean#L4164-L4173) · [Laplace eigenfunction predicate](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/Challenge.lean#L4231-L4235) · [Classical cusp characterization](https://personal.math.ubc.ca/~cass/research/pdf/Maass.pdf#page=2)

[Discrepancy record](descrepancies.md)
