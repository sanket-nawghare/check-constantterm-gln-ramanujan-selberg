# Ramanujan–Selberg conjectures

## Generalized Ramanujan conjecture for \(\mathrm{GL}_n\)

Let \(F\) be any number field, \(\mathbb A_F\) its ring of adeles, and \(n\ge 1\). Let \(\pi=\bigotimes_v' \pi_v\) be an irreducible cuspidal automorphic representation of \(\mathrm{GL}_n(\mathbb A_F)\) with unitary central character. The conjecture asserts that

$$
\pi_v \text{ is tempered as a representation of } \mathrm{GL}_n(F_v)
\qquad\text{for every place }v\text{ of }F.
$$

Here \(F_v\) is the completion at \(v\). A unitary representation of a local group \(G\) is tempered if it is weakly contained in the regular representation on \(L^2(G)\). The quantifier covers the archimedean and finite places, including the ramified places. [Peter Sarnak, *Notes on the Generalized Ramanujan Conjectures*, §2, pp. 662–663](https://web.math.princeton.edu/sarnak/FieldNotesCurrent.pdf#page=5)

At a finite place where \(\pi_v\) is unramified, let \(\alpha_{v,1},\dots,\alpha_{v,n}\) be its Satake parameters in the unitary normalization, so \(L(s,\pi_v)=\prod_{j=1}^n(1-\alpha_{v,j}q_v^{-s})^{-1}\), where \(q_v\) is the residue field cardinality. At such a place, the conjectural temperedness condition is equivalent to

$$
|\alpha_{v,j}|=1 \qquad (1\le j\le n).
$$

[Henryk Iwaniec and Peter Sarnak, *Perspectives on the Analytic Theory of \(L\)-Functions*, §4(C), p. 714](https://publications.ias.edu/sites/default/files/Perspectives%20on%20the%20Analytic%20Theory%20of%20L-functions.pdf#page=10)

## Selberg’s \(1/4\) eigenvalue conjecture

Let \(\Gamma\) be a congruence subgroup of \(\mathrm{SL}_2(\mathbb Z)\), meaning it contains \(\Gamma(N)=\{\gamma\in\mathrm{SL}_2(\mathbb Z):\gamma\equiv I\pmod N\}\) for some \(N\ge 1\). On the upper half-plane \(\mathbb H=\{x+iy:y>0\}\), use the nonnegative hyperbolic Laplacian

$$
\Delta=-y^2\left(\frac{\partial^2}{\partial x^2}+\frac{\partial^2}{\partial y^2}\right).
$$

The conjecture asserts that for every such \(\Gamma\) and every nonzero weight-zero Maass cusp form \(f\) on \(\Gamma\backslash\mathbb H\),

$$
\Delta f=\lambda f
\quad\Longrightarrow\quad
\lambda\ge \frac14.
$$

Equivalently, the bound holds for every eigenvalue of \(\Delta\) on the cuspidal subspace \(L^2_{\mathrm{cusp}}(\Gamma\backslash\mathbb H)\) at every principal level \(\Gamma(N)\). The principal-level statement suffices because a cusp form for \(\Gamma\) lifts to a cusp form of the same eigenvalue for any \(\Gamma(N)\subseteq\Gamma\). [Iwaniec and Sarnak, §4(C3), equation (36), p. 714](https://publications.ias.edu/sites/default/files/Perspectives%20on%20the%20Analytic%20Theory%20of%20L-functions.pdf#page=10) · [Stephen D. Miller, *On the Existence and Temperedness of Cusp Forms for* \(\mathrm{SL}_3(\mathbb Z)\), §2.1, Laplacian convention](https://sites.math.rutgers.edu/~sdmiller/sl3/sl3spectrum.pdf#page=7)

## How the statements are related

The Selberg conjecture is the weight-zero spectral formulation of the archimedean temperedness condition for cuspidal \(\mathrm{GL}_2/\mathbb Q\). In the spherical rank-two case the local parameters are \((s,-s)\), and \(\lambda=\tfrac14-s^2\). The condition \(s\in i\mathbb R\) is equivalent to \(\lambda\ge\tfrac14\). [Iwaniec and Sarnak, §4(C3), p. 714](https://publications.ias.edu/sites/default/files/Perspectives%20on%20the%20Analytic%20Theory%20of%20L-functions.pdf#page=10)

The phrase *archimedean Ramanujan–Selberg conjecture* also occurs in higher rank. For example, Miller uses it for the assertion that each joint spectral parameter \(\ell_j\) of every spherical cusp joint eigenfunction on \(\mathrm{SL}_3(\mathbb Z)\backslash\mathrm{SL}_3(\mathbb R)/\mathrm{SO}_3(\mathbb R)\) satisfies \(\operatorname{Re}\ell_j=0\). [Miller, §1, equation (1.4) and discussion before Theorem 1.3](https://sites.math.rutgers.edu/~sdmiller/sl3/sl3spectrum.pdf#page=4)
