# Casselman exponent criterion

**Prerequisites** · [Haar measures on special linear groups](../haar_measure/implementation.md)

## Mathematical formulation

Take $1\le i<n$ and $a_i=\operatorname{diag}(\varpi I_i,I_{n-i})$. For the upper block parabolic $P_i$, the unipotent coordinate $X$ has $i(n-i)$ entries. Conjugation sends $X$ to $\varpi X$, so

$$
\delta_{P_i}(a_i)=|\varpi|^{i(n-i)}=q^{-i(n-i)}.
$$

For an eigenvalue $c$ on the unnormalized Jacquet module the normalized character value is $\delta_{P_i}(a_i)^{-1/2}c$. The weak inequality in this contracting direction becomes

$$
|q^{i(n-i)/2}c|\le1
\iff |c|\le q^{-i(n-i)/2}.
$$

The criterion tests every relevant exponent for every such $i$. For $n=2$ this gives $|c|\le q^{-1/2}$. The equivalence with coefficient decay requires the representation-theoretic criterion in the linked sources.

## Connection to the source

For the upper-block parabolic with block sizes $i,n-i$, conjugation by $\operatorname{diag}(\varpi I_i,I_{n-i})$ scales its unipotent radical by the modulus $q^{-i(n-i)}$. If $c$ is the unnormalized Jacquet eigenvalue, the normalized one is $q^{i(n-i)/2}c$. The inequality in the source is the weak bound on that normalized eigenvalue. The source compares smooth dual vectors with inner-product vectors using compact-open averaging, applies coefficient decay in one direction and the Jacquet converse in the other, and separately compares the bound with zero segment exponents under genericity and unitarity.

**Sources** · [Exponent bound](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/Challenge.lean#L6228-L6236) · [Coefficient comparison](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/Results/Clauses/AutomorphicForms/Eigenforms/LocalTemperedness.lean#L107-L163) · [Casselman, §4.4](https://www.uni-muenster.de/imperia/md/content/theoretische_mathematik/topologie/casselma.pdf)

[Discrepancy record](descrepancies.md)
