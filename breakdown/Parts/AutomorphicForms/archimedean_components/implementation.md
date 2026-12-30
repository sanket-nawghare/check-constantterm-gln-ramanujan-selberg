# Archimedean components of a cuspidal representation

**Prerequisites** · [Archimedean temperedness](../../LocalTheory/archimedean_temperedness/implementation.md) · [Global modeled parameter](../../Ramanujan/global_temperedness/implementation.md) · [Hilbert realization](../cuspidal_spectrum/implementation.md)

## Mathematical formulation

Fix an infinite place $v$, the local inclusion $j_v$ and a unitary component $\sigma$. Let $T,T'$ be the source's maps of finite vectors into the automorphic space. On $X=G(\mathbb A_F)/(G(F)Z(\mathbb A_F))$ with invariant probability measure, the pairing identity is

$$
\int_X (Tu)(y^{-1}j_v(g))\,
\overline{(T' w)(y^{-1})}\,d\mu(y)
=c_{T,T'}\langle\sigma(g)u,w\rangle.
$$

Here $y$ denotes a representative. For $T=T'$, $g=1$ and $u=w$ with $Tu\ne0$, the comparison yields $c_{T,T}=\|Tu\|_2^2/\|u\|^2>0$. Hence a coefficient estimate transfers by dividing by a fixed scalar.

For an attached parameter $a$, the local comparison includes

$$
\operatorname{Re}t=0\ \text{for all radial exponents}
\iff \sup_x\|a(x)\|_{\mathrm{op}}<\infty
\iff \sigma|_{\mathrm{SL}_n(F_v)}\prec\lambda_{\mathrm{SL}_n(F_v)}.
$$

The symbol $\prec$ denotes weak containment. This uses the local equivalences and the identification of the received parameter.

## Connection to the source

The proof compares the finite vectors of the received standard module with an irreducible local Hilbert representation. The Petersson calculation identifies the relevant adelic pairing with a scalar multiple of its coefficient. It then transports the received archimedean parameter and uses the local equivalences to obtain the weak-regularity and decay conditions. The proof also packages existence of a cuspidal object in every rank as a separate field.

**Sources** · [Local and global assembly](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/Results/AllFields/ArchimedeanComponents/Main.lean#L18-L26) · [Component and Petersson comparison](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/Results/AllFields/ArchimedeanComponents/Components.lean#L16-L37) · [Statement of local and global comparisons](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/Challenge.lean#L31406-L31436)

[Discrepancy record](descrepancies.md)
