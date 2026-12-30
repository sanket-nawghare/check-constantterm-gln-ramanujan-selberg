# Lift of principal-level Maass forms

**Prerequisites** · [Level and cusp-width comparison](../principal_congruence_levels/implementation.md) · [Rank-two Casimir identity](../casimir_laplacian/implementation.md)

## Mathematical formulation

For $g=\begin{pmatrix}a&b\\c&d\end{pmatrix}$ put $w=z$ when $\det g>0$ and $w=\bar z$ otherwise. Define

$$
g\cdot z=\frac{aw+b}{cw+d},\qquad
\operatorname{Im}(g\cdot z)=\frac{|\det g|\operatorname{Im}z}{|cw+d|^2},
\qquad \phi(g)=f(g\cdot i).
$$

For $\gamma\in\Gamma(N)$ and $oo^{\mathsf T}=tI$ with $o$ invertible, $o\cdot i=i$, so $\phi(\gamma go)=\phi(g)$. The matrices $\left(\begin{smallmatrix}y&x\\0&1\end{smallmatrix}\right)$ send $i$ to $x+iy$ for $y>0$, so $\phi\ne0$. Writing $g\cdot i=x+iy$ and $n(u)=\left(\begin{smallmatrix}1&u\\0&1\end{smallmatrix}\right)$, for every $\sigma\in\mathrm{SL}_2(\mathbb Z)$,

$$
\int_0^N\phi(\sigma n(u)g)\,du
=\int_x^{x+N}f(\sigma(s+iy))\,ds=0.
$$

This is the zero constant term at the cusp $\sigma\infty$. The Casimir identity gives $\Delta_G\phi(g)=(\Delta_{\mathbb H}f)(g\cdot i)=\lambda\phi(g)$. Together with boundedness and smoothness these are the rank-two lift conditions.

## Connection to the source

Given a nonzero weight-zero cusp eigenfunction $f$ on $\Gamma(N)\backslash\mathbb H$, set $\phi(g)=f(g\cdot i)$ using the hyperbolic action on both determinant components. The lift is smooth, principal-congruence invariant on the left, and invariant on the right under orthogonal similitudes, which fix $i$. Smoothness on the compact core and decay in the cusps give boundedness. The rank-two upper unipotent integral over a length-$N$ interval vanishes by the zero Fourier constant term at the cusp. The Casimir calculation gives exactly the original eigenvalue. Thus $\phi$ meets $\texttt{LapFn}$ for branch D at that level.

**Sources** · [Group-side cusp predicate](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/Challenge.lean#L4164-L4173) · [Laplace eigenfunction predicate](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/Challenge.lean#L4231-L4235) · [Classical cusp characterization](https://personal.math.ubc.ca/~cass/research/pdf/Maass.pdf#page=2)

[Discrepancy record](descrepancies.md)
