---
title: The comparison and the global correspondence
nodes: [LGZWX81F9A]
sources: [JL70]
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## The comparison and the global correspondence

This section compares the trace formula of Theorem 2.3.8 for $G = PGL_2$ with the trace formula of Corollary 2.2.5 for $G' = D^\times / F^\times$. For matching test functions the geometric sides agree term by term: the classes of $G'(F)$ give the elliptic classes of $G(F)$ that are elliptic at every place of $S$, the other elliptic classes of $G(F)$ give $0$, the sign $-1$ occurs once for each place of $S$, and the number of these places is even. The identity terms agree by the equality of the Tamagawa numbers. So the spectral sides agree. The one-dimensional representations cancel against the residual spectrum, and a separation argument with the Hecke eigenvalues, strong multiplicity one and the linear independence of characters gives the global correspondence.

Throughout, $D$ is a quaternion division algebra over $F$ with ramification set $S$, so $|S| \ge 2$ is even by Theorem 2.2.2. We use the notation of Sections 2.2 and 2.4.

### Matching global functions

At each $v \notin S$ we fixed an isomorphism $G'(F_v) \cong G(F_v)$, which maps $K'_v$ onto $K_v$ for almost all $v$, and we give $G'(F_v)$ the measure of $G(F_v)$. At each $v \in S$ we give $G(F_v)$ and $G'(F_v)$ measures as in Theorem 2.4.8, part 3. For each global torus $T_E$ that occurs in both groups, the measures on $T_E(F_v)$ are the same on both sides. We give the global groups the product measures; for the groups $G$ and $G'$ we may and do choose them so that they are the Tamagawa measures, with the local factors of Example 2.4.9 at the places of $S$.

**Definition 2.5.1 (matching global functions).** Functions $f = \bigotimes_v f_v \in C_c^\infty(G(\mathbb{A}))$ and $f' = \bigotimes_v f'_v \in C_c^\infty(G'(\mathbb{A}))$ *match* if $f_v$ corresponds to $f'_v$ under the isomorphism $G'(F_v) \cong G(F_v)$ for each $v \notin S$, and $f_v$ and $f'_v$ match in the sense of Definition 2.4.2 for each $v \in S$.

By Theorem 2.4.8, part 1, every $f' = \bigotimes_v f'_v$ has a matching $f$, and by part 2 every $f$ with vanishing hyperbolic orbital integrals at the places of $S$ has a matching $f'$. For matching $f$ and $f'$, the function $f$ has vanishing hyperbolic orbital integrals at the places of $S$, and there are at least two of them. So Theorem 2.3.8 applies to $f$.

**Lemma 2.5.2 (global classes).** Let $f$ and $f'$ match.
1. Let $\gamma' \in G'(F)$, $\gamma' \neq 1$, and let $E = F[\gamma']$. There is a regular elliptic $\gamma \in G(F)$ whose lift has the same characteristic polynomial as a lift of $\gamma'$, up to a scalar, and $\gamma' \mapsto \gamma$ is an injective map from the classes of $G'(F)$ other than $1$ to the regular elliptic classes of $G(F)$. The centralizers $G'_{\gamma'}$ and $G_\gamma$ are isomorphic over $F$.
2. A regular elliptic class of $G(F)$, with quadratic field $E$, is in the image of this map if and only if $E \otimes_F F_v$ is a field for each $v \in S$.
3. If a regular elliptic $\gamma \in G(F)$ is not in the image, then $O_\gamma(f) = 0$.

Lean: not stated yet

*Proof.* For part 1, the field $E$ embeds in $M_2(F)$ by its regular representation on $E \cong F^2$, and the image $\tilde\gamma$ of a lift $\tilde\gamma'$ has the same characteristic polynomial. It is regular, and elliptic since $E$ is a field. By the rational canonical form in $GL_2(F)$ and by Proposition 2.2.6, part 2, in $D^\times$, the class of $\tilde\gamma$ in $GL_2(F)$ and the class of $\tilde\gamma'$ in $D^\times$ are both determined by the characteristic polynomial, and the scalars act in the same way on both sides. This gives the injectivity. Both centralizers are $T_E$, or the extension of $\mathbb{Z}/2$ by $T_E$ through the Galois action when the trace is $0$, so they are isomorphic. For part 2, $\gamma$ is in the image if and only if $E$ embeds in $D$. By the local-global principle for the Brauer group (Volume 3, Chapter 7), a quadratic field $E$ embeds in $D$ if and only if $E$ splits $D$, if and only if $E_v$ splits $D_v$ at every $v$, and at $v \in S$ this means that $E_v$ is a field (a quadratic extension of $F_v$ splits the division algebra $D_v$, and $F_v \times F_v$ does not). This is Exercise 10. For part 3, there is $v \in S$ with $E \otimes_F F_v \cong F_v \times F_v$, so $\gamma$ is split regular in $G(F_v)$. The global orbital integral is the product of the local ones, and $O_\gamma(f_v) = 0$.

**Lemma 2.5.3 (the geometric sides agree).** Let $f$ and $f'$ match. Then:
1. For $\gamma' \in G'(F)$, $\gamma' \neq 1$, with image $\gamma$, we have $\mathrm{vol}(G_\gamma(F) \backslash G_\gamma(\mathbb{A})) \, O_\gamma(f) = \mathrm{vol}(G'_{\gamma'}(F) \backslash G'_{\gamma'}(\mathbb{A})) \, O_{\gamma'}(f')$.
2. $\mathrm{vol}(G(F) \backslash G(\mathbb{A})) \, f(1) = \mathrm{vol}(G'(F) \backslash G'(\mathbb{A})) \, f'(1)$.
3. The geometric side of Theorem 2.3.8 for $f$ equals the geometric side of Corollary 2.2.5 for $f'$.

Lean: not stated yet

*Proof.* For part 1, the isomorphism of the centralizers of Lemma 2.5.2 is defined over $F$ and respects the local measures, so the volumes are equal. The global orbital integrals are products:
$$O_\gamma(f) = \prod_{v \notin S} O_{\gamma}(f_v) \prod_{v \in S} O_\gamma(f_v) = \prod_{v \notin S} O_{\gamma'}(f'_v) \prod_{v \in S} \big(-O_{\gamma'}(f'_v)\big) = (-1)^{|S|} O_{\gamma'}(f').$$
At $v \notin S$ the orbital integrals agree, since the isomorphism $G'(F_v) \cong G(F_v)$ maps $\gamma'$ to a conjugate of $\gamma$. Since $|S|$ is even, $(-1)^{|S|} = 1$. This is the point where the global constraint on $S$ enters: it is Hilbert reciprocity.

For part 2, $f(1) = \prod_v f_v(1)$ and $f'(1) = \prod_v f'_v(1)$, with $f_v(1) = f'_v(1)$ for $v \notin S$ trivially and for $v \in S$ by Theorem 2.4.8, part 3. For the Tamagawa measures, $\mathrm{vol}(G(F) \backslash G(\mathbb{A})) = \tau(PGL_2) = 2$ and $\mathrm{vol}(G'(F) \backslash G'(\mathbb{A})) = \tau(D^\times / \mathbb{G}_m) = 2$, by the theorem of Weil on the Tamagawa numbers of the adjoint groups of type $A_1$ (Weil, *Adeles and algebraic groups*, Birkhäuser, 1982, Chapter III). By Example 2.4.9, the local measures that we use at the places of $S$ are the Tamagawa measures up to the same factor on both sides, so the two volumes are equal. Kottwitz proved that the Tamagawa number does not change under inner twisting, for every connected reductive group (Kottwitz, *Tamagawa numbers*, Annals of Mathematics 127, 1988).

For part 3, the geometric side of Theorem 2.3.8 is the identity term plus the sum over the regular elliptic classes of $G(F)$. By Lemma 2.5.2 the classes not in the image contribute $0$, and the classes in the image correspond bijectively to the classes of $G'(F)$ other than $1$. By Remark 2.2.7 the geometric side of Corollary 2.2.5 is the identity term plus the sum over these classes. Parts 1 and 2 give the equality term by term.

**Proposition 2.5.4 (the spectral identity).** For matching $f$ and $f'$,
$$\sum_{\pi} \mathrm{tr} \, \pi(f) = \sum_{\pi', \ \dim \pi' > 1} m(\pi') \, \mathrm{tr} \, \pi'(f'),$$
where the first sum runs over the cuspidal automorphic representations of $G(\mathbb{A})$, and the second over the irreducible representations of $G'(\mathbb{A})$ of dimension greater than one in $L^2(G'(F) \backslash G'(\mathbb{A}))$.

Lean: not stated yet

*Proof.* By Lemma 2.5.3, Theorem 2.3.8 and Corollary 2.2.5, the spectral sides agree:
$$\sum_{\pi} \mathrm{tr} \, \pi(f) + \sum_{\chi^2 = 1} \mathrm{tr}(\chi \circ \det)(f) = \sum_{\pi'} m(\pi') \, \mathrm{tr} \, \pi'(f').$$
By Example 2.2.8 the one-dimensional $\pi'$ are the $\chi \circ \mathrm{Nrd}$ with $\chi^2 = 1$, each with multiplicity one. For each such $\chi$,
$$\mathrm{tr}(\chi \circ \det)(f) = \prod_v \int_{G(F_v)} f_v(g)\chi_v(\det g) \, dg = (-1)^{|S|} \prod_v \int_{G'(F_v)} f'_v(x)\chi_v(\mathrm{Nrd}\,x) \, dx = \mathrm{tr}(\chi \circ \mathrm{Nrd})(f'),$$
by Corollary 2.4.5 at the places of $S$ and by the identification of the groups at the other places. So the residual terms on the left cancel the one-dimensional terms on the right.

### The theorem

For a finite set $P$ of places containing the archimedean places, let $\mathcal{H}^P$ be the restricted tensor product of the spherical Hecke algebras $\mathcal{H}(G(F_v), K_v)$ for $v \notin P$. An irreducible representation $\pi$ of $G(\mathbb{A})$ that is unramified outside $P$ defines a character $c(\pi)$ of $\mathcal{H}^P$, through the action of $\mathcal{H}^P$ on the line $\bigotimes_{v \notin P} \pi_v^{K_v}$; by the Satake isomorphism (Volume 5, Theorem 3.4.6) it is the family of the Satake parameters of the $\pi_v$, $v \notin P$. For $P \supset S$ the same holds for $G'$ through the fixed isomorphisms.

**Lemma 2.5.5 (separation of the Hecke eigenvalues).** Let $P$ be a finite set of places containing $S$ and the archimedean places, and let $f_P$ and $f'_P$ be matching functions on $G(F_P) = \prod_{v \in P} G(F_v)$ and $G'(F_P)$, in the sense that their factors match at the places of $S$ and agree at the places of $P \smallsetminus S$. Suppose that the identity
$$\sum_{\pi} \mathrm{tr} \, \pi_P(f_P) \, \hat h(c(\pi)) = \sum_{\pi'} m(\pi') \, \mathrm{tr} \, \pi'_P(f'_P) \, \hat h(c(\pi'))$$
holds for all $h \in \mathcal{H}^P$, the sums over the $\pi$ and $\pi'$ of Proposition 2.5.4 that are unramified outside $P$, where $\hat h(c)$ is the value of the character $c$ on $h$. Then for each character $c$ of $\mathcal{H}^P$,
$$\sum_{c(\pi) = c} \mathrm{tr} \, \pi_P(f_P) = \sum_{c(\pi') = c} m(\pi') \, \mathrm{tr} \, \pi'_P(f'_P).$$

Lean: not stated yet

*Sketch of proof.* Fix $f_P$ and $f'_P$. Only the $\pi$ with $\pi_P$ having a vector fixed by a fixed open compact subgroup of $G(F_{P, f})$ and with $\pi_\infty$ of bounded type contribute, and the sums converge absolutely, since $R(f_P \otimes h)$ is of trace class. At each $v \notin P$ the Satake parameters of the unitary representations that occur lie in a compact set, by the trivial bound $q_v^{-1/2} \le |\alpha_v| \le q_v^{1/2}$ for the unitary spherical representations. So both sides are absolutely convergent sums of the functions $\hat h$ on a compact set, with summable coefficients. The functions $\hat h$, $h \in \mathcal{H}^P$, separate the points of this compact set and form an algebra closed under complex conjugation (since $\hat h(c)$ for the adjoint $h^*$ is $\overline{\hat h(c)}$ on unitary characters), so by the theorem of Stone and Weierstrass they are dense in its continuous functions. A measure that is a summable sum of point masses and integrates every $\hat h$ to $0$ is $0$, which gives the claim. The full argument, which needs care because there are infinitely many places outside $P$, is in [JL70, Section 16], in Langlands, *Base change for GL(2)*, Section 11, and in Gelbart and Jacquet, *Forms of GL(2) from the analytic point of view*, Section 7.

**Theorem 2.5.6 (the global Jacquet-Langlands correspondence).** Let $D$ be a quaternion division algebra over $F$ with ramification set $S$.
1. Let $\pi'$ be an irreducible representation of $G'(\mathbb{A})$ of dimension greater than one in $L^2(G'(F) \backslash G'(\mathbb{A}))$. Then $m(\pi') = 1$, and there is a unique cuspidal automorphic representation $\pi$ of $G(\mathbb{A})$ with $\pi_v \cong \pi'_v$ for all $v \notin S$. For $v \in S$, $\pi_v$ is in the discrete series and $\mathrm{JL}(\pi_v) \cong \pi'_v$.
2. The map $\pi' \mapsto \pi$ is a bijection onto the set of the cuspidal automorphic representations $\pi$ of $G(\mathbb{A})$ such that $\pi_v$ is in the discrete series for each $v \in S$.

The same statements hold for $GL_2$ and $D^\times$ with any central character.

Node: LGZWX81F9A · Lean: `Langlands.GlobalJacquetLanglandsGL2` (status: stated)

The Lean statement is a special case, the theorem of Eichler of Section 2.6: $F = \mathbb{Q}$, $D$ definite and ramified at one prime $p$ and at $\infty$, the representations unramified outside $p$ with trivial component at $\infty$. We give the proof for the trivial central character. For a central character $\omega$, the same proof works with the space of functions that transform under $Z(\mathbb{A})$ by $\omega$, and with test functions that transform by $\omega^{-1}$.

*Proof.* Step 1 (the identity). Proposition 2.5.4 gives
$$\sum_{\pi} \mathrm{tr} \, \pi(f) = \sum_{\pi', \ \dim \pi' > 1} m(\pi') \, \mathrm{tr} \, \pi'(f') \qquad (*)$$
for all matching $f$ and $f'$.

Step 2 (separation). Let $P$ be a finite set of places containing $S$ and the archimedean places. Take $f = f_P \otimes h$ and $f' = f'_P \otimes h$ with $f_P$ and $f'_P$ matching and $h \in \mathcal{H}^P$. They match. Then $\mathrm{tr} \, \pi(f) = \mathrm{tr} \, \pi_P(f_P) \, \hat h(c(\pi))$ if $\pi$ is unramified outside $P$, and $\mathrm{tr} \, \pi(f) = 0$ otherwise, since $\pi_v(h_v) = 0$ when $\pi_v$ has no $K_v$-fixed vector. So $(*)$ is the identity of Lemma 2.5.5, and for each character $c$ of $\mathcal{H}^P$,
$$\sum_{c(\pi) = c} \mathrm{tr} \, \pi_P(f_P) = \sum_{c(\pi') = c} m(\pi') \, \mathrm{tr} \, \pi'_P(f'_P). \qquad (**)$$

Step 3 (strong multiplicity one). By Theorem 4.4.1 of Volume 5, whose proof works over any number field, the left side of $(**)$ has at most one term: two cuspidal $\pi$ with the same $c$ agree at all places outside $P$, so they are equal. The right side is a finite sum: the $\pi'$ with $c(\pi') = c$ and with $\mathrm{tr} \, \pi'_P(f'_P) \neq 0$ for a fixed $f'_P$ have bounded type at $P$, and there are finitely many by Corollary 2.2.5.

Step 4 (the components). Let $\pi'$ be as in part 1. Choose $P$ so that $\pi'$ is unramified outside $P$, and let $c = c(\pi')$. Let $\pi'_1 = \pi', \pi'_2, \ldots, \pi'_r$ be the distinct representations with $c(\pi'_j) = c$ that have a vector fixed by the same open compact subgroup at $P$ as $\pi'$. Choose $f'_P = \bigotimes_{v \in P} f'_v$ with $f'_v$ arbitrary for $v \in S$ and $f'_v = f_v$ arbitrary for $v \in P \smallsetminus S$, and matching $f_v$ for $v \in S$ by Theorem 2.4.8. By the linear independence of the characters of the irreducible representations of $G'(F_P)$, the right side of $(**)$ is not identically zero as a function of $f'_P$. So the left side is not zero for some choice, and there is a cuspidal $\pi$ with $c(\pi) = c$, unique by Step 3. Then
$$\prod_{v \in P \smallsetminus S} \mathrm{tr} \, \pi_v(f_v) \prod_{v \in S} \mathrm{tr} \, \pi_v(f_v) = \sum_{j=1}^r m(\pi'_j) \prod_{v \in P \smallsetminus S} \mathrm{tr} \, \pi'_{j, v}(f_v) \prod_{v \in S} \mathrm{tr} \, \pi'_{j, v}(f'_v).$$
The functions $f_v$ for $v \in P \smallsetminus S$ are arbitrary. By the linear independence of the characters of $G(F_{P \smallsetminus S})$, every $\pi'_j$ for which the product over $S$ is not identically zero has $\pi'_{j, v} \cong \pi_v$ for all $v \in P \smallsetminus S$, and then
$$\prod_{v \in S} \mathrm{tr} \, \pi_v(f_v) = \sum_{j} m(\pi'_j) \prod_{v \in S} \mathrm{tr} \, \pi'_{j, v}(f'_v),$$
the sum over the $j$ with these components outside $S$, which include $j = 1$. The right side is not identically zero. Now let $v \in S$. The component $\pi_v$ is infinite-dimensional by Proposition 4.2.3, part 4, of Volume 5, and it is unitary, so it is either an irreducible principal series or a discrete series representation (for $PGL_2(F_v)$ these are all the infinite-dimensional irreducible unitary representations, and the complementary series are principal series). If $\pi_v$ were a principal series, then $\mathrm{tr} \, \pi_v(f_v) = 0$ for every $f_v$ that matches some $f'_v$, by Proposition 2.4.4, and the left side would vanish identically. So $\pi_v$ is in the discrete series, and $\mathrm{tr} \, \pi_v(f_v) = \mathrm{tr} \, \mathrm{JL}(\pi_v)(f'_v)$ by Proposition 2.4.4 and Theorem 2.4.6. The identity becomes
$$\prod_{v \in S} \mathrm{tr} \, \mathrm{JL}(\pi_v)(f'_v) = \sum_{j} m(\pi'_j) \prod_{v \in S} \mathrm{tr} \, \pi'_{j, v}(f'_v)$$
for all $f'_S$. By the linear independence of the characters of the compact group $G'(F_S)$, the sum has exactly one term, its multiplicity is $1$, and its components at $S$ are the $\mathrm{JL}(\pi_v)$. Since $j = 1$ is in the sum, $m(\pi') = 1$, $\pi'_v \cong \pi_v$ for $v \in P \smallsetminus S$, and $\pi'_v \cong \mathrm{JL}(\pi_v)$ for $v \in S$. Outside $P$ the components agree because $c(\pi) = c(\pi')$. This proves part 1, with the uniqueness of $\pi$ from strong multiplicity one. The same argument shows that $\pi' \mapsto \pi$ is injective: two $\pi'$ with the same image have the same $c$ and the same components at $P$, so they are the single term above.

Step 5 (surjectivity). Let $\pi$ be cuspidal with $\pi_v$ in the discrete series for all $v \in S$. Choose $P$ with $\pi$ unramified outside $P$ and let $c = c(\pi)$. For $v \in S$ let $f'_v = \dim(\sigma_v)\overline{\Theta_{\sigma_v}}/\mathrm{vol}(G'(F_v))$ with $\sigma_v = \mathrm{JL}(\pi_v)$, and let $f_v$ match it, so that $\mathrm{tr} \, \pi_v(f_v) = \mathrm{tr} \, \sigma_v(f'_v) = 1$. For $v \in P \smallsetminus S$ choose $f_v$ with $\mathrm{tr} \, \pi_v(f_v) \neq 0$. Then the left side of $(**)$ is not zero, so the right side has a term $\pi'$ with $c(\pi') = c$ and $\dim \pi' > 1$. By Step 4 its image is a cuspidal representation with the parameters $c$, which is $\pi$ by strong multiplicity one.

**Remark 2.5.7 (what is proved and what is cited).** The proof above is complete given the following results, which we cite: the simple trace formula of Arthur (Theorem 2.3.8), whose proof needs the full trace formula for $GL_2$; the existence of matching functions (Theorem 2.4.8, parts 1 and 2), which rests on the theory of Shalika germs and on Harish-Chandra's theory of characters; the local correspondence (Theorem 2.4.6), whose existence part Jacquet and Langlands also proved by a global argument of the same kind; the separation lemma (Lemma 2.5.5); strong multiplicity one; and the equality of the Tamagawa numbers. Theorem 2.3.6 alone, with a cuspidal and an elliptic place, is not enough: the functions that match arbitrary functions on $G'(F_v)$, $v \in S$, are neither cuspidal nor elliptic, and the identity term is lost, so the representations $\pi'$ with a one-dimensional component at a place of $S$ are not seen. Jacquet and Langlands [JL70, Chapter III, Section 16] used the full trace formula for $GL_2$ instead, and checked that the additional terms cancel.

**Corollary 2.5.8 (multiplicity one for D).** Every irreducible representation of $G'(\mathbb{A})$ occurs in $L^2(G'(F) \backslash G'(\mathbb{A}))$ with multiplicity at most one, and two such representations that are isomorphic at almost all places are equal.

Lean: not stated yet

*Proof.* For $\dim \pi' > 1$ the multiplicity is one by Theorem 2.5.6, and the second statement follows from strong multiplicity one for $G$ through the injective map $\pi' \mapsto \pi$ and the uniqueness of $\mathrm{JL}$. For the one-dimensional $\pi'$ it is Example 2.2.8, and a one-dimensional $\chi \circ \mathrm{Nrd}$ is not isomorphic at almost all places to a $\pi'$ of dimension greater than one, since the image of the latter is cuspidal and has infinite-dimensional components at all places.
