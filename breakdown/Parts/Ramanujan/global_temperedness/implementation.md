# Global temperedness in the model

**Prerequisites** · [Cuspidal model comparison](../model_comparison/implementation.md) · [Finite compatibility](../../Functoriality/LanglandsGroup/finite_compatibility/implementation.md) · [Archimedean compatibility](../../Functoriality/LanglandsGroup/archimedean_compatibility/implementation.md)

## Mathematical formulation

Fix a unitary cuspidal object $\pi$ over $F$. For the singleton isobaric sum $A=[\pi]$ the multiset union over summands at any place $v$ is just the parameter of $\pi_v$. Applying the two compatibility arguments to this same $A$ gives

$$
\begin{aligned}
v\nmid\infty&:\quad t=0 &&\text{for every block }(\rho,j,t),\\
v\mid\infty&:\quad \operatorname{Re}t=0 &&\text{for every radial exponent }t.
\end{aligned}
$$

For $H_v=\mathrm{SL}_n(F_v)$ the coefficient condition sought in the model has the form

$$
\forall v\ \exists u\ne0\ \forall\epsilon>0,\qquad
\int_{H_v}|\langle\pi_v(h)u,u\rangle|^{2+\epsilon}\,dh<\infty.
$$

Here the vector may depend on the place. Passing from parameter statements to coefficients requires the local comparison and the realization of the pairing. The additional comparison with classical $\mathrm{GL}_n$ temperedness is tracked separately.

## Connection to the source

Regard a unitary cuspidal object as a singleton isobaric family. Apply the datum's parameter-existence law to this family and extract its only summand from the finite, real and complex compatibility statements. The source obtains the modeled all-place zero-exponent condition. The transport then supplies a nonzero vector with an almost-square-integrable coefficient along each local special linear subgroup and transfers parameter-data temperedness. To interpret the result classically, one needs the standard cuspidal realization and the passage from weak containment on the determinant kernel to the full local group.

**Sources** · [Singleton argument](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/Reciprocity/LocalLanglands/Consequences/GlobalCorrespondence.lean#L88-L94) · [Transport to the modeled coefficient condition](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/Functoriality/Statements/AutomorphicForms/Parameters/BoundedTempered.lean#L95-L124) · [Use in Ramanujan’s clause](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/Results/Clauses/NumberFields/ReciprocityModels/RamanujanGrandRiemann.lean#L25-L39)

[Discrepancy record](descrepancies.md)
