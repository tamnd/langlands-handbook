---
title: The kernel and the discrete spectrum
nodes: []
sources: []
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## The kernel and the discrete spectrum

This section proves that $L^2(\Gamma \backslash G)$ is a Hilbert direct sum of irreducible representations, each with finite multiplicity. The proof is the one of Gelfand, Graev and Piatetski-Shapiro. A function $f \in C_c(G)$ acts by an integral operator whose kernel is the locally finite sum $K_f(x, y) = \sum_\gamma f(x^{-1} \gamma y)$. As $\Gamma \backslash G$ is compact, the kernel is square integrable, so the operator is compact, and the spectral theorem for compact self-adjoint operators does the rest. For $\mathbb{Z} \backslash \mathbb{R}$ the result is the completeness of Fourier series, and each character $e^{2 \pi i n x}$ occurs once. In this section $G$ is unimodular and $\Gamma$ is a uniform lattice.

### The operators R(f)

For $f \in C_c(G)$ and $\varphi \in L^2(\Gamma \backslash G)$ we put
$$(R(f) \varphi)(x) = \int_G f(y) \varphi(x y) \, dy.$$
This is the operator $\int_G f(y) R(y) \, dy$, defined as a weak integral. The *convolution* of $f, g \in C_c(G)$ is $(f * g)(x) = \int_G f(y) g(y^{-1} x) \, dy$, and the *adjoint* of $f$ is $f^*(x) = \overline{f(x^{-1})}$.

**Lemma 1.2.1 (the algebra of the R(f)).** Let $f, g \in C_c(G)$.
1. $R(f)$ is bounded, with $\|R(f)\| \le \|f\|_{L^1(G)}$.
2. $R(f * g) = R(f) R(g)$ and $R(f)^* = R(f^*)$.
3. $R(f)$ commutes with each bounded operator that commutes with all the $R(y)$. In particular it preserves each closed $G$-invariant subspace and its orthogonal complement.

Lean: not stated yet

*Proof.* Part 1 holds because $\|R(y)\| = 1$. For part 2,
$$R(f) R(g) \varphi(x) = \int_G \int_G f(y) g(z) \varphi(x y z) \, dz \, dy = \int_G \Big( \int_G f(y) g(y^{-1} w) \, dy \Big) \varphi(x w) \, dw,$$
with $w = y z$. For the adjoint, $\langle R(f) \varphi, \psi \rangle = \int_G f(y) \langle R(y) \varphi, \psi \rangle \, dy = \int_G f(y) \langle \varphi, R(y^{-1}) \psi \rangle \, dy$, and the substitution $y \mapsto y^{-1}$, which preserves $dy$ because $G$ is unimodular, gives $\langle \varphi, R(f^*) \psi \rangle$. Part 3 follows from the definition as a weak integral. The orthogonal projection onto a closed invariant subspace commutes with every $R(y)$, since $R$ is unitary. $\square$

**Proposition 1.2.2 (the kernel).** Let $f \in C_c(G)$. Then $R(f)$ is the integral operator
$$(R(f) \varphi)(x) = \int_{\Gamma \backslash G} K_f(x, y) \varphi(y) \, dy, \qquad K_f(x, y) = \sum_{\gamma \in \Gamma} f(x^{-1} \gamma y).$$
The sum is locally finite on $G \times G$, and $K_f$ is a continuous function on $\Gamma \backslash G \times \Gamma \backslash G$.

Lean: not stated yet

*Proof.* The substitution $y \mapsto x^{-1} y$ gives $(R(f)\varphi)(x) = \int_G f(x^{-1} y) \varphi(y) \, dy$. The function $y \mapsto f(x^{-1} y) \varphi(y)$ is integrable on $G$, so Proposition 1.1.6 and the invariance $\varphi(\gamma y) = \varphi(y)$ give
$$\int_G f(x^{-1} y) \varphi(y) \, dy = \int_{\Gamma \backslash G} \sum_{\gamma \in \Gamma} f(x^{-1} \gamma y) \varphi(y) \, dy.$$
For $x$ and $y$ in compact sets $A$ and $B$, a term $f(x^{-1} \gamma y)$ is nonzero only if $\gamma B \cap A \, \mathrm{supp}(f) \neq \emptyset$, which happens for finitely many $\gamma$ by Lemma 1.1.3. So the sum is locally finite and $K_f$ is continuous on $G \times G$. It satisfies $K_f(\delta x, \delta' y) = K_f(x, y)$ for $\delta, \delta' \in \Gamma$, because $\gamma \mapsto \delta^{-1} \gamma \delta'$ is a bijection of $\Gamma$. $\square$

### Hilbert-Schmidt operators

An operator $T$ on a Hilbert space $H$ is a *Hilbert-Schmidt operator* if $\sum_i \|T e_i\|^2 < \infty$ for an orthonormal basis $(e_i)$. The sum does not depend on the basis, and its square root is the Hilbert-Schmidt norm $\|T\|_{HS}$. A Hilbert-Schmidt operator is compact: if $P_N$ is the projection onto the span of $e_1, \ldots, e_N$, then $\|T - T P_N\|^2 \le \sum_{i > N} \|T e_i\|^2 \to 0$, so $T$ is a norm limit of operators of finite rank.

**Lemma 1.2.3 (integral operators).** Let $(X, \mu)$ be a $\sigma$-finite measure space with $L^2(X)$ separable, and let $K \in L^2(X \times X)$. Then $T \varphi(x) = \int_X K(x, y) \varphi(y) \, d\mu(y)$ defines a Hilbert-Schmidt operator on $L^2(X)$, and $\|T\|_{HS} = \|K\|_{L^2(X \times X)}$.

Lean: not stated yet

*Proof.* By Fubini's theorem, $K_x = K(x, \cdot)$ lies in $L^2(X)$ for almost all $x$. Let $(e_i)$ be an orthonormal basis of $L^2(X)$. Then $(\bar e_i)$ is one too, and $T e_i(x) = \langle K_x, \bar e_i \rangle$. By Parseval's identity and monotone convergence,
$$\sum_i \|T e_i\|^2 = \int_X \sum_i |\langle K_x, \bar e_i \rangle|^2 \, d\mu(x) = \int_X \|K_x\|^2 \, d\mu(x) = \|K\|^2_{L^2(X \times X)}. \qquad \square$$

**Corollary 1.2.4.** For $f \in C_c(G)$ the operator $R(f)$ on $L^2(\Gamma \backslash G)$ is a Hilbert-Schmidt operator, and in particular it is compact.

Lean: not stated yet

*Proof.* The kernel $K_f$ is continuous on the compact space $\Gamma \backslash G \times \Gamma \backslash G$, so it is bounded and square integrable for the finite measure $dx \, dy$. Apply Lemma 1.2.3. $\square$

This is the step where the compactness of $\Gamma \backslash G$ enters. For $\Gamma = SL_2(\mathbb{Z})$ in $SL_2(\mathbb{R})$ the kernel is not square integrable, and $R(f)$ is not compact on the whole space $L^2(\Gamma \backslash G)$: there is a continuous spectrum, which Eisenstein series describe.

We need two facts of the spectral theory of a compact self-adjoint operator $T$ on a Hilbert space $H$. Each eigenspace $H_\lambda = \ker(T - \lambda)$ with $\lambda \ne 0$ has finite dimension, the eigenvalues are real and accumulate only at $0$, and $H$ is the Hilbert direct sum of $\ker T$ and the $H_\lambda$ with $\lambda \ne 0$. If $T \ne 0$, then $T$ has an eigenvalue $\lambda \ne 0$, namely $\lambda = \|T\|$ or $\lambda = -\|T\|$.

**Lemma 1.2.5 (approximate identities).** There is a sequence $f_m \in C_c(G)$ with $f_m \geq 0$, $f_m^* = f_m$ and $\int_G f_m = 1$ such that $R(f_m) \varphi \to \varphi$ for each $\varphi \in L^2(\Gamma \backslash G)$. The same sequence satisfies $\pi(f_m) v \to v$ for every unitary representation $(\pi, V)$ of $G$ and every $v \in V$.

Lean: not stated yet

*Proof.* Let $U_m$ be a decreasing sequence of symmetric compact neighbourhoods of $1$ with intersection $\{1\}$. Choose $h_m \in C_c(G)$ with $h_m \geq 0$, $\int h_m = 1$ and support in $U_m$, and let $f_m = (h_m + h_m^*)/2$. For a unitary representation $\pi$ and $v \in V$,
$$\|\pi(f_m) v - v\| = \Big\| \int_G f_m(y) (\pi(y) v - v) \, dy \Big\| \le \sup_{y \in U_m} \|\pi(y) v - v\|,$$
which tends to $0$ by the strong continuity of $\pi$. Here we use that $G$ is first countable, so that a decreasing sequence of neighbourhoods is a base at $1$. $\square$

### The decomposition

For an irreducible unitary representation $\pi$ of $G$ let
$$m(\pi) = m_\Gamma(\pi) = \dim \mathrm{Hom}_G(\pi, L^2(\Gamma \backslash G)),$$
the dimension of the space of the bounded $G$-equivariant maps from $\pi$ to $L^2(\Gamma \backslash G)$. It depends only on the isomorphism class of $\pi$.

**Theorem 1.2.6 (Gelfand, Graev and Piatetski-Shapiro).** Let $G$ be a unimodular locally compact group and $\Gamma$ a uniform lattice. Then $m(\pi)$ is finite for each irreducible unitary representation $\pi$ of $G$, and there is an isomorphism of unitary representations
$$L^2(\Gamma \backslash G) \cong \widehat{\bigoplus_{\pi}} \, m(\pi) \, \pi,$$
where $\pi$ runs over the isomorphism classes of irreducible unitary representations of $G$ and the sum is a Hilbert direct sum.

Lean: not stated yet

*Proof.* We write $H = L^2(\Gamma \backslash G)$. The proof has three steps.

Step 1: each closed invariant subspace $V \neq 0$ of $H$ contains an irreducible closed invariant subspace. Let $v \in V$ be nonzero. By Lemma 1.2.5 there is an $f = f^*$ in $C_c(G)$ with $R(f) v \neq 0$. By Lemma 1.2.1 and Corollary 1.2.4, the restriction $T$ of $R(f)$ to $V$ is a nonzero compact self-adjoint operator on $V$. Let $\lambda \ne 0$ be an eigenvalue of $T$. For a closed invariant subspace $W \subset V$ put $E(W) = \{ w \in W : R(f) w = \lambda w \}$, a subspace of the finite dimensional space $E(V)$. Choose $W$ with $E(W) \neq 0$ and with $\dim E(W)$ as small as possible, and choose $e \in E(W)$ nonzero. Let $W_e$ be the closed invariant subspace generated by $e$, the closure of the span of the $R(y) e$. Then $W_e \subset W$ and $0 \ne E(W_e) \subset E(W)$, so $E(W_e) = E(W)$ by minimality. We show that $W_e$ is irreducible. Let $W_e = A \oplus B$ be an orthogonal decomposition into closed invariant subspaces. As $R(f)$ commutes with the projections onto $A$ and $B$, we get $E(W_e) = E(A) \oplus E(B)$. By minimality, $E(A)$ is $0$ or all of $E(W_e)$, and the same holds for $E(B)$. If $E(A) = E(W_e)$, then $e \in A$, so $W_e \subset A$ and $B = 0$. Otherwise $E(B) = E(W_e)$ and $A = 0$ in the same way.

Step 2: $H$ is a Hilbert direct sum of irreducible closed invariant subspaces. By Zorn's lemma there is a maximal family $(H_j)$ of mutually orthogonal irreducible closed invariant subspaces. The orthogonal complement of their sum is closed and invariant, because $R$ is unitary. If it were nonzero, it would contain an irreducible closed invariant subspace by Step 1, against the maximality.

Step 3: $m(\pi) < \infty$. Let $\pi$ be irreducible on the space $V_\pi$, and let $T_1, \ldots, T_k$ be linearly independent elements of $\mathrm{Hom}_G(\pi, H)$. By Lemma 1.2.5 there is an $f = f^*$ in $C_c(G)$ with $\pi(f) \ne 0$. The operator $\pi(f)$ is self-adjoint. It is compact: if $m(\pi) > 0$, then $\pi$ is isomorphic to a closed invariant subspace of $H$, and $\pi(f)$ is the restriction of the compact operator $R(f)$ to it. So $\pi(f)$ has an eigenvector $v \ne 0$ with an eigenvalue $\lambda \ne 0$. Each $T_i v$ satisfies $R(f) T_i v = T_i \pi(f) v = \lambda T_i v$. The vectors $T_i v$ are linearly independent: if $\sum c_i T_i v = 0$, then the kernel of $\sum c_i T_i$ is a closed invariant subspace of $V_\pi$ that contains $v$, so it is $V_\pi$, and $\sum c_i T_i = 0$, so all $c_i = 0$. Hence $k \le \dim \ker(R(f) - \lambda) < \infty$.

Finally, group the $H_j$ of Step 2 by their isomorphism class. For a given $\pi$ the inclusions of the $H_j \cong \pi$ are linearly independent elements of $\mathrm{Hom}_G(\pi, H)$, so there are at most $m(\pi)$ of them. Conversely, let $T \in \mathrm{Hom}_G(\pi, H)$ and let $p_j$ be the orthogonal projection onto $H_j$. By Schur's lemma $p_j T = 0$ unless $H_j \cong \pi$. So the image of $T$ lies in the sum of the $H_j \cong \pi$, and on this sum, of $n$ copies of $\pi$, the space of intertwiners from $\pi$ has dimension $n$, again by Schur's lemma. So exactly $m(\pi)$ of the $H_j$ are isomorphic to $\pi$. $\square$

We write $L^2(\Gamma \backslash G)_\pi$ for the sum of the $H_j \cong \pi$, the *$\pi$-isotypic component*. It is the closed span of the images of the elements of $\mathrm{Hom}_G(\pi, H)$, so it does not depend on the choice of the $H_j$. The set of the $\pi$ with $m(\pi) > 0$ is countable, because $H$ is separable. We call it the *spectrum* of $\Gamma$.

**Corollary 1.2.7.** Let $\pi$ be an irreducible unitary representation with $m(\pi) > 0$ and let $f \in C_c(G)$. Then $\pi(f)$ is a Hilbert-Schmidt operator. For a fixed $f$ and each $\varepsilon > 0$, there are only finitely many $\pi$ with $m(\pi) > 0$ and $\|\pi(f)\| > \varepsilon$.

Lean: not stated yet

*Proof.* The operator $\pi(f)$ is the restriction of $R(f)$ to a closed invariant subspace, so it is a Hilbert-Schmidt operator. For the second claim, $R(f)^* R(f) = R(f^* * f)$ is compact and self-adjoint. If there were infinitely many $\pi$ with $\|\pi(f)\| > \varepsilon$, then each would contribute a unit eigenvector of $R(f^* * f)$ with an eigenvalue $\|\pi(f)\|^2 > \varepsilon^2$, and these eigenvectors would be orthogonal. This is impossible for a compact operator. $\square$

### First examples

**Example 1.2.8 (compact groups).** Let $G$ be compact with the Haar measure of total mass $1$, and $\Gamma = 1$. Theorem 1.2.6 is part of the theorem of Peter and Weyl. The irreducible representations are finite dimensional, and the map $v \otimes w \mapsto (x \mapsto \langle \pi(x) v, w \rangle)$ shows that $m(\pi) = \dim \pi$.

**Example 1.2.9 (tori).** Let $\Lambda \subset \mathbb{R}^n$ be a lattice. Its dual lattice is $\Lambda^\vee = \{ \mu \in \mathbb{R}^n : \langle \mu, \lambda \rangle \in \mathbb{Z} \text{ for all } \lambda \in \Lambda \}$. The irreducible unitary representations of $\mathbb{R}^n$ are the characters $\chi_\xi(y) = e^{2 \pi i \langle \xi, y \rangle}$ with $\xi \in \mathbb{R}^n$, and $\chi_\xi$ occurs in $L^2(\Lambda \backslash \mathbb{R}^n)$ exactly when it is trivial on $\Lambda$, that is, when $\xi \in \Lambda^\vee$. By Theorem 1.2.6, the $\chi_\xi$ with $\xi \in \Lambda^\vee$ span a dense subspace, each with multiplicity $1$. This is the completeness of Fourier series on the torus.

**Remark 1.2.10 (the multiplicities for SL(2, R)).** Let $\Gamma$ be a uniform lattice in $SL_2(\mathbb{R})$ that contains $-1$, and let $k \ge 2$ be even. Let $D_k^+$ be the holomorphic discrete series of weight $k$ (Volume 5, Section 2.6). Then $m(D_k^+)$ is the dimension of the space of holomorphic cusp forms of weight $k$ for $\Gamma$. A vector of weight $k$ in a copy of $D_k^+$ in $L^2(\Gamma \backslash G)$ is a function $\varphi$ with $\varphi(g k_\theta) = e^{i k \theta} \varphi(g)$ that is killed by the lowering operator, and $z = g i \mapsto \varphi(g) j(g, i)^{k}$ is then a holomorphic cusp form. This is the duality theorem of Gelfand, Graev and Piatetski-Shapiro. Section 1.5 uses it to compute the dimension of the space of cusp forms from the trace formula.
