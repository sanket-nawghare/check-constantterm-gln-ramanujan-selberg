# Norms of unramified parameters

**Part** · Branches A and B

## Mathematical formulation

For a one-dimensional bounded unramified constituent write $\eta=\rho(\mathrm{Frob})\in\mathbb C^\times$. Choose $M\ge1$ bounding the absolute values of all integral powers. For each positive integer $m$,

$$
|\eta|^m\le M,\qquad |\eta|^{-m}\le M
\quad\Longrightarrow\quad
M^{-1/m}\le|\eta|\le M^{1/m}.
$$

Both endpoints tend to one. Consequently for real block twists $t_j$ and residue cardinality $q>1$,

$$
\alpha_j=\eta_j q^{-t_j},\qquad
t_j=-\frac{\log|\alpha_j|}{\log q},\qquad
(\forall j,\ |\alpha_j|=1)\iff(\forall j,\ t_j=0).
$$

The inverse powers give the lower bound. Positive powers alone would allow $|\eta|<1$.

## Connection to the source

This prerequisite concerns the unit-circle calculation for the existing local parameter. Its inputs are the residue cardinality $q>1$, the definition of an unramified block, and boundedness of the block’s Weil representation. It does not require the global temperedness result.

An unramified block has segment length one and trivial inertia. Its bounded irreducible Weil constituent is one-dimensional. In the Lean proof, the unramified trace condition at the identity gives dimension one directly. Write $\eta$ for the scalar on Frobenius. Boundedness on all integral powers of Frobenius means both $\eta^m$ and $\eta^{-m}$ stay bounded as $m\to+\infty$, so $|\eta|=1$. [Unramified block definition](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/Functoriality/SmallRank/GaloisRepresentations/WeilDeligne/LocalParameters.lean#L12-L26) · [Unit modulus proof](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/Functoriality/Statements/AutomorphicForms/Parameters/StrongMultiplicityOne.lean#L48-L83)

For a block with real twist $t$, the parameter appearing in the Lean Satake multiset is $\alpha=\eta q^{-t}$. Thus $|\alpha|=q^{-t}$, and since $q>1$, $|\alpha|=1$ if and only if $t=0$. Applying this to every block proves the stated equivalence. The separate comparison to spherical Hecke eigenvalues is a consumer of this step. [Parameter and temperedness definitions](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/Functoriality/SmallRank/Statements/SymmetricPowerDeduction/LocalParameters.lean#L31-L35) · [Equivalence proof](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/Functoriality/Statements/AutomorphicForms/Parameters/StrongMultiplicityOne.lean#L84-L102) · [Standard target at unramified places](https://publications.ias.edu/sites/default/files/Perspectives%20on%20the%20Analytic%20Theory%20of%20L-functions.pdf#page=10)

[Discrepancy record](descrepancies.md)
