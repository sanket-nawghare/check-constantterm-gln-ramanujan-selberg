# Discrepancy record · Norms of unramified parameters

[Mathematical reconstruction](implementation.md)

No discrepancy found in the local norm calculation. The exponent-zero condition and the unit-circle condition agree for the unramified block normalization used by Lean. The bridge from the Hecke action to this local parameter remains a separate check. No finding from the norm calculation propagates to that bridge.

## Mathematical check

A bounded unramified scalar $\eta$ satisfies $|\eta|^m\le C$ for all $m\in\mathbb Z$. For $m>0$ this gives $\big|\log |\eta|\big|\le(\log C)/m$, hence $|\eta|=1$. In the source convention,

$$
\log|\eta q^{-t}|=-t\log q,\qquad q>1,\quad t\in\mathbb R.
$$

The vanishing of either side forces $t=0$. Using only nonnegative powers would miss the case $0<|\eta|<1$. This test assumes the one-dimensional unramified constituent.

**Verification scope** · Mathematical and pinned-source check. Lean was not rerun.
