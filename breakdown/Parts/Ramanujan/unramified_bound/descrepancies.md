# Discrepancy record · Unramified bounds and the Gaussian-model input

[Mathematical reconstruction](implementation.md)

**Two separate validation paths.** A inherits OPEN-LD-01, OPEN-TR-01 and OPEN-RAM-01. The Gaussian route carries OPEN-GAUSS-01, since the analytic estimates and modeled-to-adelic comparison still need an independent mathematical reconstruction.

## Mathematical check

At a spherical place, A uses $\alpha_j=\eta_jq_v^{-t_j}$, $|\eta_j|=1$ and $t_j=0$. The Gaussian route instead needs a bound on its own parameters and a comparison preserving the full normalized polynomial,

$$
\prod_j(1-\alpha_jX)=\prod_j(1-\beta_jX),\qquad
|\beta_j|=1\ \forall j\quad\Rightarrow\quad|\alpha_j|=1\ \forall j .
$$

Here both sides have the same number of parameters. Unique factorization proves the implication. A first Hecke trace alone would be insufficient, since $(2,-2)$ and $(1,-1)$ have the same sum. The equality illustrates the comparison required. It does not prove the Gaussian bounds or the applicability of their cusp hypotheses.

**Effect on later steps** · D and the spectral route into G use the Gaussian-model input. The unramified Hecke conclusion in A uses the modeled global temperedness input instead.

**Prerequisite records** · [Modeled temperedness for A](../global_temperedness/descrepancies.md) · [Spherical Hecke comparison](../../LocalTheory/satake_parameters/descrepancies.md)

**Verification scope** · Mathematical and pinned-source comparison. Lean was not rerun.
