---
title: Parabolic subgroups and the spaces a_P
nodes: []
sources: [AC89]
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## Parabolic subgroups and the spaces $\mathfrak{a}_P$

In Chapter 3 the group was $PGL_2$, and the height of a point $x$ in the cusp was the real number $H(x) = \log|a|$. For a general group the height takes values in a real vector space $\mathfrak{a}_0$, and each standard parabolic subgroup $P$ gives a quotient $\mathfrak{a}_P$ of it. This section sets up these spaces, their roots, coroots and weights, and the characteristic functions $\tau_P^Q$ and $\hat\tau_P^Q$ of the cones that they define. Nothing here is deep. But every later formula of the chapter is written in this notation, so we fix it with care. We follow Arthur's notes, Sections 2 and 5. For the algebraic groups we use Borel, *Linear algebraic groups*, Graduate Texts in Mathematics 126, Sections 20 and 21, and Borel and Tits, *Groupes réductifs*, Publications Mathématiques de l'IHÉS 27 (1965).

### The group and its standard parabolic subgroups

Let $F$ be a number field with adele ring $\mathbb{A}$, and let $G$ be a connected reductive group over $F$. Fix a minimal parabolic subgroup $P_0$ of $G$ defined over $F$, and a Levi component $M_0$ of $P_0$ defined over $F$. Let $A_0$ be the split component of $M_0$, that is the largest $F$-split torus in the center of $M_0$. Then $A_0$ is a maximal $F$-split torus of $G$, and $M_0$ is its centralizer.

A *standard parabolic subgroup* is a parabolic subgroup $P$ of $G$ defined over $F$ that contains $P_0$. It has a unique Levi component $M_P$ that contains $M_0$, and we write $P = M_P N_P$ with $N_P$ the unipotent radical. We say that $P$ is standard, and that $M_P$ is a standard Levi subgroup. Let $A_P$ be the split component of $M_P$. Then $A_P \subset A_0$.

Let $\Phi_0$ be the set of roots of $A_0$ in $G$, the relative roots. It is a root system in the subspace of $X(A_0) \otimes \mathbb{R}$ that it spans, possibly not reduced. The group $P_0$ gives a set of positive roots and a basis $\Delta_0$ of simple roots. The relative Weyl group is $W_0 = N_G(A_0)(F) / M_0(F)$. It is the Weyl group of $\Phi_0$. These facts are in Borel, Section 21. The standard parabolic subgroups are in bijection with the subsets of $\Delta_0$: to $P$ corresponds the set $\Delta_0^P$ of the simple roots of $A_0$ in $M_P$. The map $P \mapsto \Delta_0^P$ preserves inclusion, $\Delta_0^{P_0} = \emptyset$ and $\Delta_0^G = \Delta_0$. For $G = GL_n$ this is Example 3.5.7 of Volume 2.

If $G$ is anisotropic modulo its center, then $\Delta_0$ is empty, $P_0 = G$, and $G$ is the only standard parabolic subgroup. All the constructions of this chapter then reduce to the compact case of Chapter 1. This happens for the multiplicative group of a quaternion division algebra, which appeared in Chapter 2.

### The spaces $\mathfrak{a}_P$ and the maps $H_P$

Let $X(M_P)_F$ be the group of characters of $M_P$ defined over $F$. Put
$$\mathfrak{a}_P = \mathrm{Hom}_\mathbb{Z}(X(M_P)_F, \mathbb{R}), \qquad \mathfrak{a}_P^* = X(M_P)_F \otimes_\mathbb{Z} \mathbb{R}.$$
The restriction map $X(M_P)_F \to X(A_P)_F$ is injective with finite cokernel. So also $\mathfrak{a}_P = \mathrm{Hom}(X(A_P)_F, \mathbb{R})$, and $\dim \mathfrak{a}_P = \dim A_P$. We write $\mathfrak{a}_0 = \mathfrak{a}_{P_0}$.

**Definition 4.1.1 (the map $H_P$).** For $m \in M_P(\mathbb{A})$ let $H_P(m) \in \mathfrak{a}_P$ be the vector with
$$\langle H_P(m), \chi \rangle = \log |\chi(m)|, \qquad \chi \in X(M_P)_F,$$
where $|\cdot|$ is the adelic absolute value. Let $M_P(\mathbb{A})^1$ be the kernel of $H_P$ on $M_P(\mathbb{A})$, and put $G(\mathbb{A})^1 = M_G(\mathbb{A})^1$.

The map $H_P : M_P(\mathbb{A}) \to \mathfrak{a}_P$ is a continuous homomorphism. By the product formula it is trivial on $M_P(F)$, so $M_P(F) \subset M_P(\mathbb{A})^1$. Let $A_P^\infty$ be the identity component of the group of real points of the largest $\mathbb{Q}$-split subtorus of $\mathrm{Res}_{F/\mathbb{Q}} A_P$, seen as a subgroup of $A_P(F \otimes_\mathbb{Q} \mathbb{R}) \subset A_P(\mathbb{A})$. For $F = \mathbb{Q}$ it is the group $A_P(\mathbb{R})^0$ of Arthur's notes. The map $H_P$ is an isomorphism from $A_P^\infty$ onto $\mathfrak{a}_P$, and
$$M_P(\mathbb{A}) = M_P(\mathbb{A})^1 \times A_P^\infty.$$
For $G = GL_n$ and $F = \mathbb{Q}$, $A_G^\infty$ is the group of positive scalar matrices in $GL_n(\mathbb{R})$, and $G(\mathbb{A})^1$ is the group of $x$ with $|\det x| = 1$. The space $G(F) \backslash G(\mathbb{A})^1$ has finite volume. This is the theorem of Borel and Harish-Chandra; for $GL_n$ it follows from the reduction theory of Volume 7, Theorem 1.1.7.

We fix a maximal compact subgroup $K = \prod_v K_v$ of $G(\mathbb{A})$ that is admissible relative to $M_0$, in the sense of Arthur's notes, Section 2. For $G = GL_n$ we take $K_v = GL_n(\mathcal{O}_v)$ at the finite places, $K_v = O(n)$ at the real places and $K_v = U(n)$ at the complex places. The admissibility gives the Iwasawa decomposition $G(\mathbb{A}) = P(\mathbb{A}) K$ for each standard $P$, and representatives in $K$ of the elements of $W_0$. For $GL_n$ the Iwasawa decomposition is Proposition 1.1.3 of Volume 7, and the permutation matrices are the representatives of $W_0 = S_n$.

We extend $H_P$ to $G(\mathbb{A})$ by
$$H_P(n m k) = H_P(m), \qquad n \in N_P(\mathbb{A}), \ m \in M_P(\mathbb{A}), \ k \in K.$$
This is well defined, because $|\chi(m)| = 1$ for $m \in M_P(\mathbb{A}) \cap K$. Then $H_P(p x) = H_P(p) + H_P(x)$ for $p \in P(\mathbb{A})$ and $x \in G(\mathbb{A})$. In particular $H_P(\gamma x) = H_P(x)$ for $\gamma \in P(F)$.

Let $\rho_P \in \mathfrak{a}_P^*$ be half the sum of the roots of $A_P$ in $N_P$, counted with the dimensions of the root spaces. Then the modular function of $P(\mathbb{A})$ is $\delta_P(p) = e^{2\rho_P(H_P(p))}$, and Haar measures can be normalized so that
$$\int_{G(\mathbb{A})} \phi(x) \, dx = \int_K \int_{A_P^\infty} \int_{M_P(\mathbb{A})^1} \int_{N_P(\mathbb{A})} \phi(n m a k) \, e^{-2\rho_P(H_P(a))} \, dn \, dm \, da \, dk.$$
Here $da$ is the measure on $A_P^\infty$ that corresponds to a fixed Haar measure on $\mathfrak{a}_P$. We normalize the measure on $N_P(\mathbb{A})$ so that $N_P(F) \backslash N_P(\mathbb{A})$ has volume one. For $PGL_2$ this is the formula $dx = |a|^{-1} \, du \, d^\times a \, dk$ of Chapter 3.

### Inclusions and projections

Let $P \subset Q$ be standard parabolic subgroups. Then $M_P \subset M_Q$, and restriction of characters gives an injection $X(M_Q)_F \to X(M_P)_F$. So $\mathfrak{a}_Q^* \subset \mathfrak{a}_P^*$, and dually there is a surjection $\mathfrak{a}_P \to \mathfrak{a}_Q$. Also $A_Q \subset A_P$, and restriction $X(A_P)_F \to X(A_Q)_F$ gives an injection $\mathfrak{a}_Q \to \mathfrak{a}_P$. The composition $\mathfrak{a}_Q \to \mathfrak{a}_P \to \mathfrak{a}_Q$ is the identity. Let $\mathfrak{a}_P^Q$ be the kernel of $\mathfrak{a}_P \to \mathfrak{a}_Q$. Then
$$\mathfrak{a}_P = \mathfrak{a}_P^Q \oplus \mathfrak{a}_Q, \qquad \mathfrak{a}_0 = \mathfrak{a}_0^P \oplus \mathfrak{a}_P^Q \oplus \mathfrak{a}_Q.$$
For $x \in G(\mathbb{A})$ the image of $H_0(x)$ under $\mathfrak{a}_0 \to \mathfrak{a}_P$ is $H_P(x)$. Indeed, if $x = n m k$ with $m \in M_P(\mathbb{A})$, and $m = n_0 m_0 k_0$ is an Iwasawa decomposition of $m$ in $M_P$, then $x = (n n_0) m_0 (k_0 k)$ with $n n_0 \in N_0(\mathbb{A})$, so $H_0(x) = H_0(m_0)$, and the characters of $M_P$ take the same absolute value on $m$ and on $m_0$.

Each root $\beta \in \Delta_0^Q$ is a character of $A_0$ that is trivial on $A_Q$, since $A_Q$ is central in $M_Q$. So $\beta$ vanishes on the image of $\mathfrak{a}_Q$ in $\mathfrak{a}_0$. Counting dimensions, $\mathfrak{a}_Q$ is exactly the common kernel of the roots $\beta \in \Delta_0^Q$ in $\mathfrak{a}_0$.

Each $\beta \in \Delta_0$ has a coroot $\beta^\vee \in \mathfrak{a}_0$, with $\beta(\beta^\vee) = 2$, and the simple reflection $s_\beta \in W_0$ acts on $\mathfrak{a}_0$ by $s_\beta H = H - \beta(H) \beta^\vee$. The space $\mathfrak{a}_0^Q$ is spanned by the coroots $\beta^\vee$ with $\beta \in \Delta_0^Q$. This is the case $G = M_Q$ of the statement that $\mathfrak{a}_0^G$ is spanned by the coroots of $G$; see Arthur's notes, Section 5.

### A Euclidean structure

We fix a positive definite inner product $(\cdot, \cdot)$ on $\mathfrak{a}_0$ that is invariant under $W_0$. One exists: average any inner product over the finite group $W_0$. We use it to identify $\mathfrak{a}_0$ with $\mathfrak{a}_0^*$. A linear form $\lambda$ corresponds to the vector $v_\lambda$ with $(v_\lambda, H) = \lambda(H)$.

**Proposition 4.1.2 (roots, coroots and orthogonality).** Let $P \subset Q$ be standard parabolic subgroups.

1. For each $\beta \in \Delta_0$, the vector $v_\beta$ is a positive multiple of $\beta^\vee$.
2. The three summands of $\mathfrak{a}_0 = \mathfrak{a}_0^P \oplus \mathfrak{a}_P^Q \oplus \mathfrak{a}_Q$ are mutually orthogonal. So the map $\mathfrak{a}_0 \to \mathfrak{a}_P$ is the orthogonal projection, and the restriction of a linear form to $\mathfrak{a}_P$ corresponds to the orthogonal projection of its vector.
3. If $\beta, \beta' \in \Delta_0$ and $\beta \ne \beta'$, then $(\beta^\vee, \beta'^\vee) \le 0$ and $(v_\beta, v_{\beta'}) \le 0$.

Lean: not stated yet

*Proof.* 1. The reflection $s_\beta$ is an orthogonal map. It fixes the hyperplane $\ker \beta$ pointwise and sends $\beta^\vee$ to $-\beta^\vee$. An orthogonal map that fixes a hyperplane pointwise preserves its orthogonal line, and it acts there by $\pm 1$. Since $s_\beta \ne 1$, it acts by $-1$, and the $-1$ eigenspace of $s_\beta$ is this line. So $\beta^\vee$ is orthogonal to $\ker \beta$, which means that $\beta^\vee$ is a multiple of $v_\beta$. The multiple is positive because $(v_\beta, \beta^\vee) = \beta(\beta^\vee) = 2$.

2. The space $\mathfrak{a}_Q$ is the common kernel of the $\beta \in \Delta_0^Q$, that is, the orthogonal complement of the vectors $v_\beta$ with $\beta \in \Delta_0^Q$. By part 1 these vectors span the same space as the coroots $\beta^\vee$ with $\beta \in \Delta_0^Q$, which is $\mathfrak{a}_0^Q$. So $\mathfrak{a}_Q$ is orthogonal to $\mathfrak{a}_0^Q = \mathfrak{a}_0^P \oplus \mathfrak{a}_P^Q$. The same argument for $P$ shows that $\mathfrak{a}_P = \mathfrak{a}_P^Q \oplus \mathfrak{a}_Q$ is orthogonal to $\mathfrak{a}_0^P$. Both claims together give the three orthogonalities.

3. Two distinct simple roots of a root system make an angle of at least $\pi/2$ (Bourbaki, *Groupes et algèbres de Lie*, Chapter VI, Section 1.5). This holds for the inner product $(\cdot, \cdot)$, because it is invariant under the Weyl group. The coroots are positive multiples of the roots by part 1. $\square$

From now on we view $\mathfrak{a}_P$ and $\mathfrak{a}_P^Q$ as subspaces of $\mathfrak{a}_0$. For $H \in \mathfrak{a}_0$ we write $H_P$ for its projection to $\mathfrak{a}_P$, and $H_P^Q$ for its projection to $\mathfrak{a}_P^Q$. We give each subspace the Lebesgue measure of the restricted inner product. Other normalizations of the measures change the formulas below by constants; Arthur's notes use the lattices of coroots in some places.

### Roots, coroots and weights of $P$ in $Q$

**Definition 4.1.3 (simple roots, coroots and weights).** Let $P \subset Q$ be standard parabolic subgroups.

1. $\Delta_P^Q$ is the set of the restrictions to $\mathfrak{a}_P^Q$ of the roots $\beta \in \Delta_0^Q \smallsetminus \Delta_0^P$. We write $\Delta_P = \Delta_P^G$.
2. For $\alpha \in \Delta_P^Q$, the restriction of $\beta$, the coroot $\alpha^\vee$ is the projection of $\beta^\vee$ to $\mathfrak{a}_P$. We write $(\Delta_P^Q)^\vee$ for the set of these coroots.
3. $\hat\Delta_P^Q = \{\varpi_\alpha : \alpha \in \Delta_P^Q\}$ is the basis of $(\mathfrak{a}_P^Q)^*$ dual to $(\Delta_P^Q)^\vee$, so $\varpi_\alpha(\alpha'^\vee) = \delta_{\alpha \alpha'}$. Its elements are the simple weights. We write $\hat\Delta_P = \hat\Delta_P^G$.

A linear form on $\mathfrak{a}_P^Q$ is extended to $\mathfrak{a}_0$ by composition with the projection $H \mapsto H_P^Q$.

These sets are well defined. The restriction map $\beta \mapsto \alpha$ is injective on $\Delta_0^Q \smallsetminus \Delta_0^P$, and its image is a basis of $(\mathfrak{a}_P^Q)^*$. Indeed, by Proposition 4.1.2 the restriction to $\mathfrak{a}_P$ corresponds to the orthogonal projection away from $\mathfrak{a}_0^P$, which is spanned by the $v_\beta$ with $\beta \in \Delta_0^P$. If $\sum c_\beta \pi(v_\beta) = 0$ for the roots $\beta \in \Delta_0^Q \smallsetminus \Delta_0^P$, then $\sum c_\beta v_\beta$ lies in the span of the $v_{\beta'}$ with $\beta' \in \Delta_0^P$. Since $\Delta_0$ is linearly independent, all $c_\beta$ vanish. The forms vanish on $\mathfrak{a}_Q$ and the number of them is $\dim \mathfrak{a}_P^Q$, so they form a basis of $(\mathfrak{a}_P^Q)^*$. The same argument with coroots shows that $(\Delta_P^Q)^\vee$ is a basis of $\mathfrak{a}_P^Q$. Note that $\beta^\vee \in \mathfrak{a}_0^Q$, and the projection of $\mathfrak{a}_0^Q$ to $\mathfrak{a}_P$ is $\mathfrak{a}_P^Q$.

By part 1 of Proposition 4.1.2, the vector of a root $\alpha \in \Delta_P^Q$ is a positive multiple of its coroot $\alpha^\vee$. So for every $H$, the numbers $\alpha(H)$ and $(\alpha^\vee, H)$ have the same sign. This simple remark is used all the time. The sets $\Delta_P^Q$ and $\hat\Delta_P^Q$ are the same as the corresponding sets of Arthur's notes, Section 5. When the root system $\Phi_0$ is not reduced, Arthur's coroot of $\alpha$ may differ from ours by a positive factor, which does not change any of the cones below.

The weights are easy to describe from the minimal parabolic. Let $\hat\Delta_0^Q = \{\varpi_\beta^Q : \beta \in \Delta_0^Q\}$ be the basis of $(\mathfrak{a}_0^Q)^*$ dual to the coroots $\beta^\vee$, $\beta \in \Delta_0^Q$. If $\beta \in \Delta_0^Q \smallsetminus \Delta_0^P$, then $\varpi_\beta^Q$ vanishes on the coroots of $\Delta_0^P$, so on $\mathfrak{a}_0^P$. If $\beta' \in \Delta_0^Q \smallsetminus \Delta_0^P$ restricts to $\alpha'$, then $\beta'^\vee - \alpha'^\vee \in \mathfrak{a}_0^P$, so $\varpi_\beta^Q(\alpha'^\vee) = \varpi_\beta^Q(\beta'^\vee) = \delta_{\beta\beta'}$. Hence the weight $\varpi_\alpha \in \hat\Delta_P^Q$ is the restriction of $\varpi_\beta^Q$ to $\mathfrak{a}_P^Q$, and $\varpi_\alpha(H) = \varpi_\beta^Q(H)$ for every $H \in \mathfrak{a}_0^Q$.

### The characteristic functions $\tau_P^Q$ and $\hat\tau_P^Q$

**Definition 4.1.4 (the functions $\tau_P^Q$ and $\hat\tau_P^Q$).** Let $P \subset Q$ be standard parabolic subgroups. For $H \in \mathfrak{a}_0$ put
$$\tau_P^Q(H) = \begin{cases} 1 & \text{if } \alpha(H) > 0 \text{ for all } \alpha \in \Delta_P^Q, \\ 0 & \text{otherwise}, \end{cases} \qquad \hat\tau_P^Q(H) = \begin{cases} 1 & \text{if } \varpi(H) > 0 \text{ for all } \varpi \in \hat\Delta_P^Q, \\ 0 & \text{otherwise}. \end{cases}$$
We write $\tau_P = \tau_P^G$ and $\hat\tau_P = \hat\tau_P^G$.

Both functions depend only on the projection $H_P^Q$. The function $\tau_P^Q$ is the characteristic function of the open chamber $(\mathfrak{a}_P^Q)^+$, the acute cone spanned by the weights $\varpi_\alpha^\vee$ dual to the roots. The function $\hat\tau_P^Q$ is the characteristic function of the obtuse cone spanned by the coroots $\alpha^\vee$. Indeed $H = \sum_\alpha \varpi_\alpha(H) \alpha^\vee$ for $H \in \mathfrak{a}_P^Q$, so $\hat\tau_P^Q(H) = 1$ exactly when all the coefficients of $H$ in the basis of coroots are positive. Since $\mathfrak{a}_P^P = 0$, the sets $\Delta_P^P$ and $\hat\Delta_P^P$ are empty, and $\tau_P^P = \hat\tau_P^P = 1$.

We will see in Section 4.2 that the acute cone lies inside the obtuse cone, that is $\tau_P^Q \le \hat\tau_P^Q$. In rank one the two cones coincide: if $\dim \mathfrak{a}_P^Q = 1$ then $\Delta_P^Q = \{\alpha\}$, $\varpi_\alpha$ is a positive multiple of $\alpha$, and $\tau_P^Q = \hat\tau_P^Q$.

### The general linear group

**Example 4.1.5 (the spaces of $GL_n$).** Let $G = GL_n$, let $P_0$ be the group of upper triangular matrices and $M_0$ the diagonal torus. Then $A_0 = M_0$, $X(M_0)_F = \mathbb{Z}^n$ with the coordinate characters $e_i$, and $\mathfrak{a}_0 = \mathbb{R}^n$. For $m = \mathrm{diag}(t_1, \ldots, t_n)$,
$$H_0(m) = (\log|t_1|, \ldots, \log|t_n|).$$
The simple roots are $\alpha_i = e_i - e_{i+1}$, $1 \le i < n$, and the coroots are $\alpha_i^\vee = e_i - e_{i+1}$ in $\mathbb{R}^n$. The Weyl group $S_n$ permutes the coordinates, so the standard inner product of $\mathbb{R}^n$ is invariant, and with it roots and coroots coincide. Distinct simple roots satisfy $(\alpha_i, \alpha_{i+1}) = -1$ and $(\alpha_i, \alpha_j) = 0$ for $|i - j| > 1$. The space $\mathfrak{a}_G$ is the line of constant vectors and $\mathfrak{a}_0^G$ is the hyperplane $H_1 + \dots + H_n = 0$. The simple weights are
$$\varpi_k(H) = H_1 + \dots + H_k - \frac{k}{n}(H_1 + \dots + H_n), \qquad 1 \le k < n.$$
Indeed $\varpi_k(\alpha_l^\vee) = 1$ if $l = k$ and $0$ otherwise, since $e_l - e_{l+1}$ has either both or none of its nonzero entries among the first $k$ coordinates unless $l = k$.

The standard parabolic subgroups correspond to the compositions $n = n_1 + \dots + n_r$, as in Example 3.5.7 of Volume 2. Let $k_j = n_1 + \dots + n_j$. Then $\Delta_0 \smallsetminus \Delta_0^P = \{\alpha_{k_1}, \ldots, \alpha_{k_{r-1}}\}$, and $M_P = GL_{n_1} \times \dots \times GL_{n_r}$. The group $A_P$ consists of the matrices $\mathrm{diag}(a_1 I_{n_1}, \ldots, a_r I_{n_r})$, and the embedding $\mathfrak{a}_P \subset \mathbb{R}^n$ identifies $\mathfrak{a}_P$ with the vectors that are constant on the blocks. For $m = \mathrm{diag}(m_1, \ldots, m_r)$ in $M_P(\mathbb{A})$, the vector $H_P(m)$ takes the value $n_j^{-1} \log|\det m_j|$ on the $j$th block. This is the orthogonal projection of $H_0$, as it must be. The root $\alpha_{k_j}$ restricts to the form $t_j - t_{j+1}$ on block constant vectors with values $t_1, \ldots, t_r$. Its coroot is the projection of $e_{k_j} - e_{k_j + 1}$, the vector with value $n_j^{-1}$ on block $j$, value $-n_{j+1}^{-1}$ on block $j + 1$, and $0$ elsewhere. The weights of $\hat\Delta_P$ are the $\varpi_{k_j}$. So $\hat\tau_P(H) = 1$ means that, at each break of the blocks, the sum of the first $k_j$ coordinates exceeds $k_j / n$ times the total.

**Example 4.1.6 (the group $GL_3$).** Let $G = GL_3$. There are four standard parabolic subgroups: $P_0$, the two maximal ones $P_{(2,1)}$ and $P_{(1,2)}$ with $\Delta_0^{P_{(2,1)}} = \{\alpha_1\}$ and $\Delta_0^{P_{(1,2)}} = \{\alpha_2\}$, and $G$. In $\mathfrak{a}_0^G = \{H_1 + H_2 + H_3 = 0\}$,
$$\alpha_1^\vee = (1, -1, 0), \quad \alpha_2^\vee = (0, 1, -1), \quad \varpi_1 = \tfrac13(2, -1, -1), \quad \varpi_2 = \tfrac13(1, 1, -2),$$
where we identify the weights with vectors. Then $(\alpha_1^\vee, \alpha_2^\vee) = -1$ and $(\varpi_1, \varpi_2) = \frac13$. It is convenient to use the coordinates $x = \varpi_1(H)$ and $y = \varpi_2(H)$, so that $H = x \alpha_1^\vee + y \alpha_2^\vee$. In these coordinates
$$\alpha_1(H) = 2x - y, \qquad \alpha_2(H) = 2y - x,$$
by the Cartan matrix of type $A_2$. So $\tau_0$ is the characteristic function of the sector $\{2x > y, \ 2y > x\}$, of angle $\pi/3$, and $\hat\tau_0$ is the characteristic function of the quadrant $\{x > 0, \ y > 0\}$, a sector of angle $2\pi/3$ in the Euclidean metric. The area element is $dH = \sqrt3 \, dx \, dy$, since the Gram determinant of $\alpha_1^\vee, \alpha_2^\vee$ is $2 \cdot 2 - 1 = 3$.

For $P = P_{(1,2)}$ the space $\mathfrak{a}_P$ is the set of vectors $(t, s, s)$, the space $\mathfrak{a}_P^G$ is the line spanned by $\varpi_1$, and $\Delta_P = \{\alpha\}$ with $\alpha(t, s, s) = t - s$. The coroot is $\alpha^\vee = (1, -\frac12, -\frac12)$, and $\varpi_1(\alpha^\vee) = 1$. On $\mathfrak{a}_0^G$ both $\tau_P(H)$ and $\hat\tau_P(H)$ are the characteristic function of $H_1 > 0$, since $\alpha(H_P) = H_1 - \frac12(H_2 + H_3) = \frac32 H_1$ there.

**Example 4.1.7 (the group $PGL_2$).** Let $G = PGL_2$ with the Borel subgroup $B$ of upper triangular matrices, as in Chapter 3. Then $\mathfrak{a}_0 = \mathfrak{a}_B$ is a line, $\mathfrak{a}_G = 0$, and $\Delta_B = \{\alpha\}$. The functions $\tau_B$ and $\hat\tau_B$ are equal, and in the coordinate $\alpha(H)$ they are the characteristic function of $(0, \infty)$. This is the function $\hat\tau$ of Chapter 3. The real number $H(x) = \log|a|$ of Chapter 3 corresponds to $\alpha(H_B(x))$ up to the normalization chosen there, and the real truncation parameter of Chapter 3 corresponds to $\alpha(T)$.
