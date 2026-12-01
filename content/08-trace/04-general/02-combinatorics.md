---
title: The combinatorial lemmas
nodes: []
sources: [AC89]
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## The combinatorial lemmas

The truncation of Arthur adds and subtracts constant terms along all standard parabolic subgroups, with signs $(-1)^{\dim \mathfrak{a}_P^G}$ and cut off by the functions $\hat\tau_P$. That the result behaves well rests on a few identities between the functions $\tau_P^Q$ and $\hat\tau_P^Q$. Langlands found the basic one. Arthur added the function $\sigma_1^2$, which splits a region of $\mathfrak{a}_0$ into pieces, and the function $\Gamma_Q(H, X)$, which describes how the cone $\hat\tau_P(H - X)$ moves with $X$. In this section we prove all of them. The proofs use only the geometry of a basis whose vectors make obtuse angles with each other. We follow the ideas of Arthur's notes, Sections 5, 8 and 9, but we give our own arguments.

### Obtuse and acute bases

Let $V$ be a finite dimensional real vector space with a positive definite inner product. A basis $\{e_i\}$ of $V$ is *obtuse* if $(e_i, e_j) \le 0$ for all $i \ne j$, and *acute* if $(e_i, e_j) \ge 0$ for all $i, j$. The *dual basis* $\{f_i\}$ of a basis $\{e_i\}$ is defined by $(f_i, e_j) = \delta_{ij}$. For every $v \in V$,
$$v = \sum_j (v, f_j) \, e_j = \sum_j (v, e_j) \, f_j.$$

**Lemma 4.2.1 (the dual of an obtuse basis is acute).** Let $\{e_i\}$ be an obtuse basis of $V$ with dual basis $\{f_i\}$. Then $(f_i, f_j) \ge 0$ for all $i, j$. So $f_i = \sum_j (f_i, f_j) e_j$ is a combination of the $e_j$ with nonnegative coefficients, and the coefficient of $e_i$ is $(f_i, f_i) > 0$.

Lean: not stated yet

*Proof.* Fix $i$ and put $c_j = (f_i, f_j)$, so that $f_i = \sum_j c_j e_j$. Let $J^- = \{j : c_j < 0\}$, and put $f^- = -\sum_{j \in J^-} c_j e_j$ and $f^+ = \sum_{j \notin J^-} c_j e_j$. Then $f_i = f^+ - f^-$. Since $c_i = |f_i|^2 > 0$, the index $i$ is not in $J^-$, so $(f_i, f^-) = -\sum_{j \in J^-} c_j \delta_{ij} = 0$. Hence
$$|f^-|^2 = (f^+, f^-) = \sum_{j \notin J^-, \, k \in J^-} c_j (-c_k) (e_j, e_k).$$
Each term has $c_j \ge 0$, $-c_k > 0$ and $(e_j, e_k) \le 0$, because $j \ne k$. So $|f^-|^2 \le 0$, that is $f^- = 0$. Since the $e_j$ are linearly independent, $J^-$ is empty. $\square$

The converse fails: the dual of an acute basis need not be obtuse. But we only need the direction of the lemma.

**Lemma 4.2.2 (projection of an obtuse basis).** Let $\{e_i\}_{i \in I}$ be an obtuse basis of $V$ with dual basis $\{f_i\}$. Let $S \subset I$, let $V_S$ be the span of the $e_i$ with $i \in S$, and let $\pi$ be the orthogonal projection of $V$ onto $V^S = V_S^\perp$.

1. For $i \notin S$, the projection of $e_i$ to $V_S$ is $\sum_{j \in S} c_{ij} e_j$ with all $c_{ij} \le 0$.
2. The vectors $\pi e_i$, $i \notin S$, form an obtuse basis of $V^S$, and its dual basis is $\{f_i\}_{i \notin S}$.
3. For $H \in V$ with $(e_j, H) > 0$ for all $j \in S$, and for $i \notin S$, we have $(\pi e_i, H) \ge (e_i, H)$.

Lean: not stated yet

*Proof.* 1. The vectors $e_j$, $j \in S$, form an obtuse basis of $V_S$. Let $\{g_j\}_{j \in S}$ be its dual basis in $V_S$, and let $G_S$ be the Gram matrix of the $e_j$, $j \in S$. The Gram matrix of the $g_j$ is $G_S^{-1}$, and by Lemma 4.2.1 its entries are nonnegative. The projection of $e_i$ to $V_S$ is $\sum_{j \in S} c_{ij} e_j$ where the vector $c_i = (c_{ij})$ solves $G_S c_i = b_i$, with $b_{ij} = (e_i, e_j)$. Since $i \notin S$, every $b_{ij} \le 0$. So $c_i = G_S^{-1} b_i$ has entries $\le 0$.

2. The vectors $f_i$ with $i \notin S$ are orthogonal to $e_j$ for $j \in S$, so they lie in $V^S$. There are $\dim V^S$ of them, and they are independent, so they form a basis of $V^S$. For $i, k \notin S$ the vector $e_k - \pi e_k$ lies in $V_S$, which is orthogonal to $f_i$. So $(f_i, \pi e_k) = (f_i, e_k) = \delta_{ik}$, and $\{\pi e_i\}$ is the dual basis of $\{f_i\}$ in $V^S$. For $i \ne k$ outside $S$,
$$(\pi e_i, \pi e_k) = (e_i, \pi e_k) = (e_i, e_k) - \sum_{j \in S} c_{kj} (e_i, e_j).$$
Here $(e_i, e_k) \le 0$, and each $c_{kj} (e_i, e_j)$ is a product of two numbers $\le 0$. So $(\pi e_i, \pi e_k) \le 0$.

3. By part 1, $(\pi e_i, H) = (e_i, H) - \sum_{j \in S} c_{ij} (e_j, H)$, and each $-c_{ij} (e_j, H)$ is $\ge 0$. $\square$

We apply these lemmas to the bases of Section 4.1. By Proposition 4.1.2, the coroots $\Delta_0^\vee$ form an obtuse basis of $\mathfrak{a}_0^G$. For $P \subset R$ the coroots $(\Delta_P^R)^\vee$ are the orthogonal projections of the coroots $\beta^\vee$, $\beta \in \Delta_0^R \smallsetminus \Delta_0^P$, to the complement of $\mathfrak{a}_0^P$ in $\mathfrak{a}_0^R$. By Lemma 4.2.2 they form an obtuse basis of $\mathfrak{a}_P^R$. Its dual basis consists of the vectors of the weights $\varpi_\alpha$, $\alpha \in \Delta_P^R$, and by Lemma 4.2.1 it is acute.

### The dictionary

Fix standard parabolic subgroups $P \subset R$. Put $V = \mathfrak{a}_P^R$, $\Delta = \Delta_P^R$, $e_\alpha = \alpha^\vee$, and let $f_\alpha$ be the vector of the weight $\varpi_\alpha \in \hat\Delta_P^R$, so that $\{f_\alpha\}$ is the dual basis of $\{e_\alpha\}$. For a standard $Q$ with $P \subset Q \subset R$ put
$$S_Q = \{\alpha \in \Delta : \alpha \text{ is the restriction of a root in } \Delta_0^Q\}.$$

**Lemma 4.2.3 (the dictionary).** The map $Q \mapsto S_Q$ is a bijection from the set of standard $Q$ with $P \subset Q \subset R$ onto the set of subsets of $\Delta$. We have $\dim \mathfrak{a}_P^Q = |S_Q|$ and $\dim \mathfrak{a}_Q^R = |\Delta \smallsetminus S_Q|$. For $H \in \mathfrak{a}_0$ with projection $H_V$ to $V$:

1. $\tau_P^Q(H) = 1$ if and only if $(e_\alpha, H_V) > 0$ for all $\alpha \in S_Q$;
2. $\hat\tau_Q^R(H) = 1$ if and only if $(f_\alpha, H_V) > 0$ for all $\alpha \in \Delta \smallsetminus S_Q$.

Lean: not stated yet

*Proof.* The standard $Q$ between $P$ and $R$ correspond to the sets $\Delta_0^Q$ between $\Delta_0^P$ and $\Delta_0^R$, and $\Delta_0^Q \smallsetminus \Delta_0^P$ corresponds to $S_Q$ by restriction. This gives the bijection and the dimension of $\mathfrak{a}_P^Q$. The dimension of $\mathfrak{a}_Q^R$ is $|\Delta_0^R \smallsetminus \Delta_0^Q|$.

1. Let $\beta \in \Delta_0^Q \smallsetminus \Delta_0^P$ restrict to $\alpha$. The functions $\tau_P^Q$ and the form $\alpha \in \Delta_P^Q$ are evaluated at $H_P^Q$. The value of $\alpha$ at $H$ is $\beta(H_P^Q)$. The root $\beta$ vanishes on $\mathfrak{a}_Q$, since $\beta \in \Delta_0^Q$, and $H_V = H_P^Q + H_Q^R$ with $H_Q^R \in \mathfrak{a}_Q$. So $\beta(H_P^Q) = \beta(H_V)$, and this is the value at $H_V$ of the form of $\Delta_P^R$ indexed by $\beta$. Its sign is the sign of $(e_\alpha, H_V)$ by Section 4.1.

2. Let $\beta \in \Delta_0^R \smallsetminus \Delta_0^Q$. By Section 4.1, the weight of $\hat\Delta_Q^R$ indexed by $\beta$ and the weight $\varpi_\alpha$ of $\hat\Delta_P^R$ indexed by $\beta$ are both restrictions of the same weight $\varpi_\beta^R \in \hat\Delta_0^R$. This weight vanishes on $\mathfrak{a}_0^Q$, which contains $\mathfrak{a}_P^Q$. So the value of the first weight at $H_Q^R$ is $\varpi_\beta^R(H_Q^R) = \varpi_\beta^R(H_P^Q + H_Q^R) = \varpi_\alpha(H_V) = (f_\alpha, H_V)$. $\square$

So all the identities between the functions $\tau_P^Q \hat\tau_Q^R$ for $P \subset Q \subset R$ reduce to identities about one obtuse basis $\{e_\alpha\}$ of a Euclidean space $V$, its dual basis $\{f_\alpha\}$, and subsets $S \subset \Delta$. In this form we prove them.

**Corollary 4.2.4 (the acute cone lies in the obtuse cone).** For $P \subset Q$ we have $\tau_P^Q \le \hat\tau_P^Q$.

Lean: not stated yet

*Proof.* Take $R = Q$ in the dictionary, so $V = \mathfrak{a}_P^Q$. If $(e_\alpha, H) > 0$ for all $\alpha$, then by Lemma 4.2.1, $(f_\alpha, H) = \sum_\beta (f_\alpha, f_\beta)(e_\beta, H) > 0$, since all terms are $\ge 0$ and the term $\beta = \alpha$ is $> 0$. $\square$

### The identities of Langlands

**Proposition 4.2.5 (Langlands' combinatorial lemma).** Let $P \subset R$ be standard parabolic subgroups. For every $H \in \mathfrak{a}_0$,
$$\sum_{P \subset Q \subset R} (-1)^{\dim \mathfrak{a}_Q^R} \, \tau_P^Q(H) \, \hat\tau_Q^R(H) = \delta_{PR}.$$

Lean: not stated yet

*Proof.* If $P = R$ the sum has one term, equal to $1$. Let $P \ne R$, so $\Delta$ is not empty, and use the dictionary. Put $A = \{\alpha \in \Delta : (e_\alpha, H_V) > 0\}$ and $B = \{\alpha \in \Delta : (f_\alpha, H_V) > 0\}$. The term of $Q$ is nonzero exactly when $S_Q \subset A$ and $\Delta \smallsetminus S_Q \subset B$, that is when $\Delta \smallsetminus B \subset S_Q \subset A$. So the sum is
$$\sum_{\Delta \smallsetminus B \subset S \subset A} (-1)^{|\Delta \smallsetminus S|}.$$
An alternating sum over all the sets between two fixed sets vanishes unless the two sets are equal. So the sum vanishes unless $A = \Delta \smallsetminus B$, that is unless $A$ and $B$ form a partition of $\Delta$. Assume this, and write $H = H_V$. Then
$$|H|^2 = \sum_{\alpha \in \Delta} (f_\alpha, H)(e_\alpha, H).$$
For $\alpha \in A$ we have $(e_\alpha, H) > 0$ and $(f_\alpha, H) \le 0$, since $\alpha \notin B$. For $\alpha \in B$ we have $(f_\alpha, H) > 0$ and $(e_\alpha, H) \le 0$. So every term is $\le 0$, and $H = 0$. But then $A$ and $B$ are both empty, and they cannot form a partition of the nonempty set $\Delta$. So the sum is $0$. $\square$

The proof did not use that the basis is obtuse. The next identity is the inverse of the first one in the incidence algebra of the partially ordered set of standard parabolic subgroups.

**Corollary 4.2.6 (the dual identity).** Let $P \subset R$ be standard parabolic subgroups. For every $H \in \mathfrak{a}_0$,
$$\sum_{P \subset Q \subset R} (-1)^{\dim \mathfrak{a}_P^Q} \, \hat\tau_P^Q(H) \, \tau_Q^R(H) = \delta_{PR}.$$

Lean: not stated yet

*Proof.* Fix $H$. Index rows and columns of square matrices by the standard parabolic subgroups, and put $X_{PQ} = \tau_P^Q(H)$ and $Y_{QR} = (-1)^{\dim \mathfrak{a}_Q^R} \hat\tau_Q^R(H)$ when $P \subset Q$, resp. $Q \subset R$, and $0$ otherwise. Order the parabolic subgroups so that $P \subset Q$ implies that $P$ comes first. Then $X$ and $Y$ are upper triangular with ones on the diagonal, and Proposition 4.2.5 says $X Y = 1$. So $Y X = 1$ as well. The entry $(P, R)$ of $Y X = 1$ reads
$$\sum_{P \subset Q \subset R} (-1)^{\dim \mathfrak{a}_P^Q} \hat\tau_P^Q(H) \tau_Q^R(H) = \delta_{PR}. \qquad \square$$

**Example 4.2.7 (Langlands' lemma for $GL_3$).** Take $G = GL_3$, $P = P_0$ and $R = G$, in the coordinates $x = \varpi_1(H)$, $y = \varpi_2(H)$ of Example 4.1.6. The four terms of Proposition 4.2.5 are
$$\hat\tau_0 - [\alpha_1 > 0][\varpi_2 > 0] - [\alpha_2 > 0][\varpi_1 > 0] + \tau_0 = 0,$$
where $[\alpha_1 > 0][\varpi_2 > 0] = \tau_0^{P_{(2,1)}} \hat\tau_{P_{(2,1)}}$ is the characteristic function of $R_1 = \{y < 2x, \ y > 0\}$, and $[\alpha_2 > 0][\varpi_1 > 0]$ is that of $R_2 = \{x < 2y, \ x > 0\}$. Both regions lie in the quadrant $\{x > 0, y > 0\}$ of $\hat\tau_0$. Every point of the quadrant lies in $R_1$ or in $R_2$, since $y \ge 2x$ and $x \ge 2y$ together force $x \le 0$. And $R_1 \cap R_2$ is the chamber of $\tau_0$. So $1_{R_1} + 1_{R_2} = 1_{R_1 \cup R_2} + 1_{R_1 \cap R_2} = \hat\tau_0 + \tau_0$, which is the identity. In words: the two half planes cut out by the two walls of the chamber cover the obtuse cone, and they overlap in the chamber.

### The function $\sigma_1^2$

For standard parabolic subgroups $P_1 \subset P_2$ we write $\tau_1^2 = \tau_{P_1}^{P_2}$, $\Delta_1^2 = \Delta_{P_1}^{P_2}$, $\hat\tau_2 = \hat\tau_{P_2}$, and so on.

**Definition 4.2.8 (the function $\sigma_1^2$).** For $P_1 \subset P_2$ and $H \in \mathfrak{a}_0$ put
$$\sigma_1^2(H) = \sum_{P_3 \supset P_2} (-1)^{\dim \mathfrak{a}_2^3} \, \tau_1^3(H) \, \hat\tau_3(H).$$

**Proposition 4.2.9 (Arthur's description of $\sigma_1^2$).** The function $\sigma_1^2$ is the characteristic function of the set of $H \in \mathfrak{a}_0$ such that

1. $\alpha(H) > 0$ for all $\alpha \in \Delta_1^2$,
2. $\alpha(H) \le 0$ for all $\alpha \in \Delta_1 \smallsetminus \Delta_1^2$,
3. $\varpi(H) > 0$ for all $\varpi \in \hat\Delta_2$.

In particular $\sigma_1^2$ takes the values $0$ and $1$, and $\sigma_1^1 = 0$ unless $P_1 = G$.

Lean: not stated yet

*Proof.* Apply the dictionary with $P = P_1$ and $R = G$. So $V = \mathfrak{a}_1^G$, $\Delta = \Delta_1$, and we replace $H$ by its projection to $V$. Let $S_2 = S_{P_2}$. Here condition 2 means $(e_\alpha, H) \le 0$ for $\alpha \notin S_2$, and condition 3 means $(f_\alpha, H) > 0$ for $\alpha \notin S_2$, by the dictionary for $\hat\tau_{P_2}$.

Put $A = \{\alpha : (e_\alpha, H) > 0\}$ and $B = \{\alpha : (f_\alpha, H) > 0\}$. The term of $P_3$ is nonzero when $S_3 \subset A$ and $\Delta \smallsetminus S_3 \subset B$, and $P_3 \supset P_2$ means $S_2 \subset S_3$. So
$$\sigma_1^2(H) = \sum_{S_2 \cup (\Delta \smallsetminus B) \subset S \subset A} (-1)^{|S \smallsetminus S_2|}.$$
This vanishes unless $A = S_2 \cup (\Delta \smallsetminus B)$, and then it equals $(-1)^{|A \smallsetminus S_2|}$.

If $H$ satisfies conditions 1 to 3, then $A = S_2$ and $\Delta \smallsetminus B \subset S_2$, so the sum is $1$. Conversely, assume $A = S_2 \cup (\Delta \smallsetminus B)$, and put $C = A \smallsetminus S_2$. We show that $C$ is empty. Then $A = S_2$ and $\Delta \smallsetminus B \subset S_2$, which are conditions 1 to 3, and the sum is $1$. This proves the proposition.

Assume $C \ne \emptyset$. By definition $C = (\Delta \smallsetminus B) \smallsetminus S_2$. So for $\alpha \in C$ we have $(e_\alpha, H) > 0$ and $(f_\alpha, H) \le 0$. Let $E = \Delta \smallsetminus (S_2 \cup C)$. For $\alpha \in E$ we have $\alpha \in B$ and $\alpha \notin A$, so $(f_\alpha, H) > 0$ and $(e_\alpha, H) \le 0$. Let $\pi$ be the orthogonal projection onto the orthogonal complement of the span of the $e_\alpha$, $\alpha \in S_2$, and put $H_2 = \pi H$. By Lemma 4.2.2 the vectors $\pi e_\alpha$, $\alpha \notin S_2$, form an obtuse basis of the complement, with dual basis $\{f_\alpha\}_{\alpha \notin S_2}$. So
$$H_2 = \sum_{\alpha \notin S_2} (f_\alpha, H_2) \, \pi e_\alpha = Y + Z, \qquad Y = \sum_{\alpha \in C} (f_\alpha, H) \, \pi e_\alpha, \quad Z = \sum_{\alpha \in E} (f_\alpha, H) \, \pi e_\alpha,$$
where we used $(f_\alpha, H_2) = (f_\alpha, H)$. Since $S_2 \subset A$, part 3 of Lemma 4.2.2 gives $(H_2, \pi e_\alpha) = (H, \pi e_\alpha) \ge (H, e_\alpha)$ for $\alpha \notin S_2$. Now
$$(H_2, Y) = \sum_{\alpha \in C} (f_\alpha, H)(H_2, \pi e_\alpha) \le 0,$$
since $(f_\alpha, H) \le 0$ and $(H_2, \pi e_\alpha) \ge (H, e_\alpha) > 0$ for $\alpha \in C$. On the other hand
$$(Z, Y) = \sum_{\alpha \in E, \, \beta \in C} (f_\alpha, H)(f_\beta, H)(\pi e_\alpha, \pi e_\beta) \ge 0,$$
since each term is a product of a positive number, a number $\le 0$ and a number $\le 0$. So $|Y|^2 = (H_2, Y) - (Z, Y) \le 0$, and $Y = 0$. Since the $\pi e_\alpha$ are independent, $(f_\alpha, H) = 0$ for $\alpha \in C$, and $H_2 = Z$. Take $\alpha \in C$. Then
$$0 < (H, e_\alpha) \le (H_2, \pi e_\alpha) = (Z, \pi e_\alpha) = \sum_{\beta \in E} (f_\beta, H)(\pi e_\beta, \pi e_\alpha) \le 0,$$
a contradiction. So $C = \emptyset$.

For the last claim take $P_2 = P_1$. Then conditions 2 and 3 say $(e_\alpha, H) \le 0$ and $(f_\alpha, H) > 0$ for all $\alpha \in \Delta$. So $|H|^2 = \sum (f_\alpha, H)(e_\alpha, H) \le 0$, hence $H = 0$, which contradicts $(f_\alpha, H) > 0$ unless $\Delta$ is empty. $\square$

**Corollary 4.2.10 (splitting a cone).** Let $P_1 \subset Q$. Then
$$\tau_1^Q(H) \, \hat\tau_Q(H) = \sum_{P_2 \supset Q} \sigma_1^2(H).$$

Lean: not stated yet

*Proof.* Insert the definition of $\sigma_1^2$ and exchange the sums:
$$\sum_{P_2 \supset Q} \sigma_1^2 = \sum_{P_3 \supset Q} \tau_1^3 \hat\tau_3 \sum_{Q \subset P_2 \subset P_3} (-1)^{\dim \mathfrak{a}_2^3}.$$
The inner sum is an alternating sum over the subsets of $\Delta_Q^3$, so it is $1$ if $P_3 = Q$ and $0$ otherwise. $\square$

For $PGL_2$ there are two standard parabolic subgroups. The function $\sigma_B^G$ is $\tau_B \hat\tau_G = \tau_B$, the characteristic function of the cusp $\alpha(H) > 0$, and $\sigma_B^B = 0$. For $GL_3$ and $P_1 = P_0$, the four sets $\sigma_0^2 = 1$ split $\hat\tau_0$: the chamber $\sigma_0^G$, the two regions $\sigma_0^{P_{(2,1)}} = \{\alpha_1 > 0, \alpha_2 \le 0, \varpi_2 > 0\}$ and $\sigma_0^{P_{(1,2)}}$, and the empty set $\sigma_0^{P_0}$. This is Corollary 4.2.10 for $Q = P_0$.

### The function $\Gamma_Q$

When the truncation parameter $T$ moves to $T + X$, the cone $\hat\tau_P(H - T)$ moves. The function $\Gamma_Q$ measures the difference.

**Definition 4.2.11 (Arthur's function $\Gamma_Q$).** For a standard parabolic subgroup $Q$ and $H, X \in \mathfrak{a}_0$ put
$$\Gamma_Q(H, X) = \sum_{R \supset Q} (-1)^{\dim \mathfrak{a}_Q^R} \, \tau_Q^R(H) \, \hat\tau_R(H - X).$$

It depends only on the projections of $H$ and $X$ to $\mathfrak{a}_Q^G$. For $Q = G$ it is the constant $1$.

**Lemma 4.2.12 (moving the cone).** For every standard $P$ and all $H, X \in \mathfrak{a}_0$,
$$\hat\tau_P(H - X) = \sum_{Q \supset P} \hat\tau_P^Q(H) \, \Gamma_Q(H, X).$$

Lean: not stated yet

*Proof.* Insert the definition of $\Gamma_Q$ and exchange the sums. The right side becomes
$$\sum_{R \supset P} \hat\tau_R(H - X) \sum_{P \subset Q \subset R} (-1)^{\dim \mathfrak{a}_Q^R} \hat\tau_P^Q(H) \tau_Q^R(H).$$
Since $(-1)^{\dim \mathfrak{a}_Q^R} = (-1)^{\dim \mathfrak{a}_P^R} (-1)^{\dim \mathfrak{a}_P^Q}$, the inner sum is $(-1)^{\dim \mathfrak{a}_P^R} \delta_{PR}$ by Corollary 4.2.6. Only $R = P$ remains. $\square$

**Lemma 4.2.13 (support of $\Gamma_Q$).** Let $H, X \in \mathfrak{a}_Q^G$. If $\Gamma_Q(H, X) \ne 0$, then $|H|^2 \le (H, X)$, so $|H| \le |X|$. In particular $H \mapsto \Gamma_Q(H, X)$ has compact support, and the support is bounded uniformly for $X$ in a compact set.

Lean: not stated yet

*Proof.* Apply the dictionary with $P = Q$ and $R = G$, so $V = \mathfrak{a}_Q^G$ and $\Delta = \Delta_Q$. The term of $R$ is nonzero when $(e_\alpha, H) > 0$ for $\alpha \in S_R$ and $(f_\alpha, H - X) > 0$ for $\alpha \notin S_R$. Put $A = \{\alpha : (e_\alpha, H) > 0\}$ and $B = \{\alpha : (f_\alpha, H - X) > 0\}$. As in the proof of Proposition 4.2.5,
$$\Gamma_Q(H, X) = \sum_{\Delta \smallsetminus B \subset S \subset A} (-1)^{|S|},$$
which vanishes unless $A$ and $B$ form a partition of $\Delta$, and then equals $(-1)^{|A|}$. In that case
$$(H, H - X) = \sum_\alpha (f_\alpha, H - X)(e_\alpha, H),$$
and each term is $\le 0$: for $\alpha \in A$ the first factor is $\le 0$ and the second $> 0$, and for $\alpha \in B$ the first factor is $> 0$ and the second $\le 0$. So $|H|^2 \le (H, X) \le |H| |X|$. $\square$

**Proposition 4.2.14 ($\Gamma_Q$ for $X$ in the closed chamber).** Let $X \in \mathfrak{a}_0$ with $\alpha(X) \ge 0$ for all $\alpha \in \Delta_Q$. Then $(-1)^{\dim \mathfrak{a}_Q^G} \Gamma_Q(\cdot, X)$ is the characteristic function of the set
$$\{H \in \mathfrak{a}_Q^G : \alpha(H) > 0 \text{ for all } \alpha \in \Delta_Q, \ \varpi(H - X) \le 0 \text{ for all } \varpi \in \hat\Delta_Q\}.$$

Lean: not stated yet

*Proof.* Keep the notation of the last proof, and assume $\Gamma_Q(H, X) \ne 0$, so that $A$ and $B$ form a partition of $\Delta$. We show that $B$ is empty. Then $A = \Delta$ and $\Gamma_Q(H, X) = (-1)^{|\Delta|}$, and $H$ lies in the set of the proposition. Conversely, for $H$ in that set $A = \Delta$ and $B = \emptyset$, so $\Gamma_Q(H, X) = (-1)^{|\Delta|}$.

Assume $B \ne \emptyset$ and put $H' = H - X$. For $\alpha \in B$ we have $(f_\alpha, H') > 0$, and $(e_\alpha, H') = (e_\alpha, H) - (e_\alpha, X) \le 0$, since $\alpha \notin A$ and $(e_\alpha, X) \ge 0$. For $\alpha \in A$ we have $(f_\alpha, H') \le 0$. Write $H' = W + Z$ with
$$W = \sum_{\alpha \in A} (f_\alpha, H') e_\alpha, \qquad Z = \sum_{\alpha \in B} (f_\alpha, H') e_\alpha.$$
Then $(H', Z) = \sum_{\alpha \in B} (f_\alpha, H')(e_\alpha, H') \le 0$. But
$$(H', Z) = |Z|^2 + (W, Z) = |Z|^2 + \sum_{\alpha \in A, \, \beta \in B} (f_\alpha, H')(f_\beta, H')(e_\alpha, e_\beta) \ge |Z|^2,$$
since each term of the last sum is a product of a number $\le 0$, a positive number and a number $\le 0$. Since $B \ne \emptyset$ and the $e_\beta$ are independent, $Z \ne 0$. So $0 < |Z|^2 \le (H', Z) \le 0$, a contradiction. $\square$

So for $X$ in the closed positive chamber, $(-1)^{\dim \mathfrak{a}_Q^G}\Gamma_Q(\cdot, X)$ is the characteristic function of a convex polytope: the part of the open chamber of $\mathfrak{a}_Q^G$ below $X$ in the order defined by the weights.

**Theorem 4.2.15 (the integral of $\Gamma_Q$ is a polynomial).** The function
$$p_Q(X) = \int_{\mathfrak{a}_Q^G} \Gamma_Q(H, X) \, dH$$
is a homogeneous polynomial of degree $\dim \mathfrak{a}_Q^G$ in $X \in \mathfrak{a}_0$. For $X$ in the closed positive chamber of $\mathfrak{a}_Q^G$, $(-1)^{\dim \mathfrak{a}_Q^G} p_Q(X)$ is the volume of the polytope of Proposition 4.2.14.

Lean: not stated yet

*Proof.* The integral converges by Lemma 4.2.13. The second claim follows from Proposition 4.2.14. For the first, use the dictionary with $V = \mathfrak{a}_Q^G$, $\Delta = \Delta_Q$, $n = |\Delta| = \dim V$, and replace $X$ by its projection to $V$. A standard $R \supset Q$ corresponds to $S = S_R \subset \Delta$. Let $V_S$ be the span of the $e_\alpha$, $\alpha \in S$, and $V^S$ its orthogonal complement, which is the span of the $f_\alpha$, $\alpha \notin S$. Write $H = H_1 + H_2$ and $X = X_1 + X_2$ along $V = V_S \oplus V^S$. For $\alpha \in S$, $e_\alpha$ is orthogonal to $V^S$, and for $\alpha \notin S$, $f_\alpha$ is orthogonal to $V_S$. So the term of $R$ in $\Gamma_Q(H, X)$ is the product of the characteristic function of the cone
$$C_S = \{H_1 \in V_S : (e_\alpha, H_1) > 0 \text{ for } \alpha \in S\}$$
and the characteristic function of the translate $X_2 + D_S$ of the cone
$$D_S = \{H_2 \in V^S : (f_\alpha, H_2) > 0 \text{ for } \alpha \notin S\}.$$
Let $\{g_\alpha\}_{\alpha \in S}$ be the dual basis of $\{e_\alpha\}_{\alpha \in S}$ in $V_S$. Then $C_S$ is the set of $\sum_{\alpha \in S} t_\alpha g_\alpha$ with all $t_\alpha > 0$. By Lemma 4.2.2, $D_S$ is the set of $\sum_{\alpha \notin S} t_\alpha \pi e_\alpha$ with all $t_\alpha > 0$, where $\pi$ is the projection to $V^S$.

For $\lambda \in V$ consider the Laplace transform
$$L(\lambda) = \int_V e^{(\lambda, H)} \Gamma_Q(H, X) \, dH.$$
Since $\Gamma_Q(\cdot, X)$ is bounded with compact support, $L$ is an entire function of $\lambda$, and $L(0) = p_Q(X)$. Let $\Lambda$ be the open cone of the $\lambda$ with $(\lambda, e_\beta) < 0$ for all $\beta \in \Delta$. For $\lambda \in \Lambda$ we claim that $(\lambda, g_\alpha) < 0$ for $\alpha \in S$ and $(\lambda, \pi e_\alpha) < 0$ for $\alpha \notin S$. The first holds because $g_\alpha = \sum_{\beta \in S} (g_\alpha, g_\beta) e_\beta$ with nonnegative coefficients and $(g_\alpha, g_\alpha) > 0$, by Lemma 4.2.1 applied in $V_S$. The second holds because $\pi e_\alpha = e_\alpha - \sum_{\beta \in S} c_{\alpha\beta} e_\beta$ with $c_{\alpha\beta} \le 0$, by Lemma 4.2.2. So for $\lambda \in \Lambda$ each term of $\Gamma_Q$ has a convergent Laplace transform, and
$$L(\lambda) = \sum_{S \subset \Delta} (-1)^{|S|} e^{(\lambda, X_S)} \varphi_S(\lambda), \qquad \varphi_S(\lambda) = \frac{c_S}{\prod_{\alpha \in S} (-(\lambda, g_\alpha)) \prod_{\alpha \notin S} (-(\lambda, \pi e_\alpha))}.$$
Here $X_S = X_2$ is the projection of $X$ to $V^S$, and $c_S > 0$ is the product of the covolumes of the lattices spanned by the $g_\alpha$ in $V_S$ and by the $\pi e_\alpha$ in $V^S$. Each $\varphi_S$ is homogeneous of degree $-n$.

Fix $\mu \in \Lambda$ and let $t > 0$. Then
$$L(t\mu) = \sum_S (-1)^{|S|} t^{-n} \varphi_S(\mu) e^{t (\mu, X_S)} = \sum_{k \ge 0} \frac{t^{k - n}}{k!} \sum_S (-1)^{|S|} \varphi_S(\mu) (\mu, X_S)^k.$$
The left side tends to $L(0)$ as $t \to 0$. So the coefficients of $t^{k-n}$ with $k < n$ vanish, and
$$p_Q(X) = L(0) = \frac{1}{n!} \sum_{S \subset \Delta} (-1)^{|S|} \varphi_S(\mu) (\mu, X_S)^n.$$
Each $(\mu, X_S)^n$ is a homogeneous polynomial of degree $n$ in $X$. $\square$

The formula of the proof expresses $p_Q$ through any $\mu$ in the cone $\Lambda$. The result is independent of $\mu$, although the individual terms are not. Arthur's notes, Section 9, prove the polynomiality of $p_Q$ by a similar Fourier transform argument.

**Example 4.2.16 ($\Gamma$ in rank one).** Let $\dim \mathfrak{a}_Q^G = 1$, as for $Q = B$ in $PGL_2$. In the coordinate $h = \alpha(H)$ and $x = \alpha(X)$,
$$\Gamma_Q(H, X) = \hat\tau_Q(H - X) - \tau_Q(H) = [h > x] - [h > 0].$$
For $x > 0$ this is $-1$ on $(0, x]$ and $0$ elsewhere, as Proposition 4.2.14 predicts. For $x < 0$ it is $+1$ on $(x, 0]$. In both cases $p_Q(X) = -c x$, where $c > 0$ is the length of the interval $0 \le \alpha(H) \le 1$ in $\mathfrak{a}_Q^G$. This is a polynomial of degree one. In Chapter 3 this is the computation behind the linear term $T \sum_\alpha f_B(\alpha)$ of Theorem 3.4.7.

**Example 4.2.17 ($\Gamma$ for $GL_3$).** Let $G = GL_3$ and $Q = P_0$, with the coordinates of Example 4.1.6. Let $X$ lie in the closed chamber, and put $X_1 = \varpi_1(X)$ and $X_2 = \varpi_2(X)$, so that $2X_1 \ge X_2$ and $2X_2 \ge X_1$. By Proposition 4.2.14, $\Gamma_{P_0}(H, X)$ is the characteristic function of
$$\{(x, y) : 2x > y, \ 2y > x, \ x \le X_1, \ y \le X_2\}.$$
This is the quadrilateral with vertices $(0, 0)$, $(X_1, \frac12 X_1)$, $(X_1, X_2)$ and $(\frac12 X_2, X_2)$. The shoelace formula gives the area $X_1 X_2 - \frac14 (X_1^2 + X_2^2)$ in the coordinates $(x, y)$. So
$$p_{P_0}(X) = \sqrt3 \left( X_1 X_2 - \tfrac14 X_1^2 - \tfrac14 X_2^2 \right),$$
a quadratic form in $X$, as Theorem 4.2.15 says. For the maximal parabolic subgroups, $\mathfrak{a}_Q^G$ is a line and $p_Q(X) = -|X_Q^G|$ for $X$ in the closed chamber, where $X_Q^G$ is the projection of $X$ to $\mathfrak{a}_Q^G$, by Example 4.2.16.
