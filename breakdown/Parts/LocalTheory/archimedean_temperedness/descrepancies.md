# Discrepancy record · Archimedean temperedness

[Mathematical reconstruction](implementation.md)

**Open identification — OPEN-COEF-01.** The restriction criterion and weak containment on the full general linear group are different formulations. The root register gives the amenable-quotient bridge and identifies the remaining Hilbert-space and coefficient comparisons.

## Mathematical check

Set $G=\mathrm{GL}_n(F_v)$ and $H=\mathrm{SL}_n(F_v)$. Write $\prec$ for weak containment. Since $G/H\simeq F_v^\times$ is abelian, its trivial representation is weakly contained in its regular representation. For a unitary $\pi$ with $\pi|_H\prec\lambda_H$, induction and the tensor identity give

$$
\pi\prec\pi\otimes\lambda_{G/H}
\simeq\operatorname{Ind}_H^G(\pi|_H)
\prec\operatorname{Ind}_H^G\lambda_H\simeq\lambda_G .
$$

Here the quotient action is inflated to $G$. The premise concerns the entire local restriction. To use a single global diagonal coefficient, one must still identify its Hilbert pairing, pass from the cyclic space to the full restriction, and identify the local factor. These are the remaining checks in OPEN-COEF-01.

**Effect on later steps** · Carries OPEN-COEF-01 into the archimedean component and the published interpretation of global temperedness.

**Prerequisite records** · [Haar measures on special linear groups](../haar_measure/descrepancies.md)

**Verification scope** · Mathematical and pinned-source comparison. Lean was not rerun.
