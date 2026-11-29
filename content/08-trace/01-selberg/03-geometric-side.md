---
title: Orbital integrals and the geometric side
nodes: []
sources: []
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## Orbital integrals and the geometric side

This section computes the integral of the kernel $K_f$ over the diagonal of $\Gamma \backslash G$. The answer is a finite sum over the conjugacy classes of $\Gamma$: each class $\{\gamma\}$ contributes the volume of $\Gamma_\gamma \backslash G_\gamma$, where $G_\gamma$ is the centralizer of $\gamma$, times the orbital integral of $f$ over the conjugacy class of $\gamma$ in $G$. The argument is the *unfolding* of the sum over $\Gamma$, and it is the model of the geometric side of every later trace formula. For $\mathbb{Z} \backslash \mathbb{R}$ each element is its own class, its centralizer is all of $\mathbb{R}$, and the orbital integral of $f$ at $m$ is $f(m)$. In this section $G$ is unimodular and $\Gamma$ is a uniform lattice.

### Centralizers

For $\gamma \in G$ let $G_\gamma = \{ x \in G : x \gamma = \gamma x \}$ be its centralizer, a closed subgroup, and for $\gamma \in \Gamma$ let $\Gamma_\gamma = \Gamma \cap G_\gamma$, a discrete subgroup of $G_\gamma$. We write $\{\gamma\}$ for the conjugacy class of $\gamma$ in $\Gamma$ and $\{\Gamma\}$ for the set of these classes. The map $\Gamma_\gamma \backslash \Gamma \to \{\gamma\}$, $\delta \mapsto \delta^{-1} \gamma \delta$, is a bijection.

**Proposition 1.3.1 (centralizers of elements of a uniform lattice).** Let $\gamma \in \Gamma$.
1. $\Gamma_\gamma$ is a uniform lattice in $G_\gamma$.
2. $G_\gamma$ is unimodular.
3. The conjugacy class $\{ x^{-1} \gamma x : x \in G \}$ of $\gamma$ in $G$ is closed in $G$.

Lean: not stated yet

*Proof.* Let $C$ be a compact set with $G = \Gamma C$ (Lemma 1.1.2).

1. The set $C \gamma C^{-1} \cap \Gamma$ is finite. Its elements of the form $\delta^{-1} \gamma \delta$ with $\delta \in \Gamma$ are finitely many, say $\delta_1^{-1} \gamma \delta_1, \ldots, \delta_r^{-1} \gamma \delta_r$. Let $g \in G_\gamma$, and write $g = \delta c$ with $\delta \in \Gamma$ and $c \in C$. Then $\gamma = g^{-1} \gamma g = c^{-1} \delta^{-1} \gamma \delta c$, so $\delta^{-1} \gamma \delta = c \gamma c^{-1}$ lies in $C \gamma C^{-1} \cap \Gamma$ and equals $\delta_i^{-1} \gamma \delta_i$ for some $i$. Then $\delta \delta_i^{-1}$ commutes with $\gamma$, so $\delta \delta_i^{-1} \in \Gamma_\gamma$ and $g \in \Gamma_\gamma \delta_i C$. As $g$ and $\Gamma_\gamma$ lie in $G_\gamma$, we get $g \in \Gamma_\gamma (\delta_i C \cap G_\gamma)$. So $G_\gamma = \Gamma_\gamma C_\gamma$ with $C_\gamma = \bigcup_i (\delta_i C \cap G_\gamma)$, a compact set because $G_\gamma$ is closed. Hence $\Gamma_\gamma \backslash G_\gamma$ is compact.
2. This follows from part 1 and Theorem 1.1.5, applied to the locally compact group $G_\gamma$.
3. Let $x_n \in G$ with $x_n^{-1} \gamma x_n \to y$. Write $x_n = \delta_n c_n$ with $\delta_n \in \Gamma$ and $c_n \in C$. After passing to a subsequence, $c_n \to c$. Then $\delta_n^{-1} \gamma \delta_n = c_n x_n^{-1} \gamma x_n c_n^{-1}$ converges to $c y c^{-1}$, so these elements of $\Gamma$ lie in a compact set, and they take only finitely many values. After passing to a subsequence again, $\delta_n^{-1} \gamma \delta_n = \delta^{-1} \gamma \delta$ for all $n$. Then $y = \lim c_n^{-1} \delta^{-1} \gamma \delta c_n = (\delta c)^{-1} \gamma (\delta c)$. $\square$

Part 3 is a strong restriction on $\Gamma$. In $SL_2(\mathbb{R})$ the conjugacy class of $u = \left(\begin{smallmatrix} 1 & 1 \\ 0 & 1 \end{smallmatrix}\right)$ contains $a u a^{-1} = \left(\begin{smallmatrix} 1 & t^2 \\ 0 & 1 \end{smallmatrix}\right)$ for $a = \mathrm{diag}(t, t^{-1})$, and its closure contains $1$. So a uniform lattice in $SL_2(\mathbb{R})$ contains no unipotent element other than $1$, and $SL_2(\mathbb{Z})$ is not a uniform lattice. Section 1.8 uses this.

By part 2, the groups $G$, $G_\gamma$ and $\Gamma_\gamma$ are unimodular. So the quotients $G_\gamma \backslash G$ and $\Gamma_\gamma \backslash G_\gamma$ carry right invariant measures, unique up to scalars. We fix the Haar measure $dx$ on $G$ and a Haar measure $dh$ on $G_\gamma$. The discrete groups get the counting measure. Then $\Gamma_\gamma \backslash G_\gamma$ gets the measure of Proposition 1.1.6, and $G_\gamma \backslash G$ gets the unique right invariant measure $d\dot x$ with
$$\int_G F(x) \, dx = \int_{G_\gamma \backslash G} \int_{G_\gamma} F(h x) \, dh \, d\dot x \qquad (F \in C_c(G)).$$
The existence of this measure is the theorem of Weil on quotient measures: for a closed subgroup $H$ of $G$, the space $H \backslash G$ has a right invariant Radon measure if and only if $\Delta_G$ and $\Delta_H$ agree on $H$, and the measure is then unique up to a scalar (Folland, *A course in abstract harmonic analysis*, Chapter 2). The proof is the proof of Proposition 1.1.6, with a Bruhat function for $H$, which exists for every closed $H$.

**Lemma 1.3.2 (integration in stages).** Let $\gamma \in \Gamma$.
1. For every measurable $F \ge 0$ on $G$ with $F(\eta x) = F(x)$ for $\eta \in \Gamma_\gamma$,
$$\int_{\Gamma \backslash G} \sum_{\delta \in \Gamma_\gamma \backslash \Gamma} F(\delta x) \, dx = \int_{\Gamma_\gamma \backslash G} F(x) \, dx.$$
2. For every measurable $F \ge 0$ on $G$ with $F(\eta x) = F(x)$ for $\eta \in \Gamma_\gamma$,
$$\int_{\Gamma_\gamma \backslash G} F(x) \, dx = \int_{G_\gamma \backslash G} \int_{\Gamma_\gamma \backslash G_\gamma} F(h x) \, dh \, d \dot x.$$
Here $\Gamma_\gamma \backslash G$ carries the measure for which $\int_G w = \int_{\Gamma_\gamma \backslash G} \sum_{\eta \in \Gamma_\gamma} w(\eta x) \, dx$ for $w \in C_c(G)$. Both formulas also hold for $F$ such that the integrals of $|F|$ are finite.

Lean: not stated yet

*Proof.* Both sides of each formula are integrals of $F$ against positive Radon measures on $\Gamma_\gamma \backslash G$. It suffices to compare the two measures on the functions $F = P_\gamma w$ with $w \in C_c(G)$, where $(P_\gamma w)(x) = \sum_{\eta \in \Gamma_\gamma} w(\eta x)$, because these are all of $C_c(\Gamma_\gamma \backslash G)$, as in the proof of Proposition 1.1.6. For part 1,
$$\sum_{\delta \in \Gamma_\gamma \backslash \Gamma} (P_\gamma w)(\delta x) = \sum_{\gamma' \in \Gamma} w(\gamma' x),$$
so the left side is $\int_G w$ by Proposition 1.1.6, and so is the right side by definition. For part 2, the inner integral is $\int_{\Gamma_\gamma \backslash G_\gamma} \sum_{\eta} w(\eta h x) \, dh = \int_{G_\gamma} w(h x) \, dh$, by Proposition 1.1.6 for the uniform lattice $\Gamma_\gamma$ of $G_\gamma$. So the right side is $\int_{G_\gamma \backslash G} \int_{G_\gamma} w(h x) \, dh \, d\dot x = \int_G w$, which is the left side. The last claim follows by splitting $F$ into its positive and negative parts. $\square$

### Orbital integrals

**Definition 1.3.3 (orbital integral).** Let $\gamma \in \Gamma$ and $f \in C_c(G)$. The *orbital integral* of $f$ at $\gamma$ is
$$O_\gamma(f) = \int_{G_\gamma \backslash G} f(x^{-1} \gamma x) \, d\dot x.$$

Lean: not stated yet

The integrand is a function on $G_\gamma \backslash G$, because $(h x)^{-1} \gamma (h x) = x^{-1} \gamma x$ for $h \in G_\gamma$. By Proposition 1.3.1, part 3, and a theorem on homogeneous spaces of $\sigma$-compact groups, the map $x \mapsto x^{-1} \gamma x$ is a homeomorphism of $G_\gamma \backslash G$ onto the conjugacy class of $\gamma$ in $G$, so $O_\gamma(f)$ is the integral of $f$ over this class for an invariant measure. We do not need this. The next lemma gives what we need directly.

**Lemma 1.3.4 (finiteness on the geometric side).** Let $S \subset G$ be compact and let $C$ be as in Lemma 1.1.2.
1. Only finitely many classes $\{\gamma\} \in \{\Gamma\}$ meet the set $\bigcup_{x \in G} x S x^{-1}$.
2. For $\gamma \in \Gamma$ the set of the $x \in G$ with $x^{-1} \gamma x \in S$ has compact image in $G_\gamma \backslash G$.

So for $f \in C_c(G)$ the integral $O_\gamma(f)$ converges absolutely, and $O_\gamma(f) = 0$ for all but finitely many classes $\{\gamma\}$.

Lean: not stated yet

*Proof.* Let $x^{-1} \gamma x \in S$ with $\gamma \in \Gamma$, and write $x = \delta c$ with $\delta \in \Gamma$ and $c \in C$. Then $\delta^{-1} \gamma \delta \in C S C^{-1} \cap \Gamma$, a finite set by Lemma 1.1.3. This proves part 1, since $\delta^{-1} \gamma \delta$ lies in the class $\{\gamma\}$. For part 2, the elements of $C S C^{-1} \cap \Gamma$ that are conjugate to $\gamma$ under $\Gamma$ are finitely many, $\delta_1^{-1} \gamma \delta_1, \ldots, \delta_r^{-1} \gamma \delta_r$. If $\delta^{-1} \gamma \delta = \delta_i^{-1} \gamma \delta_i$, then $\delta \delta_i^{-1} \in \Gamma_\gamma \subset G_\gamma$, and so $G_\gamma x = G_\gamma \delta_i c$. Hence the image of our set in $G_\gamma \backslash G$ lies in the image of the compact set $\delta_1 C \cup \cdots \cup \delta_r C$. $\square$

The product $\mathrm{vol}(\Gamma_\gamma \backslash G_\gamma) \, O_\gamma(f)$ does not depend on the choice of the Haar measure $dh$ on $G_\gamma$: if $dh$ is multiplied by $c$, then the volume is multiplied by $c$ and the measure $d\dot x$ on $G_\gamma \backslash G$ by $c^{-1}$. It depends on $dx$ linearly, as the trace of $R(f)$ does. The orbital integral depends only on the conjugacy class of $\gamma$ in $G$: for $g \in G$ the map $x \mapsto g^{-1} x$ carries $G_\gamma \backslash G$ to $G_{g^{-1} \gamma g} \backslash G$, if we transport $dh$ to $G_{g^{-1}\gamma g} = g^{-1} G_\gamma g$.

### The unfolding

**Theorem 1.3.5 (the geometric expansion).** Let $G$ be unimodular, $\Gamma$ a uniform lattice and $f \in C_c(G)$. Then
$$\int_{\Gamma \backslash G} K_f(x, x) \, dx = \sum_{\{\gamma\} \in \{\Gamma\}} \mathrm{vol}(\Gamma_\gamma \backslash G_\gamma) \, O_\gamma(f),$$
and the sum on the right has only finitely many nonzero terms.

Lean: not stated yet

*Proof.* By definition,
$$K_f(x, x) = \sum_{\gamma \in \Gamma} f(x^{-1} \gamma x).$$
We group the elements of $\Gamma$ by their conjugacy class. The class $\{\gamma\}$ is the set of the $\delta^{-1} \gamma \delta$ with $\delta \in \Gamma_\gamma \backslash \Gamma$, each element once. So
$$K_f(x, x) = \sum_{\{\gamma\} \in \{\Gamma\}} \; \sum_{\delta \in \Gamma_\gamma \backslash \Gamma} f(x^{-1} \delta^{-1} \gamma \delta x) = \sum_{\{\gamma\}} \; \sum_{\delta \in \Gamma_\gamma \backslash \Gamma} F_\gamma(\delta x), \qquad F_\gamma(x) = f(x^{-1} \gamma x).$$
The function $F_\gamma$ is continuous and left invariant under $G_\gamma$, in particular under $\Gamma_\gamma$. By Lemma 1.3.4, part 1, applied to $S = \mathrm{supp}(f)$, the inner sum vanishes identically for all but finitely many classes. So we may integrate over $\Gamma \backslash G$ class by class:
$$\int_{\Gamma \backslash G} K_f(x, x) \, dx = \sum_{\{\gamma\}} \int_{\Gamma \backslash G} \sum_{\delta \in \Gamma_\gamma \backslash \Gamma} F_\gamma(\delta x) \, dx.$$
Fix a class. Lemma 1.3.2, part 1, unfolds the integral to $\int_{\Gamma_\gamma \backslash G} F_\gamma(x) \, dx$. Lemma 1.3.2, part 2, and the invariance $F_\gamma(h x) = F_\gamma(x)$ for $h \in G_\gamma$ give
$$\int_{\Gamma_\gamma \backslash G} F_\gamma(x) \, dx = \int_{G_\gamma \backslash G} \Big( \int_{\Gamma_\gamma \backslash G_\gamma} dh \Big) F_\gamma(x) \, d\dot x = \mathrm{vol}(\Gamma_\gamma \backslash G_\gamma) \, O_\gamma(f).$$
The use of Lemma 1.3.2 is legitimate. Apply the same computation to $|f|$: it gives the finite value $\mathrm{vol}(\Gamma_\gamma \backslash G_\gamma) \, O_\gamma(|f|)$, which is finite by Lemma 1.3.4 and part 1 of Proposition 1.3.1. So all the integrals converge absolutely. $\square$

The left side of Theorem 1.3.5 is defined for every $f \in C_c(G)$. Section 1.4 shows that it is the trace of $R(f)$ when $R(f)$ is a product of two Hilbert-Schmidt operators of the form $R(g)$, and this is where the analysis of the trace formula lies.

### Examples

**Example 1.3.6 (central elements).** Let $z \in \Gamma$ be central in $G$. Then $G_z = G$, $\Gamma_z = \Gamma$, the class $\{z\}$ is $\{z\}$, the space $G_z \backslash G$ is a point, and the term of $z$ is $\mathrm{vol}(\Gamma \backslash G) f(z)$. In particular, the identity contributes $\mathrm{vol}(\Gamma \backslash G) f(1)$. If $G$ is abelian, every element is central, and Theorem 1.3.5 reads $\int_{\Gamma \backslash G} K_f(x, x) \, dx = \mathrm{vol}(\Gamma \backslash G) \sum_{\gamma \in \Gamma} f(\gamma)$.

**Example 1.3.7 (finite groups).** Let $G$ be finite with the counting measure and $\Gamma = H$ a subgroup. With the counting measure on $G_\gamma$, the measure on $G_\gamma \backslash G$ is the counting measure too. So for $\gamma \in H$,
$$\mathrm{vol}(H_\gamma \backslash G_\gamma) = \frac{|G_\gamma|}{|H_\gamma|}, \qquad O_\gamma(f) = \sum_{x \in G_\gamma \backslash G} f(x^{-1} \gamma x) = \sum_{y \in \gamma^G} f(y),$$
where $\gamma^G$ is the conjugacy class of $\gamma$ in $G$. Theorem 1.3.5 is then a regrouping of the finite sum $\sum_{x \in H \backslash G} \sum_{\gamma \in H} f(x^{-1} \gamma x)$. Section 1.6 uses it to prove the formula of Frobenius for an induced character.

**Example 1.3.8 (hyperbolic elements of SL(2, R)).** Let $G = SL_2(\mathbb{R})$ and let $\gamma = \mathrm{diag}(\lambda, \lambda^{-1})$ with $\lambda > 1$. Then $G_\gamma$ is the diagonal torus $A^\pm = \{ \pm \mathrm{diag}(e^{t/2}, e^{-t/2}) \}$, and $G_\gamma \backslash G$ has dimension $2$. If $\gamma$ lies in a uniform lattice $\Gamma$, then $\Gamma_\gamma$ is a uniform lattice in $A^\pm$, so it is the product of $\Gamma \cap \{\pm 1\}$ and an infinite cyclic group. Section 1.8 computes the orbital integral $O_\gamma(f)$ for a bi-invariant $f$.
