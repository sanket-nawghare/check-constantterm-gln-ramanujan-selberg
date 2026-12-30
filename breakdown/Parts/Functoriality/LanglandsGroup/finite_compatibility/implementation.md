# Finite-place compatibility and vanishing exponents

**Prerequisites** · [Global datum](../datum_construction/implementation.md) · [Local exponent conditions](../../../LocalTheory/casselman_criterion/implementation.md)

## Mathematical formulation

Write $\Phi$ for the multiset of blocks $(\rho,j,t)$, with length $j+1$ and real twist $t$. The character comparison and injectivity used in the source give a multiset identity with the integral circle weights $M$,

$$
\biguplus_{(\rho,j,t)\in\Phi}
\{(\rho,t+j/2-r):0\le r\le j,\ r\in\mathbb Z\}
=\{(\rho,m/2):(\rho,m)\in M\}.
$$

For each block take $r=0$. Some integer $m$ then satisfies

$$
t+j/2=m/2\quad\Longrightarrow\quad 2t=m-j\in\mathbb Z.
$$

The separate bound $|t|<1/2$ gives $|m-j|<1$, forcing $m=j$ and $t=0$. A non-strict bound would allow $t=\pm1/2$. Both the multiset identity and strict estimate are required.

## Connection to the source

For a finite-place block of length $j+1$ and real twist $t$, the highest expanded exponent is $t+j/2$. The source obtains equality of the two expanded multisets by injectivity of character comparison. The circle-weight expansion places that highest exponent in $\frac12\mathbb Z$, hence $t\in\frac12\mathbb Z$. The separate strict bound $|t|<1/2$ leaves $t=0$. The arithmetic deduction is valid for every block once the character identity and strict estimate apply.

**Sources** · [Circle-weight comparison](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/Reciprocity/LocalLanglands/Weights/Main.lean#L41-L60) · [Finite compatibility](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/Reciprocity/LocalLanglands/Weights/Main.lean#L131-L141)

[Discrepancy record](descrepancies.md)
