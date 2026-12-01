---
title: Twisted conjugacy and the norm map
nodes: []
sources: [AC89, CF67, Neu99]
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## Twisted conjugacy and the norm map

In this section $F$ is a field and $E/F$ is a cyclic extension of prime degree $\ell$. We fix a generator $\sigma$ of $\mathrm{Gal}(E/F)$. We also allow the split case, where $E = F^\ell$ is the product of $\ell$ copies of $F$ and $\sigma(x_1, \ldots, x_\ell) = (x_2, \ldots, x_\ell, x_1)$; this is what $E \otimes_F F_v$ looks like at a place $v$ of a number field that splits in $E$. We write $G = GL_2$, and $\sigma$ acts on $G(E)$ entry by entry. Most statements hold for $GL_n$ with the same proofs, and we say so when it matters.

The twisted trace formula of Section 6.3 is a sum over the orbits of $G(E)$ acting on itself by $\delta \mapsto g^{-1} \delta \sigma(g)$. These orbits are the twisted analogue of conjugacy classes. The norm map attaches to each orbit a conjugacy class of $G(F)$, and the comparison of trace formulas rests on its properties: it is injective on the orbits with regular semisimple norm, its image is described by class field theory, and the twisted centralizers are inner forms of the ordinary centralizers.

### $\sigma$-conjugacy

**Definition 6.1.1 (twisted conjugacy and the norm).** Two elements $\delta, \delta' \in G(E)$ are *$\sigma$-conjugate* if $\delta' = g^{-1} \delta \sigma(g)$ for some $g \in G(E)$. The *twisted centralizer* of $\delta$ is the group
$$G_{\delta\sigma} = \{ g \in G(E) : g^{-1} \delta \sigma(g) = \delta \}.$$
The *norm* of $\delta$ is the element
$$N\delta = \delta \, \sigma(\delta) \, \sigma^2(\delta) \cdots \sigma^{\ell - 1}(\delta) \in G(E).$$

The words come from the semidirect product $G(E) \rtimes \langle \sigma \rangle$. In this group $g^{-1} (\delta \sigma) g = g^{-1} \delta \sigma(g) \sigma$, so $\sigma$-conjugacy is conjugacy of the elements $\delta \sigma$ by elements of $G(E)$, the twisted centralizer is the centralizer of $\delta\sigma$ in $G(E)$, and $(\delta \sigma)^\ell = N\delta$. For $\ell = 1$ everything reduces to ordinary conjugacy.

**Lemma 6.1.2 (the norm and $\sigma$-conjugacy).** Let $\delta, g \in G(E)$.

1. $N(g^{-1} \delta \sigma(g)) = g^{-1} \, N\delta \, g$.
2. $\sigma(N\delta) = \delta^{-1} \, N\delta \, \delta$.
3. The characteristic polynomial of $N\delta$ has coefficients in $F$.

Lean: not stated yet

*Proof.* For part 1, the product $\prod_{i=0}^{\ell-1} \sigma^i(g^{-1} \delta \sigma(g))$ telescopes: the factor $\sigma^{i+1}(g)$ at the end of the $i$-th term cancels against $\sigma^{i+1}(g)^{-1}$ at the start of the next one, and $\sigma^\ell(g) = g$ at the end. For part 2, $\sigma(N\delta) = \sigma(\delta) \cdots \sigma^{\ell-1}(\delta) \, \delta = \delta^{-1} (N\delta) \delta$, since $\sigma^\ell = 1$. Part 2 shows that $N\delta$ and $\sigma(N\delta)$ are conjugate, so their characteristic polynomials agree. The characteristic polynomial of $\sigma(N\delta)$ is obtained from that of $N\delta$ by applying $\sigma$ to the coefficients, so these coefficients are fixed by $\sigma$ and lie in $F$. $\square$

So the conjugacy class of $N\delta$ in $G(E)$ is stable under $\sigma$, and by part 1 it only depends on the $\sigma$-conjugacy class of $\delta$. To get a class in $G(F)$ we use the following fact about $GL_n$.

**Lemma 6.1.3 (rational conjugacy classes).** Let $E/F$ be a field extension and let $n \ge 1$.

1. Two elements of $GL_n(F)$ that are conjugate in $GL_n(E)$ are conjugate in $GL_n(F)$.
2. If $E/F$ is Galois and the conjugacy class of $\gamma \in GL_n(E)$ is stable under $\mathrm{Gal}(E/F)$, then it meets $GL_n(F)$.

Lean: not stated yet

*Proof.* The conjugacy class of $\gamma \in GL_n(k)$, for a field $k$, is determined by the invariant factors $d_1 \mid d_2 \mid \cdots \mid d_n$ of the $k[X]$-module $k^n$ on which $X$ acts by $\gamma$. They are the monic polynomials on the diagonal of the Smith normal form of $X - \gamma$ over the principal ideal domain $k[X]$, and the rational canonical form built from them is an element of the class. For $\gamma \in GL_n(F)$, the Smith normal form of $X - \gamma$ over $F[X]$ is also a Smith normal form over $E[X]$, so the invariant factors over $F$ and over $E$ are the same. This proves part 1. For part 2, the invariant factors of $\tau(\gamma)$ are the polynomials $\tau(d_i)$, for $\tau \in \mathrm{Gal}(E/F)$. If the class is stable, then $\tau(d_i) = d_i$ for all $\tau$, so $d_i \in F[X]$, and the rational canonical form lies in $GL_n(F)$. $\square$

**Definition 6.1.4 (the norm map).** Let $\delta \in G(E)$. By Lemma 6.1.2 and Lemma 6.1.3, the conjugacy class of $N\delta$ in $G(E)$ meets $G(F)$ in exactly one conjugacy class of $G(F)$. We call this class $\mathcal{N}\delta$. It only depends on the $\sigma$-conjugacy class of $\delta$, and the map $\delta \mapsto \mathcal{N}\delta$ from $\sigma$-conjugacy classes in $G(E)$ to conjugacy classes in $G(F)$ is the *norm map*. We say that $\gamma \in G(F)$ is a *norm* if its class is $\mathcal{N}\delta$ for some $\delta$, and that $\delta$ is *$\sigma$-regular* if $\mathcal{N}\delta$ is regular semisimple.

In the split case $E = F^\ell$ the same definition applies, with $G(E) = G(F)^\ell$. For $\delta = (\delta_1, \ldots, \delta_\ell)$ the first entry of $N\delta$ is $\delta_1 \delta_2 \cdots \delta_\ell$, and the other entries are its cyclic rotations, which are conjugate to it. So $\mathcal{N}\delta$ is the class of $\delta_1 \cdots \delta_\ell$, and every class of $G(F)$ is a norm.

**Example 6.1.5 (a norm outside $G(F)$).** The element $N\delta$ itself need not lie in $G(F)$. Let $\ell = 2$, let $x \in E \smallsetminus F$, and let $\delta = \begin{pmatrix} 2 & 2x \\ 0 & 1 \end{pmatrix}$, in characteristic different from $2$ and $3$. Then $N\delta = \delta \sigma(\delta) = \begin{pmatrix} 4 & 4\sigma(x) + 2x \\ 0 & 1 \end{pmatrix}$. The upper right entry is not fixed by $\sigma$, since $4\sigma(x) + 2x - (4x + 2\sigma(x)) = 2(\sigma(x) - x) \ne 0$. But $N\delta$ has the distinct eigenvalues $4$ and $1$, so it is conjugate to $\mathrm{diag}(4, 1)$, and $\mathcal{N}\delta$ is the class of $\mathrm{diag}(4, 1)$.

### Regular norms

Let $\gamma \in G(F)$ be regular semisimple, that is, with distinct eigenvalues. The algebra $K = F[\gamma] \subset M_2(F)$ is a quadratic étale algebra over $F$: a separable quadratic field extension if $\gamma$ is elliptic, and $F \times F$ if $\gamma$ is split. The centralizer of $\gamma$ is the torus $T = G_\gamma$ with $T(R) = (K \otimes_F R)^\times$ for every $F$-algebra $R$. In particular $T(F) = K^\times$ and $T(E) = (K \otimes_F E)^\times$, and $\sigma$ acts on $T(E)$ through the second factor. We write $N_{E/F} : T(E) \to T(F)$ for the norm $t \mapsto t \sigma(t) \cdots \sigma^{\ell-1}(t)$, which is the restriction of $N$ to the commutative group $T(E)$.

**Lemma 6.1.6 (Hilbert 90 for étale algebras).** Let $K$ be a finite étale $F$-algebra and let $t \in (K \otimes_F E)^\times$ satisfy $N_{E/F}(t) = 1$. Then $t = s^{-1} \sigma(s)$ for some $s \in (K \otimes_F E)^\times$.

Lean: not stated yet

*Proof.* The algebra $K$ is a product of finite separable field extensions $K_i$ of $F$, and the statement for $K$ follows from the statement for each $K_i$, so we may assume that $K$ is a field. Since $\ell$ is prime, either $E$ does not embed into $K$, and then $K \otimes_F E$ is a field, cyclic of degree $\ell$ over $K$ with Galois group generated by $1 \otimes \sigma$; or $E$ embeds into $K$ by some $\iota$, and then $x \otimes y \mapsto (x \, \iota(\sigma^i(y)))_{0 \le i < \ell}$ is an isomorphism $K \otimes_F E \cong K^\ell$ under which $1 \otimes \sigma$ becomes the cyclic shift $(s_i) \mapsto (s_{i+1})$, with indices modulo $\ell$. The same holds in the split case $E = F^\ell$. In the first case the statement is Hilbert's Theorem 90 for the cyclic extension $(K \otimes_F E) / K$. In the second case $N_{E/F}(t)$ has all its entries equal to $t_0 t_1 \cdots t_{\ell - 1}$, which is therefore $1$. Put $s_0 = 1$ and $s_{i+1} = s_i t_i$ for $0 \le i < \ell - 1$. Then $s_{\ell-1} t_{\ell-1} = t_0 \cdots t_{\ell-1} = 1 = s_0$, so $s_i^{-1} s_{i+1} = t_i$ for all $i$ modulo $\ell$, which says $t = s^{-1} \sigma(s)$. $\square$

**Proposition 6.1.7 (regular norms).** Let $\gamma \in G(F)$ be regular semisimple, with centralizer $T$ as above.

1. If $\mathcal{N}\delta$ is the class of $\gamma$, then $\delta$ is $\sigma$-conjugate to an element $t \in T(E)$ with $N_{E/F}(t) = \gamma$. Conversely, $\mathcal{N} t$ is the class of $N_{E/F}(t)$ for every $t \in T(E)$.
2. The element $\gamma$ is a norm if and only if $\gamma \in N_{E/F}(T(E))$.
3. Two elements $\delta, \delta' \in G(E)$ with $\mathcal{N}\delta = \mathcal{N}\delta' = $ the class of $\gamma$ are $\sigma$-conjugate. So the norm map is injective on the $\sigma$-regular classes.
4. If $t \in T(E)$ and $N_{E/F}(t) = \gamma$, then $G_{t\sigma} = T(F)$.

Lean: not stated yet

*Proof.* For part 1, write $N\delta = h \gamma h^{-1}$ with $h \in G(E)$, and put $t = h^{-1} \delta \sigma(h)$. By Lemma 6.1.2, part 1, $Nt = \gamma$. By part 2 of the same lemma, $\sigma(Nt) = t^{-1} (Nt) t$. Since $\sigma(\gamma) = \gamma$, the element $t$ commutes with $\gamma$. As $\gamma$ is regular semisimple, its centralizer in $M_2(E)$ is $E[\gamma] = K \otimes_F E$, so $t \in T(E)$. In the commutative ring $K \otimes_F E$ the product $Nt$ is $N_{E/F}(t)$. The converse is clear, since $N_{E/F}(t) \in T(F) \subset G(F)$. Part 2 follows from part 1.

For part 3, part 1 lets us replace $\delta$ and $\delta'$ by $t, t' \in T(E)$ with $N_{E/F}(t) = N_{E/F}(t') = \gamma$. Then $N_{E/F}(t' t^{-1}) = 1$, and Lemma 6.1.6 gives $s \in T(E)$ with $t' t^{-1} = s^{-1} \sigma(s)$. Since $T(E)$ is commutative, $t' = s^{-1} t \sigma(s)$.

For part 4, let $g^{-1} t \sigma(g) = t$. Then $g^{-1} \gamma g = \gamma$ by Lemma 6.1.2, so $g \in T(E)$. Again by commutativity, $t \, g^{-1} \sigma(g) = t$, so $\sigma(g) = g$ and $g \in T(F)$. Conversely, $T(F)$ fixes $t$. $\square$

So the twisted centralizer of a $\sigma$-regular $\delta$ is canonically isomorphic to the centralizer $G_\gamma(F)$ of its norm. This is what allows us to compare twisted orbital integrals on $G(E)$ with orbital integrals on $G(F)$ in Section 6.2, using the same Haar measure on both centralizers.

Over a local field, class field theory computes the image of the norm. Let $F$ be a nonarchimedean local field and $E/F$ a cyclic extension of prime degree $\ell$. Let $\omega = \omega_{E/F}$ be the character of $F^\times$ of order $\ell$ with kernel $N_{E/F}(E^\times)$, given by local class field theory and a choice of an isomorphism $\mathrm{Gal}(E/F) \cong \mu_\ell(\mathbb{C})$.

**Proposition 6.1.8 (local images of the norm).** Let $\gamma \in G(F)$ be regular semisimple and $K = F[\gamma]$.

1. If $K \cong F \times F$ and $\gamma$ has the eigenvalues $a, b \in F^\times$, then $\gamma$ is a norm if and only if $\omega(a) = \omega(b) = 1$.
2. If $K$ is a field into which $E$ does not embed, then $\gamma$ is a norm if and only if $\omega(\det \gamma) = 1$.
3. If $\ell = 2$ and $K \cong E$, then $\gamma$ is a norm.

Lean: not stated yet

*Proof.* By Proposition 6.1.7, part 2, we must decide when $\gamma \in N_{E/F}(T(E))$. In case 1, $T(E) = E^\times \times E^\times$ with the norm in each factor. In case 2, $L = K \otimes_F E$ is a field, cyclic of degree $\ell$ over $K$, and the restriction $\mathrm{Gal}(L/K) \to \mathrm{Gal}(E/F)$ is an isomorphism. The functoriality of the local reciprocity map under the norm (Volume 3, Theorem 2.4.2) says that the diagram formed by the reciprocity maps $K^\times / N_{L/K}(L^\times) \cong \mathrm{Gal}(L/K)$ and $F^\times / N_{E/F}(E^\times) \cong \mathrm{Gal}(E/F)$, the map induced by $N_{K/F}$ and the restriction commutes. As the restriction is bijective, $\gamma \in N_{L/K}(L^\times)$ if and only if $N_{K/F}(\gamma) \in N_{E/F}(E^\times)$, and $N_{K/F}(\gamma) = \det \gamma$. In case 3, the proof of Lemma 6.1.6 gives $K \otimes_F E \cong K \times K$ with $\sigma$ exchanging the factors, and $T(F) = K^\times$ embedded diagonally. The norm of $(s_0, s_1)$ is $(s_0 s_1, s_1 s_0)$, so every element of $K^\times$ is a norm. $\square$

So, for $\ell$ odd, a regular elliptic element is a norm exactly when its determinant is a norm from $E$, while a split element needs both eigenvalues to be norms. In each case the norms form an open subset of the regular semisimple set, a union of cosets of an open subgroup of finite index in $T(F)$.

**Remark 6.1.9 (global norms).** Let $F$ be a number field and $E/F$ cyclic of prime degree. A regular semisimple $\gamma \in G(F)$ is a norm from $G(E)$ if and only if it is a norm from $G(E_v)$ at every place $v$ of $F$, where $E_v = E \otimes_F F_v$. By Proposition 6.1.7, which holds over any field, this means: $\gamma \in N_{E/F}(T(E))$ if and only if $\gamma \in N_{E_v/F_v}(T(E_v))$ for all $v$. If $K = F[\gamma]$ is a field into which $E$ does not embed, this is the Hasse norm theorem for the cyclic extension $K \otimes_F E$ of $K$. If $K = F \times F$, it is the Hasse norm theorem for $E/F$, applied to both eigenvalues. If $K \cong E$, every element is a norm, locally and globally. For the Hasse norm theorem see [CF67, Chapter VII] or [Neu99, Chapter VI]. This local-global principle is the reason why the geometric sides of the two trace formulas in Section 6.3 can be matched term by term.

### Central norms and cyclic algebras

The norm of $\delta$ is central if and only if $N\delta = a \cdot 1$ for a scalar $a$, since a scalar matrix is only conjugate to itself, and then $a \in F^\times$ by Lemma 6.1.2. These classes give the identity terms of the twisted trace formula, and their twisted centralizers need not be isomorphic to $G(F)$. Let $A_a = (E/F, \sigma, a)$ be the cyclic algebra: the $F$-algebra generated by $E$ and an element $j$ with the relations $j x = \sigma(x) j$ for $x \in E$ and $j^\ell = a$. It is a central simple $F$-algebra of dimension $\ell^2$, and it is isomorphic to $M_\ell(F)$ if and only if $a \in N_{E/F}(E^\times)$ [CF67, Chapter VII].

**Proposition 6.1.10 (central norms).** Let $E/F$ be a cyclic field extension of prime degree $\ell$ and let $a \in F^\times$.

1. For $\delta \in G(E)$ with $N\delta = a$, the rule $j \cdot v = \delta \sigma(v)$ makes $E^2$ into a left $A_a$-module $M_\delta$. The map $\delta \mapsto M_\delta$ is a bijection from the set of $\sigma$-conjugacy classes of such $\delta$ onto the set of isomorphism classes of $A_a$-modules of dimension $2\ell$ over $F$, and $G_{\delta\sigma} = \mathrm{Aut}_{A_a}(M_\delta)$.
2. If $\ell$ is odd, there is a $\delta$ with $N\delta = a$ if and only if $a \in N_{E/F}(E^\times)$. In that case $\delta$ is $\sigma$-conjugate to the scalar $c \in E^\times$ with $N_{E/F}(c) = a$, and $G_{\delta\sigma} \cong GL_2(F)$.
3. If $\ell = 2$, there is exactly one $\sigma$-conjugacy class with $N\delta = a$ for each $a \in F^\times$, and $G_{\delta\sigma} \cong A_a^\times$. This is $GL_2(F)$ if $a \in N_{E/F}(E^\times)$, and the multiplicative group of a quaternion division algebra over $F$ otherwise.

Lean: not stated yet

*Proof.* For part 1, the map $v \mapsto \delta \sigma(v)$ is $\sigma$-semilinear, so $j (x v) = \sigma(x) (j v)$ for $x \in E$, and its $\ell$-th power is $v \mapsto \delta \sigma(\delta) \cdots \sigma^{\ell-1}(\delta) v = a v$. So $M_\delta$ is an $A_a$-module. An $E$-linear bijection $g$ of $E^2$ is an isomorphism $M_{\delta'} \to M_\delta$ if and only if $g \delta' \sigma(v) = \delta \sigma(g v)$ for all $v$, that is, $\delta' = g^{-1} \delta \sigma(g)$. With $\delta' = \delta$ this identifies $G_{\delta\sigma}$ with $\mathrm{Aut}_{A_a}(M_\delta)$, and in general it shows that the map is well defined and injective on classes. For surjectivity, let $M$ be an $A_a$-module of $F$-dimension $2\ell$. Then $M$ is an $E$-vector space of dimension $2$. Choose a basis $e_1, e_2$, and let $\delta$ be the matrix whose columns are the coordinates of $j e_1$ and $j e_2$. For $v = \sum v_i e_i$ we get $j v = \sum \sigma(v_i) j e_i = \delta \sigma(v)$, and $j^\ell = a$ gives $N\delta = a$.

For parts 2 and 3, recall that $A_a$ is simple. If $A_a \cong M_\ell(F)$, every $A_a$-module is a direct sum of copies of the simple module $F^\ell$, so there is exactly one module of $F$-dimension $2\ell$, namely $(F^\ell)^2$, and its automorphism group is $GL_2(F)$. If $a = N_{E/F}(c)$, the scalar $c$ gives such a module, so every $\delta$ with $N\delta = a$ is $\sigma$-conjugate to $c$. If $A_a$ is not split, it is a division algebra, since its degree $\ell$ is prime, and every module is free, of $F$-dimension divisible by $\ell^2$. For $\ell$ odd, $\ell^2$ does not divide $2\ell$, so there is no module, and no $\delta$. For $\ell = 2$, the only module of dimension $4$ is $A_a$ itself, whose automorphism group is $(A_a^{\mathrm{op}})^\times$, and $A_a^{\mathrm{op}} \cong A_a$ by the canonical involution of a quaternion algebra. In the split case with $\ell = 2$ the module $(F^2)^2$ is isomorphic to $M_2(F) = A_a$ as well, so in both cases $G_{\delta\sigma} \cong A_a^\times$. $\square$

So for $\ell = 2$ and a local field $F$, the elements of $F^\times$ that are not norms from $E$ are still norms of elements of $GL_2(E)$, and the corresponding twisted centralizer is the multiplicative group $D^\times$ of the quaternion division algebra over $F$. This is the first place where an inner form of $GL_2$ enters the theory of base change. The comparison of the identity terms in Section 6.3 has to account for these classes.

**Remark 6.1.11 (twisted centralizers in general).** In general the twisted centralizer $G_{\delta\sigma}$ is the group of $F$-points of an algebraic group over $F$, which is an inner form of the centralizer $G_\gamma$ of an element $\gamma$ in the class $\mathcal{N}\delta$, when $\mathcal{N}\delta$ is semisimple. Proposition 6.1.7 and Proposition 6.1.10 are the two cases of this statement for $GL_2$ with semisimple norm. For $GL_n$ the same holds, and the norm map is injective on all semisimple classes; see [AC89, Chapter 1, Section 1]. The classes whose norm is not semisimple have non-closed twisted orbits and enter the trace formula only through the unipotent terms, which are absent from the simple form we use.
