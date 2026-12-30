# Cuspidal spectrum and spectral projections

**Prerequisites** · [Local factors](../restricted_tensor_product/implementation.md) · [Transfer-dependent spectrum inputs](../../Functoriality/Transfers/adelic_transfer_comparison/implementation.md) · [Every-place spectral input](../../Ramanujan/unramified_bound/implementation.md)

## Mathematical formulation

For fixed unitary central character $\omega$ write $\mathcal H$ for the cuspidal Hilbert space. Let $P_j$ project onto a closed irreducible summand $\mathcal H_j$ in the discrete decomposition, with repeated copies indexed separately,

$$
\mathcal H=\widehat{\bigoplus}_j\mathcal H_j,\qquad
f=\sum_j P_j f,\qquad \|f\|^2=\sum_j\|P_j f\|^2.
$$

If $Tf=\lambda f$ and $P_j$ commutes with $T$ on the relevant domain, then

$$
T(P_j f)=P_j(Tf)=\lambda P_j f.
$$

For $f\ne0$ the norm identity gives a nonzero projection. The same projection retains all simultaneous eigenvalues whenever each operator commutes with it. Finiteness of the expansion for the particular smooth vectors in the source needs a separate argument.

For a sesquilinear coefficient $B_g(u,v)$ linear in the first variable, put $Q_g(w)=B_g(w,w)$. Expansion gives

$$
B_g(u,v)=\frac14\sum_{r=0}^3 i^r Q_g(u+i^r v).
$$

Thus integrability in $L^{2+\epsilon}$ for all four diagonal terms implies it for the mixed coefficient.

## Connection to the source

Use the Petersson realization with a fixed unitary central character. The source uses invariant quotient measure and the decomposition into irreducible cuspidal summands. For a smooth cusp eigenfunction it writes a finite sum of pieces, and operators preserving the summands preserve the eigenvalue after projection. The matrix-coefficient calculation uses polarization to pass from integrable diagonal coefficients to mixed coefficients after identifying the quotient pairing.

**Sources** · [Petersson and quotient coefficients](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/Results/Clauses/AutomorphicForms/Eigenforms/CuspidalSpectrum.lean#L38-L77) · [Cuspidal pieces](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/Results/AllFields/ClassicalForms/Spectrum.lean#L32-L79)

[Discrepancy record](descrepancies.md)
