---
title: The trace formula
nodes: []
sources: []
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## The trace formula

This section puts the pieces together. The decomposition of Theorem 1.2.6 computes the trace of $R(f)$ as a sum over the spectrum, the unfolding of Theorem 1.3.5 computes it as a sum over the conjugacy classes, and Section 1.4 shows that both computations compute the same number. The result is the trace formula of Selberg for a compact quotient. For $\mathbb{Z} \backslash \mathbb{R}$ it is the Poisson summation formula of the introduction. In this section $G$ is unimodular and $\Gamma$ is a uniform lattice.

### The spectral side

Let $T$ be a trace class operator on $L^2(\Gamma \backslash G)$ that preserves each isotypic component. The trace of $T$ is the sum of the traces of its restrictions to the isotypic components, by part 2 of Proposition 1.4.1 applied to an orthonormal basis adapted to the decomposition. We need a little more: an estimate that makes the spectral side absolutely convergent.

**Lemma 1.5.1 (traces on an orthogonal decomposition).** Let $H = \widehat{\bigoplus}_i H_i$ be a Hilbert direct sum, with orthogonal projections $p_i$, and let $A, B$ be Hilbert-Schmidt operators on $H$ that commute with each $p_i$. Let $T_i$ be the restriction of $AB$ to $H_i$. Then each $T_i$ is a trace class operator,
$$\sum_i |\mathrm{tr}\, T_i| \le \|A\|_{HS} \|B\|_{HS}, \qquad \mathrm{tr}(AB) = \sum_i \mathrm{tr}\, T_i.$$

Lean: not stated yet

*Proof.* The restrictions $A_i$ and $B_i$ of $A$ and $B$ to $H_i$ are Hilbert-Schmidt operators, so $T_i = A_i B_i$ is a trace class operator. Choose an orthonormal basis of $H$ that is the union of orthonormal bases of the $H_i$. Then $\|A\|_{HS}^2 = \sum_i \|A_i\|_{HS}^2$, and the same holds for $B$. By part 3 of Proposition 1.4.1 and the Cauchy-Schwarz inequality, twice,
$$\sum_i |\mathrm{tr}(A_i B_i)| \le \sum_i \|A_i^*\|_{HS} \|B_i\|_{HS} \le \Big( \sum_i \|A_i\|_{HS}^2 \Big)^{1/2} \Big( \sum_i \|B_i\|_{HS}^2 \Big)^{1/2} = \|A\|_{HS} \|B\|_{HS}.$$
The trace of $AB$ is the sum of the $\langle A B e, e \rangle$ over the adapted basis, and we may group the terms by the $H_i$, since the series converges absolutely. $\square$

Let $\pi$ be an irreducible unitary representation with $m(\pi) > 0$, and let $f = \sum_j g_j * h_j$ with $g_j, h_j \in C_c(G)$. Then $\pi(f) = \sum_j \pi(g_j) \pi(h_j)$, and each $\pi(g_j)$ and $\pi(h_j)$ is a Hilbert-Schmidt operator by Corollary 1.2.7. So $\pi(f)$ is a trace class operator, and $\mathrm{tr}\, \pi(f)$ is defined. The isotypic component $L^2(\Gamma \backslash G)_\pi$ is the orthogonal sum of $m(\pi)$ copies of $\pi$, so the trace of $R(f)$ on it is $m(\pi) \, \mathrm{tr}\, \pi(f)$.

### The formula

**Theorem 1.5.2 (the Selberg trace formula).** Let $G$ be a unimodular locally compact group, $\Gamma$ a uniform lattice in $G$, and $f = \sum_{j=1}^r g_j * h_j$ with $g_j, h_j \in C_c(G)$. Then
$$\sum_{\pi} m(\pi) \, \mathrm{tr}\, \pi(f) = \sum_{\{\gamma\} \in \{\Gamma\}} \mathrm{vol}(\Gamma_\gamma \backslash G_\gamma) \, O_\gamma(f).$$
The sum on the left is over the isomorphism classes of irreducible unitary representations of $G$, and it converges absolutely. The sum on the right has only finitely many nonzero terms. Both sides are equal to $\mathrm{tr}\, R(f)$.

Lean: not stated yet

*Proof.* By Proposition 1.4.3, $R(f)$ is a trace class operator, and its trace is $\int_{\Gamma \backslash G} K_f(x, x) \, dx$. By Theorem 1.3.5 this integral is the right side, a finite sum. For the left side, decompose $L^2(\Gamma \backslash G)$ into its isotypic components, which are countably many by Theorem 1.2.6. The operators $R(g_j)$ and $R(h_j)$ are Hilbert-Schmidt operators that commute with the projections onto the isotypic components, by Lemma 1.2.1. Apply Lemma 1.5.1 to each product $R(g_j) R(h_j)$ and add over $j$. The trace on the $\pi$-isotypic component is $m(\pi) \, \mathrm{tr}\, \pi(f)$, so $\mathrm{tr}\, R(f) = \sum_\pi m(\pi) \, \mathrm{tr}\, \pi(f)$, and the series converges absolutely, with $\sum_\pi m(\pi) |\mathrm{tr}\, \pi(f)| \le \sum_j \|R(g_j)\|_{HS} \|R(h_j)\|_{HS}$. $\square$

**Corollary 1.5.3.** The formula of Theorem 1.5.2 holds for every $f \in C_c^\infty(G)$ if $G$ is a unimodular Lie group, for every $f \in C_c^{2m}(G)$ with $2m > \dim G$ in the same case, and for every smooth $f$ with compact support if $G$ is a totally disconnected group or an adelic group as in Remark 1.4.10.

Lean: not stated yet

*Proof.* By Theorem 1.4.5, Proposition 1.4.9 and Remark 1.4.10, each such $f$ is a finite sum of convolutions of functions in $C_c(G)$. $\square$

We call the left side the *spectral side* and the right side the *geometric side*. Both sides depend linearly on the Haar measure $dx$, through $\pi(f) = \int f(x) \pi(x) \, dx$ on the left and through the measures on $\Gamma_\gamma \backslash G_\gamma$ and $G_\gamma \backslash G$ on the right. The geometric side splits into the term of the identity, $\mathrm{vol}(\Gamma \backslash G) f(1)$, and the terms of the other classes.

**Remark 1.5.4 (invariant distributions).** Both sides are invariant distributions on $G$. For $f \in C_c^\infty(G)$ and $y \in G$ let $f^y(x) = f(y x y^{-1})$. Then $\pi(f^y) = \pi(y)^{-1} \pi(f) \pi(y)$, so $\mathrm{tr}\, \pi(f^y) = \mathrm{tr}\, \pi(f)$, and $O_\gamma(f^y) = O_\gamma(f)$ by the right invariance of the measure on $G_\gamma \backslash G$. For a Lie group the linear form $\Theta_\pi(f) = \mathrm{tr}\, \pi(f)$ on $C_c^\infty(G)$ is a distribution, the *character* of $\pi$. The trace formula is the identity of distributions
$$\sum_\pi m(\pi) \Theta_\pi = \sum_{\{\gamma\}} \mathrm{vol}(\Gamma_\gamma \backslash G_\gamma) \, O_\gamma.$$
Harish-Chandra proved that $\Theta_\pi$ is given by a locally integrable function on $G$ when $G$ is reductive. This is the starting point of the comparisons of trace formulas: to compare two groups, one compares their invariant distributions.

### Two applications

The trace formula is a tool for computing multiplicities. The simplest test functions make one side easy, and the other side then gives the information.

**Proposition 1.5.5 (the multiplicity of the trivial representation).** Let $G$ be a unimodular locally compact group and $\Gamma$ a uniform lattice. The trivial representation occurs in $L^2(\Gamma \backslash G)$ with multiplicity $1$.

Lean: not stated yet

*Proof.* A $G$-invariant vector in $L^2(\Gamma \backslash G)$ is a function $\varphi$ with $R(g) \varphi = \varphi$ for each $g \in G$. The constants are invariant, so $m(\mathbf{1}) \ge 1$. Let $\varphi$ be invariant, and choose $f \in C_c(G)$ with $\int f = 1$. Then $R(f) \varphi = \int f(y) R(y) \varphi \, dy = \varphi$. By Proposition 1.2.2 the function $R(f) \varphi$ is $\int K_f(x, y) \varphi(y) \, dy$, and it is continuous in $x$ because $K_f$ is continuous and $\Gamma \backslash G$ is compact. So $\varphi$ is equal almost everywhere to a continuous function $\varphi_0$. For each $g$, the continuous functions $x \mapsto \varphi_0(x g)$ and $\varphi_0$ are equal almost everywhere, so they are equal. Thus $\varphi_0$ is invariant under the right action of $G$ on $\Gamma \backslash G$, which is transitive, and $\varphi_0$ is constant. $\square$

The trace formula sees this as follows. The trivial representation contributes $\int_G f(x) \, dx$ to the spectral side. For a finite group $G$ and a subgroup $H$ it is the statement of Frobenius reciprocity that $\mathbf{1}$ occurs once in the permutation representation on $H \backslash G$.

**Remark 1.5.6 (multiplicities of discrete series).** Let $G = PSL_2(\mathbb{R})$, let $\Gamma$ be a torsion free uniform lattice, and let $\pi$ be a discrete series representation $D_k^+$ with $k \ge 4$ even. Its matrix coefficients are integrable on $G$. Let $v$ be a unit vector of lowest weight and let $f(x) = d_\pi \overline{\langle \pi(x) v, v \rangle}$, where $d_\pi$ is the formal degree of $\pi$ for the Haar measure $dx$. The orthogonality relations for integrable discrete series show that $\mathrm{tr}\, \pi(f) = 1$ and $\mathrm{tr}\, \pi'(f) = 0$ for each irreducible unitary $\pi' \ncong \pi$. Harish-Chandra proved that the orbital integrals of $f$ at the hyperbolic elements vanish. So the trace formula, extended to this $f$, reduces to $m(\pi) = \mathrm{vol}(\Gamma \backslash G) \, d_\pi$. With the measure of Section 1.7, $\mathrm{vol}(\Gamma \backslash G)$ is the area of $\Gamma \backslash \mathbb{H}$, which is $4\pi(g - 1)$ for a surface of genus $g$, and $d_\pi = (k - 1)/4\pi$. So $m(D_k^+) = (k - 1)(g - 1)$. This is the dimension of the space of holomorphic cusp forms of weight $k$ for $\Gamma$, by the theorem of Riemann and Roch, in accordance with Remark 1.2.10. Langlands proved the general form of this formula for a semisimple group and an integrable discrete series in his paper *The dimension of spaces of automorphic forms* (1963).

**Remark 1.5.7 (noncompact quotients).** Each step of this chapter fails for $\Gamma = SL_2(\mathbb{Z})$ in $SL_2(\mathbb{R})$. The space $L^2(\Gamma \backslash G)$ has a continuous spectrum, given by Eisenstein series. The kernel $K_f(x, x)$ is not integrable over $\Gamma \backslash G$, because of the unipotent elements of $\Gamma$ near the cusp. And these elements contribute orbital integrals that diverge. Selberg treated this case by subtracting the contribution of the Eisenstein series from the kernel. Arthur's truncation operator does the same for a general reductive group, and the result is the trace formula of Arthur. Chapter 2 starts with $SL_2(\mathbb{Z})$.
