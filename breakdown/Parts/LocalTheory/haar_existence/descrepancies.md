# Discrepancy record · Existence of left Haar measure

[Mathematical reconstruction](implementation.md)

No discrepancy found. Mathlib supplies the standard left Haar properties for the chosen measure. The proof branch asserts existence and does not require a choice of normalization.

## Mathematical check

For a left Haar measure $\mu$ and $0<c<\infty$, every Borel set $E$ and every group element $g$ satisfy

$$
(c\mu)(gE)=c\mu(E),\qquad
\int |h|^p\,d(c\mu)=c\int |h|^p\,d\mu\quad(2<p<\infty).
$$

The first identity uses left translation. The second shows why choosing a different Haar normalization cannot change the later integrability test. A probability normalization on a noncompact group is unnecessary.

**Verification scope** · Mathematical and pinned-source check. Lean was not rerun.
