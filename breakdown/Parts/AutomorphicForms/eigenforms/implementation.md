# Eigenforms over a modeled number field

**Prerequisites** · [Cuspidal spectrum](../cuspidal_spectrum/implementation.md) · [Local exponent criterion](../../LocalTheory/casselman_criterion/implementation.md) · [Global modeled temperedness](../../Ramanujan/global_temperedness/implementation.md)

## Mathematical formulation

Let $f\ne0$ be spherical at $v$ and $T_i f=c_i f$ for the unnormalized double-coset operator. With $|\alpha_j|=1$ for the attached local parameters,

$$
\begin{aligned}
|c_i|&=q_v^{i(n-i)/2}
\left|\sum_{\substack{S\subseteq\{1,\ldots,n\}\\\#S=i}}
\prod_{j\in S}\alpha_j\right|\\
&\le q_v^{i(n-i)/2}\sum_{\#S=i}1
=\binom ni q_v^{i(n-i)/2}.
\end{aligned}
$$

The count is over positions, so repeated parameters still contribute separately. For $n=2$ and $i=1$ this gives $|c_1|\le2\sqrt{q_v}$. This proves the numerical implication used in the Hecke field of the record. The spectrum, local criteria, Selberg and Artin fields require their own inputs.

## Connection to the source

The assembly first obtains forms and the spectrum for a positive rank over a modeled field. For a unitary cuspidal representation it combines the shared modeled temperedness with the local Jacquet criterion and Casimir calculation. The Hecke bound comes from the unit-circle condition and the triangle inequality on the elementary symmetric sums. The fieldwise Selberg result, the local coefficient comparisons and the Artin comparison occupy distinct fields of the resulting record. The principal-level Laplace statement is projected from the upstream analytic package separately.

**Sources** · [Seven fields of OverField](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/Challenge.lean#L22882-L22889) · [Assembly](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/Results/Clauses/AutomorphicForms/Eigenforms/Assembly.lean#L9-L15) · [Temperedness, Hecke, and Casimir inputs](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/Results/Clauses/AutomorphicForms/Eigenforms/TemperedBounds.lean#L27-L88)

[Discrepancy record](descrepancies.md)
