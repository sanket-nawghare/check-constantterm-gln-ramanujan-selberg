# Local compactness of the base fields

**Part** · local.base-field-compactness · Branch E

## Mathematical formulation

For each base field $K$, local compactness follows once we exhibit a compact neighborhood $C$ of zero. Translation then gives

$$
\forall x\in K,\qquad x\in\operatorname{int}(x+C),\qquad x+C\ \text{compact}.
$$

For $K=F_{\mathfrak p}$ take $C=\mathcal O_K$. If $\varpi$ generates the maximal ideal and the residue field has $q$ elements, each successive quotient $\varpi^j C/\varpi^{j+1}C$ has size $q$. Choosing representatives $R_m$ modulo $\varpi^m C$ gives

$$
C=\bigsqcup_{a\in R_m}(a+\varpi^m C),\qquad
\#R_m=q^m,\qquad
\operatorname{diam}(a+\varpi^m C)\le |\varpi|^m\longrightarrow 0.
$$

This proves total boundedness. Closedness in the complete field gives compactness. For $\mathbb R$ and $\mathbb C$, use the closed unit interval $[-1,1]$ and closed unit disk respectively.

## Statement

Let $F$ be a number field and $\mathfrak p\subset\mathcal O_F$ a nonzero prime ideal. With the $\mathfrak p$-adic topology, the completion $F_{\mathfrak p}$ is a locally compact Hausdorff topological field. The same holds for $\mathbb R$ and $\mathbb C$ with their usual topologies. In the Haar branch, each of these fields is used individually as the base field of a matrix group. [Haar branch statement and use](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/Results/AllFields/HaarMeasure/Main.lean#L11-L25)

## Reading the Lean source

The Lean index $\texttt{HeightOneSpectrum}$ of $\mathcal O_F$ corresponds to a nonzero prime ideal because $\mathcal O_F$ is a Dedekind domain. The object named adicCompletion is the completion for the associated valuation, and adicCompletionIntegers is its valuation subring. Mathlib equips the completion with the norm extending the $\mathfrak p$-adic absolute value. [Repository place alias](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/GaussianModel/Foundations/Ideles/Basic.lean#L21-L24) · [Pinned Mathlib completion norm and embedding](https://github.com/leanprover-community/mathlib4/blob/d13f23b723b8a846827a245b89c10fc7d3f11612/Mathlib/NumberTheory/NumberField/Completion/FinitePlace.lean#L235-L251)

The finite-place argument proves compactness of the valuation subring as a closed, totally bounded subset of the complete field. The local compactness instance then uses that subring as a compact neighborhood of zero. For the real and complex cases the Haar theorem supplies the usual field instances via typeclass inference. [Compactness proof](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/GaussianModel/Foundations/Ideles/FiniteCompletions.lean#L120-L128) · [Local compactness instance](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/GaussianModel/ArthurParameters/Arithmetic/Completion.lean#L13-L17) · [Real and complex applications](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/Results/AllFields/HaarMeasure/Main.lean#L25)

## Mathematical reconstruction

1. Fix a finite place $\mathfrak p$. Set $K=F_{\mathfrak p}$, write $|\cdot|_{\mathfrak p}$ for its nonarchimedean absolute value, and let $A=\{x\in K:|x|_{\mathfrak p}\leq 1\}$. The field is complete by construction and Hausdorff because its topology comes from a metric. The set $A$ is closed by continuity of the norm. It is also open since for $y\in A$, the ball $|x-y|_{\mathfrak p}<1$ lies in $A$ by the ultrametric inequality.
2. The image of $\mathcal O_F$ is dense in $A$. The localization $(\mathcal O_F)_{\mathfrak p}$ is dense in $A$ by density of $F$ in its completion and openness of $A$. For $a/b$ in that localization with $b\notin\mathfrak p$, the denominator $b$ is a unit modulo $\mathfrak p^m$ for each $m\geq1$. Choosing its inverse modulo $\mathfrak p^m$ gives an element of $\mathcal O_F$ agreeing with $a/b$ to that precision. This is the approximation used by the compactness proof. [Integral approximation](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/GaussianModel/Foundations/Ideles/FiniteCompletions.lean#L86-L95)
3. Given $\epsilon>0$, choose a positive integer $N$ with $|N|_{\mathfrak p}<\epsilon$. A sufficiently large power of the rational prime below $\mathfrak p$ works. The quotient $\mathcal O_F/N\mathcal O_F$ is finite since $\mathcal O_F$ is a finite-rank free $\mathbb Z$-module. If $a,b\in\mathcal O_F$ lie in the same residue class, then $a-b=Nc$ with $c\in\mathcal O_F$, and $|a-b|_{\mathfrak p}\leq |N|_{\mathfrak p}<\epsilon$. Each $y\in A$ is within $\epsilon$ of an integer $a$ by density. The ultrametric inequality makes it within $\epsilon$ of the chosen representative $b$ of that same class. The finitely many representatives therefore give an $\epsilon$-cover of $A$. [Small integers](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/GaussianModel/Foundations/Ideles/FiniteCompletions.lean#L79-L84) · [Finite residue representatives and cover](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/GaussianModel/Foundations/Ideles/FiniteCompletions.lean#L110-L128)
4. Being closed in the complete metric field $K$, the totally bounded set $A$ is compact. Each translate $x+A$ is a compact neighborhood of $x$, which proves local compactness. Field operations are continuous in the absolute-value topology. A standard independent proof takes the inverse limit of the finite residue rings of $A$ to obtain the same compactness conclusion. [Local compactness instance](https://github.com/constantterm/gln/blob/2e2c0bfdd88ec0fd0bc137d3b503558aeb2d7474/GaussianModel/ArthurParameters/Arithmetic/Completion.lean#L13-L17) · [MIT 18.785, Lecture 9, Proposition 9.6 and Corollary 9.7](https://math.mit.edu/classes/18.785/2021fa/LectureNotes9.pdf#page=2)
5. On $\mathbb R$ and $\mathbb C$, closed Euclidean balls are compact by Heine–Borel and form a neighborhood basis. In the complex case the usual modulus is the Euclidean norm on $\mathbb R^2$. The usual field operations are continuous. [MIT 18.785, Lecture 9, Corollary 9.7, archimedean case](https://math.mit.edu/classes/18.785/2021fa/LectureNotes9.pdf#page=2)

## Result for the next layer

The matrix-space part can use local compactness and Hausdorffness of $K$ for each field quantified over by the Haar theorem. Its matrix product topology and its determinant-one subgroup argument are separate checks. See the [discrepancy record](descrepancies.md).
