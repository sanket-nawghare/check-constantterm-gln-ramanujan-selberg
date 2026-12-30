# The rank-two Casimir and hyperbolic Laplacian

## Mathematical formulation

For a smooth function $h$ on $\mathbb H$, set $X=x\partial_x+y\partial_y$, $P=\partial_x$ and $Q=(y^2-x^2)\partial_x-2xy\partial_y$. Applying the product rule gives

$$
\begin{aligned}
2X^2h&=2x^2h_{xx}+4xyh_{xy}+2y^2h_{yy}+2xh_x+2yh_y,\\
(PQ+QP)h&=2(y^2-x^2)h_{xx}-4xyh_{xy}-2xh_x-2yh_y.
\end{aligned}
$$

The diagonal matrix units contribute $X^2+(-X)^2$. Adding the off-diagonal terms yields

$$
-\tfrac12(2X^2+PQ+QP)h=-y^2(h_{xx}+h_{yy})=\Delta_{\mathbb H}h.
$$

With $h(w)=f(g\cdot w)$, evaluation at $w=i$ gives $(\Delta_G\phi)(g)=(\Delta_{\mathbb H}f)(g\cdot i)$ by invariance under hyperbolic isometries.

## Connection to the source

On the upper half-plane, the infinitesimal actions of $E_{11},E_{22},E_{12},E_{21}$ are $X,-X,P,Q$, where $X=x\partial_x+y\partial_y$, $P=\partial_x$, and $Q=(y^2-x^2)\partial_x-2xy\partial_y$. The first-order and mixed second-order terms in $2X^2+PQ+QP$ cancel, leaving $2y^2(\partial_x^2+\partial_y^2)$. The factor $-1/2$ in Lean gives the nonnegative hyperbolic Laplacian. For $\phi(g)=f(g\cdot i)$, evaluate the calculation on $w\mapsto f(g\cdot w)$ at $i$. Hyperbolic invariance gives the same eigenvalue at every $g$.

**Sources** · [Lie derivatives](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/Challenge.lean#L4000-L4007) · [Casimir operator](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/Challenge.lean#L4231-L4235) · [Hyperbolic Laplacian convention](https://sites.math.rutgers.edu/~sdmiller/sl3/sl3spectrum.pdf#page=7)

[Discrepancy record](descrepancies.md)
