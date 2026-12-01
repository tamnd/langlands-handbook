---
title: Twisted orbital integrals and the fundamental lemma
nodes: []
sources: [AC89, Neu99]
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## Twisted orbital integrals and the fundamental lemma

In this section $F$ is a local field, $E/F$ is a cyclic extension of prime degree $\ell$ or the split algebra $F^\ell$, and $\sigma$ generates $\mathrm{Gal}(E/F)$, as in Section 6.1. We write $G = GL_2$. The twisted trace formula of Section 6.3 has a geometric side made of twisted orbital integrals on $G(E)$, and the trace formula of Chapter 2 has a geometric side made of orbital integrals on $G(F)$. Matching functions are pairs $(\phi, f)$ whose integrals agree under the norm map. The fundamental lemma says that, at an unramified place, the characteristic functions of the maximal compact subgroups match. We prove this for $GL_2$ by counting lattices.

### Twisted orbital integrals

Fix Haar measures on $G(E)$ and $G(F)$. Let $\gamma \in G(F)$ be regular semisimple, with centralizer $T = G_\gamma$, and fix a Haar measure on $T(F)$. If $\delta \in G(E)$ has norm $\gamma$, Proposition 6.1.7 identifies the twisted centralizer $G_{\delta\sigma}$ with $T(F)$, and we give it the same measure. The proof of Proposition 6.1.7 applies without change when $E = F^\ell$ is split.

**Definition 6.2.1 (twisted orbital integrals).** Let $\phi \in C_c^\infty(G(E))$ and let $\delta \in G(E)$ be $\sigma$-regular. The *twisted orbital integral* of $\phi$ at $\delta$ is
$$TO_\delta(\phi) = \int_{G_{\delta\sigma} \backslash G(E)} \phi(x^{-1} \delta \sigma(x)) \, dx.$$
For $f \in C_c^\infty(G(F))$ and a regular semisimple $\gamma \in G(F)$, the orbital integral is $O_\gamma(f) = \int_{G_\gamma \backslash G(F)} f(x^{-1} \gamma x) \, dx$, as in Section 2.3.

The integral converges: the map $x \mapsto x^{-1} \delta \sigma(x)$ identifies $G_{\delta\sigma} \backslash G(E)$ with the $\sigma$-conjugacy class of $\delta$, and this class is closed in $G(E)$. Indeed, by Proposition 6.1.7 the class is the set of $\delta'$ such that the characteristic polynomial of $N\delta'$ is that of $\gamma$; this set is closed, and it is the preimage of a closed set under the continuous map $N$. By Lemma 6.1.2, $TO_\delta(\phi)$ only depends on the $\sigma$-conjugacy class of $\delta$, provided the measures on the conjugate twisted centralizers are transported by conjugation. When $\delta$ and $\delta'$ in $T(E)$ have the same norm, Proposition 6.1.7 gives $\delta' = s^{-1} \delta \sigma(s)$ with $s \in T(E)$, and the conjugation by $s$ is the identity on $T(F)$. So the measure on $G_{\delta\sigma} = T(F)$ is the same for all $\delta \in T(E)$ with norm $\gamma$, and we may write $TO_\delta(\phi)$ as a function of $\gamma$ alone.

**Definition 6.2.2 (matching functions).** Functions $\phi \in C_c^\infty(G(E))$ and $f \in C_c^\infty(G(F))$ *match*, or $f$ is a *transfer* of $\phi$, if for each regular semisimple $\gamma \in G(F)$:

1. if $\gamma$ is the norm of $\delta \in G(E)$, then $O_\gamma(f) = TO_\delta(\phi)$;
2. if $\gamma$ is not a norm, then $O_\gamma(f) = 0$.

The condition depends on the Haar measures on $G(E)$ and $G(F)$, but not on the measures on the tori, since the same measure is used on both sides.

Part 2 cannot be omitted. By Proposition 6.1.8, when $F$ is nonarchimedean and $E$ is a field, the regular semisimple norms satisfy $\omega(\det \gamma) = 1$, where $\omega = \omega_{E/F}$. So a transfer $f$ of $\phi$ has orbital integrals supported on the set where $\omega \circ \det = 1$, and in particular $f$ and $f \cdot (\omega \circ \det)$ have the same orbital integrals. This is the local reason why twists by $\omega$ cannot be seen by base change.

At a split place the matching is a convolution.

**Lemma 6.2.3 (the split case).** Let $E = F^\ell$, so that $G(E) = G(F)^\ell$ and $\sigma(g_1, \ldots, g_\ell) = (g_2, \ldots, g_\ell, g_1)$. Give $G(E)$ the product measure. For $\phi_1, \ldots, \phi_\ell \in C_c^\infty(G(F))$, the functions $\phi = \phi_1 \otimes \cdots \otimes \phi_\ell$ and $f = \phi_1 * \phi_2 * \cdots * \phi_\ell$ match.

Lean: not stated yet

*Proof.* By Definition 6.1.4, every regular semisimple $\gamma$ is a norm, and $\delta = (\gamma, 1, \ldots, 1)$ has $N\delta = (\gamma, \gamma, \ldots, \gamma)$, which is $\gamma$ under the diagonal embedding. Its twisted centralizer is the set of $g$ with $g_1^{-1} \gamma g_2 = \gamma$ and $g_i^{-1} g_{i+1} = 1$ for $2 \le i \le \ell$, with $g_{\ell + 1} = g_1$. So $g_1 = g_2 = \cdots = g_\ell$ commutes with $\gamma$, and $G_{\delta\sigma} = G_\gamma(F)$, embedded diagonally. Integrate first over $g_2, \ldots, g_\ell$ and then over $x = g_1 \in G_\gamma(F) \backslash G(F)$:
$$TO_\delta(\phi) = \int_{G_\gamma \backslash G(F)} \int_{G(F)^{\ell - 1}} \phi_1(x^{-1} \gamma g_2) \phi_2(g_2^{-1} g_3) \cdots \phi_\ell(g_\ell^{-1} x) \, dg_2 \cdots dg_\ell \, dx.$$
Put $z = x^{-1} \gamma x$ and change variables to $u_1 = x^{-1} \gamma g_2$ and $u_i = g_i^{-1} g_{i+1}$ for $2 \le i \le \ell - 1$. Then $g_\ell^{-1} x = (u_1 \cdots u_{\ell - 1})^{-1} z$, and the inner integral becomes
$$\int \phi_1(u_1) \cdots \phi_{\ell - 1}(u_{\ell - 1}) \, \phi_\ell((u_1 \cdots u_{\ell - 1})^{-1} z) \, du_1 \cdots du_{\ell - 1} = (\phi_1 * \cdots * \phi_\ell)(z).$$
So $TO_\delta(\phi) = O_\gamma(f)$. $\square$

### Existence of transfers and the fundamental lemma

**Theorem 6.2.4 (existence of transfers).** Let $F$ be a local field and $E/F$ a cyclic extension of prime degree. For each $\phi \in C_c^\infty(G(E))$ there is a function $f \in C_c^\infty(G(F))$ that matches $\phi$. Conversely, every $f \in C_c^\infty(G(F))$ whose orbital integrals vanish at the regular semisimple elements that are not norms matches some $\phi$.

Lean: not stated yet

This is due to Langlands for $GL_2$. For $GL_n$ and all local fields it is proved in [AC89, Chapter 1]. The proof in the nonarchimedean case has two parts. Away from the singular set, the norm map is a local isomorphism from the $\sigma$-regular classes onto an open set of classes in $G(F)$, and one defines $f$ near $\gamma$ by spreading out the function $\gamma \mapsto TO_\delta(\phi)$. Near a singular element one needs the germ expansions of twisted orbital integrals, which have the same shape as the Shalika germ expansion of ordinary orbital integrals. The key point is that the twisted unipotent germs at $\delta$ correspond to the ordinary unipotent germs at $N\delta$. For $GL_2$ this reduces to the behaviour of orbital integrals near a central element, where the only germs are the constant germ and the germ of the regular unipotent class.

Now let $F$ be nonarchimedean, with ring of integers $\mathcal{O}_F$, uniformizer $\varpi$ and residue field of order $q$, and let $E/F$ be unramified of degree $\ell$. Then $\varpi$ is a uniformizer of $E$, and the residue field of $E$ has $q^\ell$ elements. Put $K_E = GL_2(\mathcal{O}_E)$ and $K_F = GL_2(\mathcal{O}_F)$, and let $\mathcal{H}_E$ and $\mathcal{H}_F$ be the corresponding spherical Hecke algebras, with the measures that give $K_E$ and $K_F$ the volume $1$. Let $\mathcal{S}$ denote the Satake isomorphism of Volume 7, Theorem 1.4.5, which identifies $\mathcal{H}_F$ with the symmetric Laurent polynomials $\mathbb{C}[X_1^{\pm 1}, X_2^{\pm 1}]^{S_2}$, and in the same way $\mathcal{H}_E$. For an unramified representation $\pi$ of $G(F)$ with Satake parameters $\{t_1, t_2\}$ (Volume 7, Definition 1.4.7) and $f \in \mathcal{H}_F$, we have $\mathrm{tr} \, \pi(f) = \mathcal{S}f(t_1, t_2)$.

**Definition 6.2.5 (the base change homomorphism).** The *base change homomorphism* $b : \mathcal{H}_E \to \mathcal{H}_F$ is the algebra homomorphism defined by
$$\mathcal{S}(b\phi)(X_1, X_2) = \mathcal{S}\phi(X_1^\ell, X_2^\ell).$$

The definition reflects the unramified base change of Section 6.4. An unramified character $\mu$ of $F^\times$ gives the unramified character $\mu \circ N_{E/F}$ of $E^\times$, and $\mu(N_{E/F}(\varpi)) = \mu(\varpi)^\ell$. So the unramified principal series of $G(F)$ with parameters $\{t_1, t_2\}$ should lift to the unramified principal series of $G(E)$ with parameters $\{t_1^\ell, t_2^\ell\}$, and $b$ is the dual map on Hecke algebras. The map $b$ sends the unit $1_{K_E}$ to $1_{K_F}$, since both have Satake transform $1$.

**Theorem 6.2.6 (the fundamental lemma for base change).** Let $E/F$ be an unramified cyclic extension of prime degree $\ell$ of nonarchimedean local fields. For each $\phi \in \mathcal{H}_E$, the functions $\phi$ and $b\phi$ match.

Lean: not stated yet

Langlands proved the theorem for $GL_2$ in his book, by an explicit computation of both sides. For $GL_n$, and more generally for unramified reductive groups in terms of stable orbital integrals, the case of the unit element $\phi = 1_{K_E}$, $b\phi = 1_{K_F}$, is due to Kottwitz (*Base change for unit elements of Hecke algebras*, Compositio Mathematica 60, 1986), and the full statement is due to Clozel (*The fundamental lemma for stable base change*, Duke Mathematical Journal 61, 1990) and Labesse (*Fonctions élémentaires et lemme fondamental pour le changement de base stable*, Duke Mathematical Journal 61, 1990). Clozel and Labesse deduced it from the unit case, by different methods; the proof of Clozel uses the trace formula.

We now prove the unit case for $GL_2$, for every prime $\ell$. The proof counts lattices and needs some facts about orders and about descent along the unramified extension $\mathcal{O}_E / \mathcal{O}_F$.

### Orders in quadratic algebras

Let $\mathcal{O}$ be a complete discrete valuation ring with uniformizer $\varpi$, fraction field $k$ and finite residue field, and let $K$ be a quadratic étale $k$-algebra: a separable quadratic field extension of $k$ or $k \times k$. Let $\mathcal{O}_K$ be the integral closure of $\mathcal{O}$ in $K$. It is free of rank $2$ over $\mathcal{O}$, with a basis $1, \theta$. An *order* of $K$ is a subring $R \subset \mathcal{O}_K$ that contains $\mathcal{O}$ and is an $\mathcal{O}$-lattice in $K$. A *lattice* in $K$ is a finitely generated $\mathcal{O}$-submodule that spans $K$ over $k$. The *multiplier ring* of a lattice $L$ is $S(L) = \{x \in K : xL \subset L\}$. It is an order: it is a ring and a lattice, and its elements are integral over $\mathcal{O}$, since they preserve a finitely generated $\mathcal{O}$-module.

**Lemma 6.2.7 (quadratic orders).** In this setting:

1. The orders of $K$ are the rings $R_k = \mathcal{O} + \varpi^k \mathcal{O}_K$ with $k \ge 0$, and $R_k \supset R_{k+1}$.
2. Every lattice $L$ in $K$ with $S(L) = R$ is of the form $L = yR$ with $y \in K^\times$.
3. If $\gamma \in \mathcal{O}_K$ generates $K$ as a $k$-algebra, then $\mathcal{O}[\gamma] = R_d$ for some $d \ge 0$, and $\gamma \in R_k$ if and only if $k \le d$.

Lean: not stated yet

*Proof.* For part 1, let $R$ be an order. The quotient $\mathcal{O}_K / \mathcal{O} \cong \mathcal{O}\theta$ is free of rank $1$, and $R / \mathcal{O}$ is a submodule of full rank, so $R / \mathcal{O} = \varpi^k \mathcal{O}\theta$ for some $k \ge 0$, and $R = \mathcal{O} + \varpi^k \mathcal{O} \theta = R_k$. Conversely $R_k$ is a ring, since $\varpi^k \mathcal{O}_K$ is an ideal of $\mathcal{O}_K$. Part 3 follows: $\mathcal{O}[\gamma]$ is an order, and $\gamma \in R_k$ if and only if $\mathcal{O}[\gamma] \subset R_k$, if and only if $k \le d$.

For part 2, first suppose that $R$ is a local ring with maximal ideal $\mathfrak{m}$ and residue field $k_R$, a finite extension of $\mathcal{O}/\varpi$ of degree $f \in \{1, 2\}$. The $\mathcal{O}/\varpi$-vector space $L / \varpi L$ has dimension $2$, and $L / \mathfrak{m}L$ is a quotient of it, since $\varpi \in \mathfrak{m}$. Suppose that $L / \mathfrak{m} L$ has dimension at least $2$ over $k_R$. Then it has dimension at least $2f \ge 2$ over $\mathcal{O}/\varpi$, so $f = 1$ and $\mathfrak{m}L = \varpi L$. Then $\varpi^{-1}\mathfrak{m} L \subset L$, so $\varpi^{-1}\mathfrak{m} \subset S(L) = R$ and $\mathfrak{m} = \varpi R$. But then $R / \varpi R = R / \mathfrak{m} = k_R$ has dimension $1$ over $\mathcal{O}/\varpi$, while $R$ is free of rank $2$ over $\mathcal{O}$. This is a contradiction. So $L / \mathfrak{m}L$ has dimension $1$ over $k_R$, and by Nakayama's lemma $L = Ry$ for any $y \in L$ whose image generates $L / \mathfrak{m}L$. As $L$ spans $K$, the element $y$ is not a zero divisor, so $y \in K^\times$.

In general, $R$ is finite over the complete local ring $\mathcal{O}$, so it is a finite product of local rings, $R = \prod_i R_i$, with orthogonal idempotents $e_i$. Then $K = \prod_i e_i K$, $L = \bigoplus_i e_i L$, and $e_i L$ is a lattice in $e_i K$ with multiplier ring $R_i$. If $R$ is local we are done. Otherwise $R$ has two factors, each free of rank $1$ over $\mathcal{O}$, so $R_i = \mathcal{O}$ and $e_i K = k$. A lattice in $k$ is $y_i \mathcal{O}$ with $y_i \in k^\times$, and $y = \sum_i y_i e_i$ works. $\square$

When $K$ is a field the rings $R_k$ are local. When $K = k \times k$, the ring $R_0 = \mathcal{O} \times \mathcal{O}$ has two factors and $R_k$ is local for $k \ge 1$. The indices are
$$[\mathcal{O}_K^\times : R_k^\times] = \begin{cases} 1 & k = 0, \\ q^{k-1}(q + 1) & k \ge 1, \ K/k \text{ unramified field}, \\ q^k & k \ge 1, \ K/k \text{ ramified}, \\ q^{k-1}(q - 1) & k \ge 1, \ K = k \times k, \end{cases}$$
where $q$ is the order of the residue field of $\mathcal{O}$: for $k \ge 1$, $\mathcal{O}_K^\times / R_k^\times \cong (\mathcal{O}_K / \varpi^k \mathcal{O}_K)^\times / (\mathcal{O} / \varpi^k)^\times$. We do not need these values, only the fact that the same sum appears on both sides of the fundamental lemma.

### Descent along an unramified extension

Let $\mathcal{O}_E / \mathcal{O}_F$ be the unramified extension of degree $\ell$ above, with group $\langle \sigma \rangle$. Let $R$ be a commutative $\mathcal{O}_F$-algebra and $S = R \otimes_{\mathcal{O}_F} \mathcal{O}_E$, with $\sigma$ acting on the second factor. The norm $N : S \to R$ is $s \mapsto s \sigma(s) \cdots \sigma^{\ell - 1}(s)$, which takes values in $S^\sigma = R$.

**Lemma 6.2.8 (unramified descent).** In this setting:

1. Let $M$ be an $S$-module with an additive map $\tau : M \to M$ such that $\tau(sm) = \sigma(s)\tau(m)$ and $\tau^\ell = 1$. Then $M^\tau = \{m : \tau(m) = m\}$ is an $R$-module, and the map $S \otimes_R M^\tau \to M$ is an isomorphism.
2. Suppose that $R$ is a finite product of local rings. If $u \in S^\times$ and $N(u) = 1$, then $u = s^{-1}\sigma(s)$ for some $s \in S^\times$.
3. Suppose that $R$ is a finite product of complete noetherian local rings with finite residue fields. Then $N : S^\times \to R^\times$ is surjective.

Lean: not stated yet

*Proof.* Let $b_1, \ldots, b_\ell$ be a basis of $\mathcal{O}_E$ over $\mathcal{O}_F$. Since $E/F$ is unramified, the discriminant $\det(\mathrm{Tr}(b_j b_k))$ is a unit, so there is a dual basis $b_1^*, \ldots, b_\ell^*$ with $\mathrm{Tr}(b_j b_k^*) = \delta_{jk}$. Let $B$ and $B^*$ be the $\ell \times \ell$ matrices with entries $\sigma^i(b_j)$ and $\sigma^i(b_j^*)$. Then $B^T B^* = 1$, so $B^* B^T = 1$, which says
$$\sum_{j=1}^\ell b_j \, \sigma^i(b_j^*) = \delta_{i0} \quad \text{for } 0 \le i < \ell. \qquad (*)$$
Also $B$ is invertible over $\mathcal{O}_E$.

For part 1, let $P(m) = \sum_{i=0}^{\ell-1} \tau^i(m)$, which lies in $M^\tau$. By $(*)$, for $m \in M$,
$$\sum_j b_j P(b_j^* m) = \sum_i \Big( \sum_j b_j \sigma^i(b_j^*) \Big) \tau^i(m) = m,$$
so the map is surjective. Every element of $S \otimes_R M^\tau = \mathcal{O}_E \otimes_{\mathcal{O}_F} M^\tau$ is $\sum_j b_j \otimes m_j$ with $m_j \in M^\tau$. If $\sum_j b_j m_j = 0$, then applying $\tau^i$ gives $\sum_j \sigma^i(b_j) m_j = 0$ for all $i$, and since $B$ is invertible, all $m_j = 0$. So the map is injective.

For part 2, define $\tau$ on $M = S$ by $\tau(m) = u\sigma(m)$. It is $\sigma$-semilinear, and $\tau^\ell(m) = N(u) m = m$, since $S$ is commutative. By part 1, $S \otimes_R P \cong S$ with $P = S^\tau$. The idempotents of $R$ are fixed by $\sigma$ and by $\tau$, so we may assume that $R$ is local, with maximal ideal $\mathfrak{m}$ and residue field $\kappa$. The $R$-module $P$ is finitely generated: by part 1, $S \cong \mathcal{O}_E \otimes_{\mathcal{O}_F} P \cong P^\ell$ as $R$-modules, so $P$ is a direct summand of the finitely generated module $S$. Reducing modulo $\mathfrak{m}$ gives $(\kappa \otimes_{\mathcal{O}_F} \mathcal{O}_E) \otimes_\kappa P / \mathfrak{m}P \cong S / \mathfrak{m}S$. The two sides have dimensions $\ell \dim_\kappa(P/\mathfrak{m}P)$ and $\ell$ over $\kappa$, so $P / \mathfrak{m}P$ has dimension $1$, and $P = Rs$ for some $s$ by Nakayama's lemma. Then $S = S s$, so $s \in S^\times$, and $\tau(s) = s$ says $u \sigma(s) = s$, that is, $u = s \sigma(s)^{-1}$. Replace $s$ by $s^{-1}$.

For part 3, we may again assume that $R$ is local, with maximal ideal $\mathfrak{m}$ and finite residue field $\kappa$. Let $k_F$ and $k_E$ be the residue fields of $F$ and $E$. The algebra $S / \mathfrak{m}S = \kappa \otimes_{k_F} k_E$ is a field of degree $\ell$ over $\kappa$ with Galois group generated by $\sigma$ if $k_E \not\subset \kappa$, and it is $\kappa^\ell$ with $\sigma$ acting by a cyclic shift if $k_E \subset \kappa$. In the first case the norm of a finite field extension is surjective on units; in the second the norm is $(x_i) \mapsto \prod_i x_i$, which is surjective. Let $r \in R^\times$. Lift a preimage of $r$ modulo $\mathfrak{m}$ to $s_0 \in S^\times$. Then $r_1 = r N(s_0)^{-1} \in 1 + \mathfrak{m}$. Now let $x \in 1 + \mathfrak{m}^j$ with $j \ge 1$. The trace $\mathrm{Tr} = \mathrm{id}_R \otimes \mathrm{Tr}_{E/F}$ maps $S$ onto $R$, since $\mathrm{Tr}_{E/F}(\mathcal{O}_E) = \mathcal{O}_F$ for an unramified extension, so there is $z \in \mathfrak{m}^j S$ with $\mathrm{Tr}(z) = x - 1$. Expanding the product,
$$N(1 + z) = \prod_{i} (1 + \sigma^i(z)) \equiv 1 + \mathrm{Tr}(z) = x \pmod{\mathfrak{m}^{2j} S}.$$
As $\mathcal{O}_E$ has a basis over $\mathcal{O}_F$ that contains $1$, we have $\mathfrak{m}^{2j}S \cap R = \mathfrak{m}^{2j}$, so $x N(1 + z)^{-1} \in 1 + \mathfrak{m}^{j+1}$. By induction we get $z_1, z_2, \ldots$ with $z_j \in \mathfrak{m}^j S$ and $r_1 \prod_{j \le J} N(1 + z_j)^{-1} \in 1 + \mathfrak{m}^{J+1}$. The ring $S$ is finite over the complete local ring $R$, so the product $\prod_j (1 + z_j)$ converges in $S^\times$, and its norm is $r_1$. Then $N(s_0 \prod_j(1 + z_j)) = r$. $\square$

### The unit element for $GL_2$

**Theorem 6.2.9 (the fundamental lemma for the unit element of $GL_2$).** Let $E/F$ be an unramified extension of nonarchimedean local fields, cyclic of prime degree $\ell$. Give $G(E)$ and $G(F)$ the Haar measures with $\mathrm{vol}(K_E) = \mathrm{vol}(K_F) = 1$, and for each regular semisimple $\gamma \in G(F)$ give $T(F) = K^\times$, $K = F[\gamma]$, the measure with $\mathrm{vol}(\mathcal{O}_K^\times) = 1$. Then $1_{K_E}$ and $1_{K_F}$ match. More precisely, for a regular semisimple $\gamma \in G(F)$:

1. if $\gamma$ is not a norm, then $\gamma$ is not conjugate to an element of $K_F$, and $O_\gamma(1_{K_F}) = 0$;
2. if $\gamma = N\delta$ with $\delta$ $\sigma$-regular, then $TO_\delta(1_{K_E}) = O_\gamma(1_{K_F})$, and both are $0$ unless $\gamma \in \mathcal{O}_K^\times$, in which case both equal
$$\sum_{k=0}^{d} [\mathcal{O}_K^\times : R_k^\times], \qquad \text{where } \mathcal{O}_F[\gamma] = R_d.$$

Lean: not stated yet

*Proof.* Identify $F^2$ with $K$, as a free $K$-module of rank $1$ on which $\gamma$ acts by multiplication. This is possible because $\gamma$ is regular semisimple, so $F^2$ is a cyclic $F[\gamma]$-module. Then $T(F) = K^\times$ acts on $K$ by multiplication, and $E^2 = K \otimes_F E$, with $T(E) = (K \otimes_F E)^\times$.

*The orbital integral.* The set $G(F) / K_F$ is the set of $\mathcal{O}_F$-lattices in $F^2 = K$, through $x \mapsto L = x \mathcal{O}_F^2$. The condition $x^{-1}\gamma x \in K_F$ says $\gamma L = L$. For a right $K_F$-invariant function $h \ge 0$ on $G(F)$ with $\mathrm{vol}(K_F) = 1$, unfolding the integral gives
$$\int_{T(F) \backslash G(F)} h(x) \, dx = \sum_{L} \frac{h(L)}{\mathrm{vol}(\mathrm{Stab}_{K^\times}(L))},$$
where $L$ runs over a set of representatives of the $K^\times$-orbits of lattices. So $O_\gamma(1_{K_F})$ is the sum of $1 / \mathrm{vol}(\mathrm{Stab}_{K^\times}(L))$ over the $K^\times$-orbits of lattices $L$ with $\gamma L = L$.

If some lattice satisfies $\gamma L = L$, then the characteristic polynomial of $\gamma$ has coefficients in $\mathcal{O}_F$ and a unit constant term, so $\gamma \in \mathcal{O}_K^\times$. If $\gamma \in \mathcal{O}_K^\times$, then $\gamma^{-1} \in \mathcal{O}_F[\gamma]$ by the Cayley-Hamilton theorem, and $\gamma L = L$ means that $L$ is an $\mathcal{O}_F[\gamma]$-module, that is, $S(L) \supset R_d$. By Lemma 6.2.7, the lattices with $S(L) = R_k$ form a single $K^\times$-orbit $\{y R_k\}$, the stabilizer of $R_k$ in $K^\times$ is $R_k^\times$, and $R_k \supset R_d$ if and only if $k \le d$. So
$$O_\gamma(1_{K_F}) = \sum_{k=0}^d \frac{1}{\mathrm{vol}(R_k^\times)} = \sum_{k=0}^d [\mathcal{O}_K^\times : R_k^\times]$$
if $\gamma \in \mathcal{O}_K^\times$, and $O_\gamma(1_{K_F}) = 0$ otherwise.

*Units are norms.* Let $\gamma \in \mathcal{O}_K^\times$. Then $\gamma \in R_d^\times$, since its inverse lies in $\mathcal{O}_F[\gamma] = R_d$. Apply Lemma 6.2.8, part 3, to $R = R_d$: it is a finite product of complete local rings with finite residue fields, and $R_d \otimes_{\mathcal{O}_F} \mathcal{O}_E$ is an order in $K \otimes_F E$. So there is $\delta_0 \in (R_d \otimes \mathcal{O}_E)^\times \subset T(E)$ with $N_{E/F}(\delta_0) = \gamma$. In particular every regular semisimple $\gamma \in \mathcal{O}_K^\times$ is a norm, and part 1 follows from the computation of $O_\gamma$.

*The twisted orbital integral.* Let $\gamma = N\delta$ with $\delta$ $\sigma$-regular. By Proposition 6.1.7, $\delta$ is $\sigma$-conjugate to an element of $T(E)$ with norm $\gamma$. If $\gamma \in \mathcal{O}_K^\times$, it is $\sigma$-conjugate to $\delta_0$, by part 3 of the same proposition, and $TO_\delta = TO_{\delta_0}$. So we may assume $\delta \in T(E)$, and $\delta = \delta_0$ when $\gamma \in \mathcal{O}_K^\times$. As above, $G(E)/K_E$ is the set of $\mathcal{O}_E$-lattices $M$ in $E^2 = K \otimes_F E$, and $x^{-1}\delta\sigma(x) \in K_E$ says $\delta \sigma(x) \mathcal{O}_E^2 = x\mathcal{O}_E^2$, that is, $\Phi(M) = M$ for the $\sigma$-semilinear map $\Phi(m) = \delta \sigma(m)$, where $\sigma$ acts on $K \otimes_F E$ through the second factor. With $\mathrm{vol}(K_E) = 1$,
$$TO_\delta(1_{K_E}) = \sum_M \frac{1}{\mathrm{vol}(\mathrm{Stab}_{K^\times}(M))},$$
the sum over the $K^\times$-orbits of $\Phi$-stable lattices.

Let $M$ be $\Phi$-stable. Then $\Phi^\ell(m) = N_{E/F}(\delta) m = \gamma m$, so $\gamma M = M$, and as before $\gamma \in \mathcal{O}_K^\times$. This proves that $TO_\delta(1_{K_E}) = 0$ when $\gamma \notin \mathcal{O}_K^\times$. Assume now $\gamma \in \mathcal{O}_K^\times$ and $\delta = \delta_0$.

Let $S = S(M) = \{x \in K \otimes_F E : xM \subset M\}$. It is an order of $K \otimes_F E$ over $\mathcal{O}_E$. It is stable under $\sigma$: if $x \in S$, then $\sigma(x) M = \sigma(x) \delta \sigma(M) = \delta \sigma(xM) \subset \delta\sigma(M) = M$, since $K \otimes_F E$ is commutative. Apply Lemma 6.2.8, part 1, to the $\mathcal{O}_E$-module $S$ with $\tau = \sigma$: then $S = S^\sigma \otimes_{\mathcal{O}_F} \mathcal{O}_E$, where $S^\sigma = S \cap K$ is an order of $K$ that contains $\gamma$. By Lemma 6.2.7, $S^\sigma = R_k$ with $k \le d$, and $S = R_k \otimes_{\mathcal{O}_F} \mathcal{O}_E$.

The algebra $K \otimes_F E$ is quadratic étale over $E$, its maximal order is $\mathcal{O}_K \otimes_{\mathcal{O}_F} \mathcal{O}_E$ because $E/F$ is unramified, and $R_k \otimes \mathcal{O}_E = \mathcal{O}_E + \varpi^k(\mathcal{O}_K \otimes \mathcal{O}_E)$ is its order of index $k$. By Lemma 6.2.7, part 2, over $\mathcal{O}_E$, we have $M = yS$ for some $y \in (K \otimes_F E)^\times$. The condition $\Phi(M) = M$ becomes $\delta \sigma(y) S = y S$, that is, $y^{-1} \delta \sigma(y) \in S^\times$. Since $\delta = \delta_0 \in (R_d \otimes \mathcal{O}_E)^\times \subset S^\times$, this says $u = y^{-1}\sigma(y) \in S^\times$. Now $N(u) = 1$, and by Lemma 6.2.8, part 2, applied to $R = R_k$, there is $s \in S^\times$ with $u = s^{-1}\sigma(s)$. Then $\sigma(y s^{-1}) = y u \sigma(s)^{-1} = y s^{-1}$, so $y_0 = y s^{-1} \in K^\times$ and $M = y_0 S$.

Conversely, for $0 \le k \le d$ and $y \in K^\times$, the lattice $M = y (R_k \otimes \mathcal{O}_E)$ has multiplier ring $R_k \otimes \mathcal{O}_E$, and it is $\Phi$-stable, since $\Phi(M) = \delta y (R_k \otimes \mathcal{O}_E) = M$, as $\delta$ is a unit of $R_k \otimes \mathcal{O}_E$. So for each $k \le d$ the $\Phi$-stable lattices with multiplier ring $R_k \otimes \mathcal{O}_E$ form one $K^\times$-orbit, and the stabilizer of $R_k \otimes \mathcal{O}_E$ in $K^\times$ is $K^\times \cap (R_k \otimes \mathcal{O}_E)^\times = R_k^\times$. Therefore
$$TO_\delta(1_{K_E}) = \sum_{k=0}^d \frac{1}{\mathrm{vol}(R_k^\times)} = O_\gamma(1_{K_F}). \qquad \square$$

The proof shows more: the $\Phi$-stable lattices in $E^2$ are exactly the lattices $M_0 \otimes_{\mathcal{O}_F} \mathcal{O}_E$ with $M_0$ a $\gamma$-stable lattice in $F^2$, after the twist by $\delta_0$. This is the shape of the general proof of Kottwitz, who compares the fixed points of $\Phi$ on the building of $G(E)$ with the fixed points of $\gamma$ on the building of $G(F)$. For $GL_2$ the buildings are trees, and the lattice count above is the count of vertices.

**Example 6.2.10 (split elements).** Let $\gamma = \mathrm{diag}(a, b)$ with $a, b \in \mathcal{O}_F^\times$ and $a \ne b$. Then $K = F \times F$, $\mathcal{O}_F[\gamma] = \mathcal{O}_F + \mathcal{O}_F(0, b - a) = R_d$ with $d = v(a - b)$, and $[\mathcal{O}_K^\times : R_k^\times] = q^{k-1}(q-1)$ for $k \ge 1$. So
$$O_\gamma(1_{K_F}) = 1 + \sum_{k=1}^d q^{k-1}(q - 1) = q^d = |a - b|^{-1}.$$
This agrees with the computation in the proof of Lemma 2.3.3: there $O_\gamma(f) = |1 - b/a|^{-1}\int_K\int_N f(k^{-1}\gamma n k) \, dn \, dk$ for the measure on the split torus that gives its units the volume $1$, and the double integral is $1$ for $f = 1_{K_F}$.

**Remark 6.2.11 (the identity and the archimedean places).** The fundamental lemma concerns the $\sigma$-regular classes, but the trace formula of Section 6.3 also has terms for the classes with central norm. At the identity, the twisted centralizer of $1$ is $G(F)$, and $TO_1(\phi) = \int_{G(F) \backslash G(E)} \phi(x^{-1}\sigma(x)) \, dx$. For $\phi = 1_{K_E}$ the integrand is $1$ exactly on the $x$ with $x^{-1}\sigma(x) \in K_E$. By Lang's theorem over the residue field and Hensel's lemma, $H^1(\langle\sigma\rangle, K_E) = 1$, so such $x$ lie in $G(F) K_E$. Indeed, $k = x^{-1}\sigma(x)$ satisfies $k \sigma(k) \cdots \sigma^{\ell-1}(k) = 1$, so $k = y^{-1}\sigma(y)$ with $y \in K_E$, and $x y^{-1}$ is fixed by $\sigma$. Hence $TO_1(1_{K_E}) = \mathrm{vol}(K_E) / \mathrm{vol}(K_F) = 1 = 1_{K_F}(1)$ with our measures, since $G(F) \backslash G(F) K_E \cong K_F \backslash K_E$. The general matching at the classes with central norm is part of the theorem of [AC89, Chapter 1]. At an archimedean place $v$ of a number field, the extension $E_v / F_v$ is either split, where Lemma 6.2.3 applies, or equal to $\mathbb{C}/\mathbb{R}$ with $\ell = 2$; there Theorem 6.2.4 also holds. Langlands treats this case directly in his book, and [AC89, Chapter 1] treats the archimedean places for $GL_n$.
