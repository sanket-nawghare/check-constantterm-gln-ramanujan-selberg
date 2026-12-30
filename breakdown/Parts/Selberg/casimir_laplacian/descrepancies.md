# Discrepancy record · The rank-two Casimir and hyperbolic Laplacian

[Mathematical reconstruction](implementation.md)

**No rank-two real normalization discrepancy found.** This calculation checks the weight-zero operator used by branch D.

## Mathematical check

Test the operator on $h(x+iy)=y^s$. With $X=x\partial_x+y\partial_y$, $P=\partial_x$ and $Q=(y^2-x^2)\partial_x-2xy\partial_y$ one obtains

$$
X^2h=s^2h,\qquad PQh=-2sh,\qquad QPh=0,\qquad
-\tfrac12(2X^2+PQ+QP)h=s(1-s)h .
$$

At $s=1/2+ir$ this gives $1/4+r^2$. This independent sign and scale test complements the [full differential identity](implementation.md#mathematical-formulation), which also checks mixed derivatives. The test function itself need not be cuspidal.

**Effect on later steps** · Supplies the eigenvalue-preserving step of the classical lift.

**Verification scope** · Mathematical and pinned-source comparison. Lean was not rerun.
