# Assembly of the six Ramanujan–Selberg clauses

**Prerequisites** · [A · Model Ramanujan](../../Ramanujan/global_temperedness/implementation.md) · [A · Unramified consequence and D input](../../Ramanujan/unramified_bound/implementation.md) · [B · Eigenforms](../../AutomorphicForms/eigenforms/implementation.md) · [C · Archimedean components](../../AutomorphicForms/archimedean_components/implementation.md) · [D · Laplace and G’s spectral conclusion](../../Selberg/weight_zero_bound/implementation.md) · [E · Haar measure](../../LocalTheory/haar_measure/implementation.md) · [G · Classical Hecke](../../Selberg/classical_hecke/implementation.md) · [G · Classical existence](../../Selberg/classical_existence/implementation.md)

## Mathematical formulation

Write $A,B,C,D,E,G$ for the six clauses in source order. With $\mathcal L$ denoting the local Langlands data hypothesis and $F$ ranging over number fields, their logical structure is

$$
\begin{aligned}
A&=\forall a,\epsilon,r,\quad \mathcal L(a,\epsilon,r)\Rightarrow
\forall F,\ \mathrm{Ramanujan}(r,F),\\
B&=\forall k\ \text{modeled},\ \forall n>0,\quad\mathrm{OverField}(k,n),\\
C&=\forall F,\quad\mathrm{Infinity.Result}(F),\\
D&=\mathrm{Laplace},\qquad E=\mathrm{SpecialLinearHaarMeasure.Result},\\
G&=\mathrm{SelbergBoundClassicalForms}.
\end{aligned}
$$

For a unitary cuspidal $\pi$, A requires temperedness of $\pi$, temperedness of every corresponding parameter and unit modulus of every supplied Satake root. G combines fieldwise Selberg, hyperbolic and Hecke statements, existence for each weight, and the rational comparison for every $N>0$.

$$
\frac{p_A:A\quad p_B:B\quad p_C:C\quad p_D:D\quad p_E:E\quad p_G:G}
{A\land(B\land(C\land(D\land(E\land G))))}
$$

Conjunction introduction supplies the final statement once all six witnesses are given. Projecting D and applying the rank-two lift gives the principal-level bound. This implication does not require reversing the rational character-law inclusion in G. Independent validation of the witnesses remains a separate question.

## Connection to the source

The solution joins six existing proof terms by conjunction introduction. A uses the modeled all-place result and the unramified comparison. B and C assemble the corresponding spectral and component data. D takes the group-side Laplace result, E supplies Haar measure, and G selects the classical spectral, Hecke, nonemptiness and rational comparison fields. E’s classical construction was checked directly. The rank-two bridge from D gives the published principal-level bound if the pinned theorem is supplied. The passage from A to the published all-place Ramanujan statement retains the standard cuspidal model and coefficient checks.

**Sources** · [Solution declaration](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/Results/Main.lean#L127-L130) · [Matching challenge declaration](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/Challenge.lean#L37630-L37632) · [Independent formal verification record](https://math.mit.edu/~drew/gln/)

[Discrepancy record](descrepancies.md)
