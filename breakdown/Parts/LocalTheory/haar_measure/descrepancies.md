# Discrepancy record · Haar measure on the special linear groups in branch E

[Mathematical reconstruction](implementation.md)

No discrepancy found in branch E. The prerequisites establish the group and topology required by Haar existence. The proof supplies the measure on the determinant kernel for precisely the fields in the Haar clause.

## Mathematical check

For $H=\ker(\det:\mathrm{GL}_n(K)\to K^\times)$ the exact existence check is

$$
\forall n\ge0,\ \forall K\in\{F_{\mathfrak p},\mathbb R,\mathbb C\},\
\exists\nu\ \text{left Haar on }H .
$$

Here $F$ and its finite place $\mathfrak p$ are arbitrary. For $n=0,1$ the group is trivial and $\delta_I$ works. For higher rank the closed kernel and Haar existence checks apply. This supplies the local measure only. The invariant probability measure on the adelic quotient is a separate input.

**Verification scope** · Mathematical and pinned-source check. Lean was not rerun.
