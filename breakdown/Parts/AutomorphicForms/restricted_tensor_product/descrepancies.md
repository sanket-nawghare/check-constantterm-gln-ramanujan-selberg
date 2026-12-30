# Discrepancy record · Restricted tensor product and local factors

[Mathematical reconstruction](implementation.md)

**Supported algebraic statement.** OPEN-RAM-01 and OPEN-COEF-01 retain the comparison with the standard unitary cuspidal realization.

## Mathematical check

Let $m$ be the product map into $V$ and $q:V\to V/W$ the quotient map. The algebraic tests are $\ker(qm)=0$ and $\operatorname{im}(qm)=V/W$. A sufficient additional check for a unitary realization, with unit reference vectors and compatible normalizations, is

$$
\left\langle qm\Big(\bigotimes_v u_v\Big),qm\Big(\bigotimes_v w_v\Big)\right\rangle
=\prod_v\langle u_v,w_v\rangle_v .
$$

Only finitely many factors differ from $1$. Such an identity on pure tensors extends by linearity and completion if the image is dense. The algebraic tests alone do not establish the pairing or density in the classical Hilbert space.

**Effect on later steps** · Supplies the local-factor framework used by the model comparison and archimedean component.

**Prerequisite records** · [Spherical vectors and Hecke parameters](../../LocalTheory/satake_parameters/descrepancies.md)

**Verification scope** · Mathematical and pinned-source comparison. Lean was not rerun.
