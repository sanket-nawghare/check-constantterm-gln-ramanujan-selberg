# Discrepancy record · Nonzero classical eigenform existence

[Mathematical reconstruction](implementation.md)

**Open construction — OPEN-QTR-01.** Nonvanishing and the location of the witness are checked. The independent justification of the Artin and descent input is still open.

## Mathematical check

For fixed $F$ and each prescribed weight $k$, let $E(k,\mu)$ mean that some level, character and eigenvalues admit a simultaneous eigenform $f\ne0$ with parameter $\mu$. The projection used in G is

$$
\big(\forall k,\ E(k,\mu_*)\big)\Rightarrow
\big(\forall k\ \exists\mu,\ E(k,\mu)\big),
\qquad \mu_*(w)=[F_w:\mathbb R]^2/4 .
$$

The implication just chooses $\mu=\mu_*$. The equations $T_vf=b_vf$ alone also admit $f=0$, so the explicit nonzero field is essential. The open part is obtaining a compatible irreducible Artin representation for every $k$ and retaining a nonzero vector through descent. The selected conclusion need not specify $\mu_*$.

**Effect on later steps** · Affects G’s additional existence assertion. Neither the lift into D nor the exclusion of the discrete-series alternative uses this existence field.

**Prerequisite records** · [Classical Hecke comparison](../classical_hecke/descrepancies.md) · [Cuspidal realization](../../AutomorphicForms/cuspidal_spectrum/descrepancies.md)

**Verification scope** · Mathematical and pinned-source comparison. Lean was not rerun.
