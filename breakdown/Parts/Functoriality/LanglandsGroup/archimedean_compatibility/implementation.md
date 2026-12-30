# Archimedean compatibility and vanishing exponents

**Prerequisites** · [Global datum](../datum_construction/implementation.md) · [Archimedean parameter normalization](../../../LocalTheory/archimedean_temperedness/implementation.md)

## Mathematical formulation

For angular weight $k\in\mathbb Z$ and radial parameter $t\in\mathbb C$ let $z=t+k/2$. Evaluating the character identity at $2\pi i$ and $0$ gives, for the multiset $L$ of shifted exponents,

$$
\sum_{z\in L}e^{4\pi i\operatorname{Re}z}=\#L
\quad\Longrightarrow\quad
\sum_{z\in L}\big(1-\cos(4\pi\operatorname{Re}z)\big)=0.
$$

Every summand is nonnegative, so each cosine equals one. Therefore

$$
2\operatorname{Re}z\in\mathbb Z,\qquad
2\operatorname{Re}t=2\operatorname{Re}z-k\in\mathbb Z,\qquad
|\operatorname{Re}t|<\tfrac12\Rightarrow\operatorname{Re}t=0.
$$

At a real place each original exponent occurs as the real part of a restricted complex parameter. The conclusion transfers back through that equality. The period identity and strict bound are inputs.

## Connection to the source

The source compares the sum of archimedean characters with a datum law that has period $2\pi i$ in the logarithmic coordinate. Extracting a character makes the shifted exponent, including half the integral angular weight, half-integral. Taking real parts leaves the radial exponent in $\frac12\mathbb Z$. The strict bound $|\operatorname{Re}(t)|<1/2$ then forces $\operatorname{Re}(t)=0$. The real-place case passes to the restriction of its parameter to complex units and recovers the same real exponent.

**Sources** · [Real and complex parameter comparisons](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/Reciprocity/LocalLanglands/Archimedean/Temperedness.lean#L22-L43) · [Temperedness from the period relation](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/Reciprocity/LocalLanglands/Archimedean/Temperedness.lean#L60-L88)

[Discrepancy record](descrepancies.md)
