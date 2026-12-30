# Discrepancy record · Construction of the global Langlands datum

[Mathematical reconstruction](implementation.md)

**Open construction — OPEN-LD-01 and OPEN-TR-01.** The constructor is located, but the existence and matching laws of the assembled global datum have not been independently derived from the stated analytic inputs.

## Mathematical check

Let $\mathcal T$ denote the transfers and let $C_v(D,\rho,Y)$ abbreviate the relevant local character comparisons with their embedding hypotheses. The construction requires a common datum and an attached parameter for each eligible family $Y$. Schematically the required order is

$$
\mathcal T\Longrightarrow
\exists D\ \forall Y\ \exists\rho,\quad
\mathrm{Attached}_D(\rho,Y)\land\forall v,\ C_v(D,\rho,Y).
$$

This abbreviates the datum laws and their application to eligible unitary families. Separate choices $\forall v\,\exists D_v,\rho_v$ would not supply that conclusion. OPEN-LD-01 concerns the common construction, including the comparison of finite and infinite characters. The transfer premise carries OPEN-TR-01.

**Effect on later steps** · The finite and infinite compatibility arguments can be translated conditional on this witness. Their unconditional application retains both open items.

**Prerequisite records** · [Adelic transfer comparison](../../Transfers/adelic_transfer_comparison/descrepancies.md)

**Verification scope** · Mathematical and pinned-source comparison. Lean was not rerun.
