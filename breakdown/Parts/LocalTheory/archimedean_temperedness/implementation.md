# Archimedean temperedness

**Prerequisites** · [Haar measures on special linear groups](../haar_measure/implementation.md)

## Mathematical formulation

For a radial character $r^s$ with $r>0$ and $s\in\mathbb C$,

$$
|r^s|=r^{\operatorname{Re}s},\qquad
\sup_{r>0}|r^s|<\infty\iff\operatorname{Re}s=0.
$$

Positive real part causes growth at infinity and negative real part causes growth at zero. On the operator side let $H=\mathrm{SL}_n(K)$ for $K=\mathbb R$ or $\mathbb C$, and let $\lambda_H$ denote left translation on $L^2(H)$. Weak containment of the restricted unitary representation means

$$
\left\|\int_H h(g)\pi(g)\,dg\right\|_{\mathrm{op}}
\le\left\|\int_H h(g)\lambda_H(g)\,dg\right\|_{\mathrm{op}}
\quad(h\in C_c(H)).
$$

The local comparison theorem connects these two tests for the modules under consideration. The radial calculation alone only checks the parameter side.

## Connection to the source

In a bounded archimedean Weil parameter, the radial characters have exponent of real part zero. A radial power with a nonzero real part grows either toward zero or toward infinity. The source compares this parameter condition with several statements about the associated unitary module. On the analytic side it obtains weak regularity by comparing integrated coefficient operators on $\mathrm{SL}_n$ with its left regular representation, and uses coefficient integrability and Kunze–Stein for the other directions. The operator criterion concerns the restriction to the determinant-one subgroup.

**Sources** · [Temperedness predicates](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/Challenge.lean#L31389-L31416) · [Coefficient integrability and weak containment](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/Results/AllFields/ArchimedeanComponents/CoefficientDecay.lean#L91-L99) · [Cowling–Haagerup–Howe, Theorem 1](https://www.isibang.ac.in/~soumyashant/misc/collected-works-of-haagerup/1980s/1988_Almost_L2_matrix_coefficients.pdf#page=2)

[Discrepancy record](descrepancies.md)
