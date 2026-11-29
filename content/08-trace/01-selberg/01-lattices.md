---
title: Compact quotients
nodes: []
sources: []
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## Compact quotients

This section fixes the setting of the chapter: a locally compact group $G$ and a discrete subgroup $\Gamma$ with $\Gamma \backslash G$ compact. It constructs the invariant measure on $\Gamma \backslash G$ with the help of a partition of unity on $G$ adapted to $\Gamma$, and with the same partition of unity it proves that $G$ is unimodular. It ends with the right regular representation and with the examples that we follow through the chapter. The model is $\mathbb{Z} \backslash \mathbb{R}$, a circle of length 1.

### Uniform lattices

Let $G$ be a locally compact group with a left Haar measure $dx$ (Volume 2, Theorem 4.5.1). For $g \in G$ the measure $E \mapsto \mathrm{vol}(E g)$ is again a left Haar measure, so it is $\Delta_G(g) \, \mathrm{vol}(E)$ for a number $\Delta_G(g) > 0$. The map $\Delta_G : G \to \mathbb{R}_{>0}$ is a continuous homomorphism, the *modular function*, and
$$\int_G \varphi(x g) \, dx = \Delta_G(g)^{-1} \int_G \varphi(x) \, dx \qquad (\varphi \in C_c(G)).$$
The group $G$ is *unimodular* if $\Delta_G = 1$. Then $dx$ is also right invariant, and it is invariant under $x \mapsto x^{-1}$.

**Definition 1.1.1 (uniform lattice).** A *uniform lattice* in $G$ is a discrete subgroup $\Gamma \subset G$ such that the space $\Gamma \backslash G$ of the cosets $\Gamma x$, with the quotient topology, is compact. We also say that $\Gamma$ is *cocompact*.

A discrete subgroup of a Hausdorff group is closed, so $\Gamma \backslash G$ is a Hausdorff space. The projection $p : G \to \Gamma \backslash G$ is open, since $p^{-1}(p(U)) = \bigcup_{\gamma} \gamma U$ is open for each open $U$. The group $G$ acts on $\Gamma \backslash G$ on the right by $\Gamma x \cdot g = \Gamma x g$.

**Lemma 1.1.2 (a compact fundamental set).** Let $\Gamma$ be a uniform lattice in $G$. There is a compact set $C \subset G$ with $G = \Gamma C$.

Lean: not stated yet

*Proof.* Let $U$ be an open neighbourhood of $1$ with compact closure. The open sets $p(x U)$, $x \in G$, cover the compact space $\Gamma \backslash G$, so finitely many of them cover it, say $p(x_1 U), \ldots, p(x_r U)$. Let $C = x_1 \bar U \cup \cdots \cup x_r \bar U$. For $g \in G$ there is an $i$ with $p(g) \in p(x_i U)$, so $g \in \Gamma x_i U \subset \Gamma C$. $\square$

**Lemma 1.1.3 (finiteness).** Let $\Gamma$ be a discrete subgroup of $G$ and let $A, B \subset G$ be compact. Then the set of the $\gamma \in \Gamma$ with $\gamma A \cap B \neq \emptyset$ is finite.

Lean: not stated yet

*Proof.* The condition $\gamma a = b$ with $a \in A$ and $b \in B$ means $\gamma \in B A^{-1}$. The set $B A^{-1}$ is compact, and $\Gamma$ is closed and discrete. So $\Gamma \cap B A^{-1}$ is compact and discrete, hence finite. $\square$

Lemma 1.1.3 is used in two ways. For a compact set $S \subset G$ and a compact neighbourhood $W$ of a point $x$, only finitely many $\gamma$ satisfy $\gamma W \cap S \ne \emptyset$. So for $\psi \in C_c(G)$ the sum $\sum_{\gamma \in \Gamma} \psi(\gamma x)$ has only finitely many nonzero terms for $x \in W$, and it is a continuous function of $x$. We say that the sum is *locally finite*. Second, the stabilizer in $\Gamma$ of a point of a space on which $G$ acts with compact stabilizers is finite.

### A partition of unity

**Lemma 1.1.4 (Bruhat functions).** Let $\Gamma$ be a uniform lattice in $G$. There is a function $\phi \in C_c(G)$ with $\phi \ge 0$ and
$$\sum_{\gamma \in \Gamma} \phi(\gamma x) = 1 \qquad \text{for all } x \in G.$$
We call such a $\phi$ a *Bruhat function* for $\Gamma$. If $\phi$ is a Bruhat function, then so is $x \mapsto \phi(x g)$ for each $g \in G$.

Lean: not stated yet

*Proof.* Let $C$ be as in Lemma 1.1.2, and let $\psi \in C_c(G)$ with $\psi \ge 0$ and $\psi > 0$ on $C$. Such a $\psi$ exists by Urysohn's lemma. The sum $\Psi(x) = \sum_\gamma \psi(\gamma x)$ is locally finite, so $\Psi$ is continuous. It is left invariant under $\Gamma$. It is positive: write $x = \gamma_0 c$ with $c \in C$, then the term with $\gamma = \gamma_0^{-1}$ is $\psi(c) > 0$. Let $\phi = \psi / \Psi$. Then $\phi \in C_c(G)$, $\phi \ge 0$, and $\sum_\gamma \phi(\gamma x) = \Psi(x)/\Psi(x) = 1$ because $\Psi(\gamma x) = \Psi(x)$. The last claim is clear, since $\sum_\gamma \phi(\gamma x g) = 1$ for all $x$. $\square$

**Theorem 1.1.5 (unimodularity).** Let $G$ be a locally compact group that has a uniform lattice. Then $G$ is unimodular.

Lean: not stated yet

*Proof.* Let $\Gamma$ be a uniform lattice. Let $\phi_1, \phi_2$ be Bruhat functions for $\Gamma$, and let $u$ be a continuous function on $G$ with $u(\gamma x) = u(x)$ for all $\gamma \in \Gamma$. We claim that
$$\int_G \phi_1(x) u(x) \, dx = \int_G \phi_2(x) u(x) \, dx.$$
On the compact support of $\phi_1$ the sum $\sum_\gamma \phi_2(\gamma x)$ has finitely many nonzero terms, so we may exchange it with the integral. With the substitution $y = \gamma x$, the left invariance of $dx$ and the invariance of $u$ we get
$$\int_G \phi_1 u \, dx = \sum_{\gamma \in \Gamma} \int_G \phi_1(x) u(x) \phi_2(\gamma x) \, dx = \sum_{\gamma \in \Gamma} \int_G \phi_1(\gamma^{-1} y) u(y) \phi_2(y) \, dy = \int_G \phi_2(y) u(y) \Big( \sum_{\gamma} \phi_1(\gamma^{-1} y) \Big) dy,$$
and the last sum is $1$. This proves the claim. Now let $g \in G$ and apply the claim to $\phi_1 = \phi$, $\phi_2 = \phi(\cdot \, g)$ and $u = 1$. It gives $\int_G \phi(x g) \, dx = \int_G \phi(x) \, dx$. The left side is $\Delta_G(g)^{-1} \int_G \phi$, and $\int_G \phi > 0$ because $\phi \geq 0$ is not zero. So $\Delta_G(g) = 1$. $\square$

So the hypothesis that $G$ is unimodular, which we make from now on, costs nothing. The same argument applies to every closed subgroup $H$ of $G$ that contains a discrete subgroup $\Lambda$ with $\Lambda \backslash H$ compact, and Section 1.3 uses it for the centralizers of the elements of $\Gamma$. A group that is not unimodular, such as the group of the matrices $\left(\begin{smallmatrix} a & b \\ 0 & 1 \end{smallmatrix}\right)$ with $a > 0$, has no uniform lattice (Exercise 1).

### The invariant measure

For a function $f$ on $G$ and $x \in G$ we write
$$(P f)(x) = \sum_{\gamma \in \Gamma} f(\gamma x)$$
when the sum converges. For $f \in C_c(G)$ the sum is locally finite, and $P f$ is a continuous function on $\Gamma \backslash G$.

**Proposition 1.1.6 (the measure on the quotient).** Let $G$ be unimodular and let $\Gamma$ be a uniform lattice. There is a unique Radon measure $d\dot x$ on $\Gamma \backslash G$ such that
$$\int_G f(x) \, dx = \int_{\Gamma \backslash G} \sum_{\gamma \in \Gamma} f(\gamma x) \, d\dot x$$
for every $f \in C_c(G)$. It is invariant under the right action of $G$, its total mass $\mathrm{vol}(\Gamma \backslash G)$ is finite, and the formula holds for every measurable $f \ge 0$ and every $f \in L^1(G)$. Each right invariant Radon measure on $\Gamma \backslash G$ is a multiple of $d\dot x$.

Lean: not stated yet

*Proof.* Fix a Bruhat function $\phi$. For $u \in C(\Gamma \backslash G)$, viewed as a left $\Gamma$-invariant function on $G$, put $I(u) = \int_G \phi(x) u(x) \, dx$. This is a positive linear functional on $C(\Gamma \backslash G)$. By the claim in the proof of Theorem 1.1.5 it does not depend on $\phi$. It is right invariant: for $g \in G$, the right invariance of $dx$ gives $I(u(\cdot \, g)) = \int_G \phi(x g^{-1}) u(x) \, dx$, and $\phi(\cdot \, g^{-1})$ is a Bruhat function. By the Riesz representation theorem $I$ is the integral against a finite Radon measure $d \dot x$. For $f \in C_c(G)$ the computation of the proof of Theorem 1.1.5 gives
$$I(P f) = \sum_{\gamma \in \Gamma} \int_G \phi(x) f(\gamma x) \, dx = \sum_{\gamma \in \Gamma} \int_G \phi(\gamma^{-1} y) f(y) \, dy = \int_G f(y) \, dy.$$
This is the formula. The extension to measurable $f \ge 0$ and to $f \in L^1(G)$ is the usual one, by monotone convergence. For the uniqueness, note first that $P : C_c(G) \to C(\Gamma \backslash G)$ is surjective, since $P(\phi u) = u \, P\phi = u$. Let $\nu$ be a right invariant Radon measure on $\Gamma \backslash G$. Then $f \mapsto \int P f \, d\nu$ is a nonzero positive linear functional on $C_c(G)$ that is invariant under right translations, since $P$ commutes with them. So it is $c \int_G f(x) \, dx$ for a constant $c > 0$, by the uniqueness of the Haar measure, and $\nu(u) = \nu(P(\phi u)) = c \int_G \phi u = c \, I(u)$. $\square$

From now on we write $dx$ for the measure on $\Gamma \backslash G$ too. If $\Gamma' \subset \Gamma$ is a subgroup of finite index, then $\Gamma'$ is again a uniform lattice and $\mathrm{vol}(\Gamma' \backslash G) = [\Gamma : \Gamma'] \, \mathrm{vol}(\Gamma \backslash G)$, by the formula applied to a Bruhat function for $\Gamma$.

### The right regular representation

**Definition 1.1.7 (the right regular representation).** Let $L^2(\Gamma \backslash G)$ be the Hilbert space of the measurable functions $\varphi$ on $G$ with $\varphi(\gamma x) = \varphi(x)$ for $\gamma \in \Gamma$ and $\int_{\Gamma \backslash G} |\varphi(x)|^2 \, dx < \infty$, modulo the functions that vanish almost everywhere. For $g \in G$ let $(R(g) \varphi)(x) = \varphi(x g)$. The map $R$ is the *right regular representation* of $G$ on $L^2(\Gamma \backslash G)$.

Lean: not stated yet

**Lemma 1.1.8.** $R$ is a unitary representation of $G$: each $R(g)$ is unitary, $R(gh) = R(g) R(h)$, and $g \mapsto R(g) \varphi$ is continuous for each $\varphi$.

Lean: not stated yet

*Proof.* The operator $R(g)$ is unitary because $d x$ on $\Gamma \backslash G$ is right invariant, and $(R(g) R(h) \varphi)(x) = (R(h)\varphi)(x g) = \varphi(x g h)$. For the continuity, it suffices to treat $\varphi$ in the dense subspace $C(\Gamma \backslash G)$, since the $R(g)$ have norm 1. A continuous function on the compact space $\Gamma \backslash G$ is uniformly continuous for the right action: for $\varepsilon > 0$ there is a neighbourhood $V$ of $1$ with $|\varphi(x v) - \varphi(x)| < \varepsilon$ for all $x$ and all $v \in V$. To see this, write $\varphi = P(\phi \varphi)$ and use the uniform continuity of the function $\phi \varphi \in C_c(G)$ together with the local finiteness of the sum. Then $\| R(v)\varphi - \varphi \|^2 \le \varepsilon^2 \, \mathrm{vol}(\Gamma \backslash G)$ for $v \in V$. $\square$

### Examples

**Example 1.1.9 (finite groups).** Let $G$ be a finite group with the counting measure and let $\Gamma = H$ be any subgroup. Then $\Gamma \backslash G$ is the finite set $H \backslash G$ with the counting measure, $\mathrm{vol}(H \backslash G) = [G : H]$, and $L^2(H \backslash G)$ is the space of all functions on $H \backslash G$. The representation $R$ is the induced representation $\mathrm{Ind}_H^G \mathbf{1}$. The function $\phi = |H|^{-1} \mathbf{1}_G$ is a Bruhat function, and so is the indicator function of a set of representatives of the cosets $H x$.

**Example 1.1.10 (tori).** Let $G = \mathbb{R}^n$ with the Lebesgue measure and let $\Gamma = \Lambda$ be a lattice, that is, a discrete subgroup that spans $\mathbb{R}^n$. Then $\Lambda = \mathbb{Z} v_1 \oplus \cdots \oplus \mathbb{Z} v_n$ for a basis $v_1, \ldots, v_n$, the quotient $\Lambda \backslash \mathbb{R}^n$ is a torus, and $\mathrm{vol}(\Lambda \backslash \mathbb{R}^n) = |\det(v_1, \ldots, v_n)|$ is the covolume of $\Lambda$. For $n = 1$ and $\Lambda = \mathbb{Z}$, a Bruhat function is a function $\phi \in C_c(\mathbb{R})$ with $\phi \ge 0$ and $\sum_m \phi(x + m) = 1$, for example the piecewise linear function $\phi(x) = \max(0, 1 - |x|)$.

**Example 1.1.11 (compact groups).** If $G$ is compact, every finite subgroup is a uniform lattice. For $\Gamma = 1$ we get the regular representation of $G$ on $L^2(G)$, which the theorem of Peter and Weyl decomposes (Volume 2, Theorem 4.5.8).

**Example 1.1.12 (cocompact Fuchsian groups).** Let $G = PSL_2(\mathbb{R})$, which acts on the upper half plane $\mathbb{H}$ by fractional linear transformations. A discrete subgroup of $G$ is a *Fuchsian group*. The group $PSL_2(\mathbb{Z})$ is a lattice that is not uniform: the quotient $PSL_2(\mathbb{Z}) \backslash G$ has finite volume and is not compact, because of the cusp. Uniform lattices come from two sources. The first is geometry. For each $g \ge 2$ a compact Riemann surface $X$ of genus $g$ is a quotient $\Gamma \backslash \mathbb{H}$ by the uniformization theorem, where $\Gamma \cong \pi_1(X)$ is a torsion free Fuchsian group, and then $\Gamma \backslash G$ is the unit tangent bundle of $X$, which is compact. The second is arithmetic. Let $B$ be the quaternion algebra over $\mathbb{Q}$ with basis $1, i, j, ij$ and $i^2 = -1$, $j^2 = 3$, $ij = -ji$. It splits at the real place, since $3 > 0$, and it is ramified at $2$ and $3$, so it is a division algebra. Choose an isomorphism $B \otimes_\mathbb{Q} \mathbb{R} \cong M_2(\mathbb{R})$, and let $\mathcal{O}$ be a maximal order of $B$. The image in $PSL_2(\mathbb{R})$ of the group $\mathcal{O}^1$ of the elements of reduced norm 1 is a uniform lattice. It is discrete because $\mathcal{O}$ is a lattice in $B \otimes \mathbb{R}$. It is cocompact by the compactness criterion of Godement, because a division algebra has no nonzero nilpotent elements, so $\mathcal{O}^1$ has no unipotent elements other than $1$. Katok's book *Fuchsian groups*, Chapter 5, gives the details.

**Remark 1.1.13 (adelic quotients).** The theory of this chapter applies to adelic groups. Let $D$ be a quaternion division algebra over $\mathbb{Q}$, for example the algebra of Hamilton's quaternions with rational coefficients, and let $G = D^\times(\mathbb{A}) / \mathbb{A}^\times$. Then $\Gamma = D^\times(\mathbb{Q}) / \mathbb{Q}^\times$ is discrete in $G$ and $\Gamma \backslash G$ is compact. The group $G$ is not a Lie group, but it is unimodular and locally compact, and the trace formula of Section 1.5 holds for it, for the test functions of Remark 1.4.10. This is the case that Jacquet and Langlands compared with $GL_2$, and the later chapters of this volume return to it.
