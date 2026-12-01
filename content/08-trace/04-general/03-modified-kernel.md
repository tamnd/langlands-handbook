---
title: The modified kernel
nodes: []
sources: [AC89]
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## The modified kernel

Let $f \in C_c^\infty(G(\mathbb{A})^1)$. The operator $R(f)$ of right convolution on $L^2(G(F) \backslash G(\mathbb{A})^1)$ has the kernel
$$K(x, y) = \sum_{\gamma \in G(F)} f(x^{-1} \gamma y).$$
When $G(F) \backslash G(\mathbb{A})^1$ is compact, the trace formula is the equality of two expressions for $\int K(x, x) \, dx$, as in Chapter 1. When the quotient is not compact, $K(x, x)$ is not integrable, because of the continuous spectrum and, on the geometric side, because of the classes that meet proper parabolic subgroups. Arthur's remedy is to modify $K(x, x)$ in each cusp by the constant terms along all standard parabolic subgroups. In this section we define the modified kernel $k^T(x)$, we state the partition of $G(F) \backslash G(\mathbb{A})^1$ from reduction theory, and we use the combinatorics of Section 4.2 to rewrite $k^T(x)$ in the form that Arthur uses to prove that it is integrable.

### The kernels $K_P$

**Definition 4.3.1 (the kernel along $P$).** For a standard parabolic subgroup $P$ and $x, y \in G(\mathbb{A})$ put
$$K_P(x, y) = \sum_{\gamma \in M_P(F)} \int_{N_P(\mathbb{A})} f(x^{-1} \gamma n y) \, dn.$$

For $P = G$ this is $K(x, y)$. The sum is finite for $x$ and $y$ in a compact set, because $f$ has compact support and $M_P(F)$ is discrete in $M_P(\mathbb{A})$.

**Lemma 4.3.2 (properties of $K_P$).** Let $P$ be a standard parabolic subgroup.

1. $K_P(\pi x, \pi y) = K_P(x, y)$ for $\pi \in P(F)$, and $K_P(u x, u y) = K_P(x, y)$ for $u \in N_P(\mathbb{A})$.
2. $K_P(x, y) = \int_{N_P(F) \backslash N_P(\mathbb{A})} \sum_{\gamma \in P(F)} f(x^{-1} \gamma n y) \, dn$.
3. Let $\phi$ be a smooth function on $G(F) \backslash G(\mathbb{A})^1$ of moderate growth, and let $\phi_P(x) = \int_{N_P(F) \backslash N_P(\mathbb{A})} \phi(n x) \, dn$ be its constant term along $P$. Then
$$(R(f)\phi)_P(x) = \int_{N_P(\mathbb{A}) M_P(F) \backslash G(\mathbb{A})^1} K_P(x, y) \, \phi_P(y) \, dy.$$

Lean: not stated yet

*Proof.* 1. Write $\pi = \mu \nu$ with $\mu \in M_P(F)$ and $\nu \in N_P(F)$. Then $\pi^{-1} \gamma n \pi = \nu^{-1} (\mu^{-1} \gamma \mu)(\mu^{-1} n \mu) \nu$. The map $\gamma \mapsto \mu^{-1} \gamma \mu$ permutes $M_P(F)$. The map $n \mapsto \mu^{-1} n \mu$ preserves the measure on $N_P(\mathbb{A})$, since $\delta_P(\mu) = 1$ by the product formula. Finally $\nu^{-1} \gamma' n' \nu = \gamma' (\gamma'^{-1} \nu^{-1} \gamma') n' \nu$, and $n' \mapsto (\gamma'^{-1} \nu^{-1} \gamma') n' \nu$ preserves the measure, since $N_P(\mathbb{A})$ is unimodular. The second claim is the same computation with $\nu$ replaced by $u \in N_P(\mathbb{A})$.

2. Write $\gamma \in P(F)$ as $\mu \nu$ with $\mu \in M_P(F)$, $\nu \in N_P(F)$, and fold the sum over $\nu$ into the integral over $N_P(F) \backslash N_P(\mathbb{A})$. The volume of $N_P(F) \backslash N_P(\mathbb{A})$ is one.

3. Right convolution commutes with the left integral that defines the constant term, so $(R(f)\phi)_P(x) = \int_{G(\mathbb{A})^1} f(x^{-1} y) \phi_P(y) \, dy$. The function $\phi_P$ is left invariant under $N_P(\mathbb{A}) M_P(F)$. Unfold the integral over $G(\mathbb{A})^1$ as an integral over $N_P(\mathbb{A}) M_P(F) \backslash G(\mathbb{A})^1$ of a sum over $\mu \in M_P(F)$ and an integral over $n \in N_P(\mathbb{A})$. The inner expression is $\sum_\mu \int f(x^{-1} n \mu y) \, dn$. The change of variables $n \mapsto \mu n \mu^{-1}$ turns it into $K_P(x, y)$. $\square$

So $K_P$ is the kernel of the operator $R(f)$ on functions that are invariant on the left under $N_P(\mathbb{A}) M_P(F)$. It is the kernel that governs the constant terms along $P$.

### The modified kernel

**Definition 4.3.3 (the modified kernel).** For $T \in \mathfrak{a}_0$ and $x \in G(\mathbb{A})^1$ put
$$k^T(x) = \sum_{P \supset P_0} (-1)^{\dim \mathfrak{a}_P^G} \sum_{\delta \in P(F) \backslash G(F)} K_P(\delta x, \delta x) \, \hat\tau_P(H_P(\delta x) - T).$$

The term of $\delta$ is well defined on $P(F) \backslash G(F)$ by part 1 of Lemma 4.3.2 and because $H_P(\pi y) = H_P(y)$ for $\pi \in P(F)$. For fixed $x$ only finitely many $\delta$ give a nonzero term. This is a consequence of reduction theory; see Arthur's notes, Section 5. The function $k^T$ is left invariant under $G(F)$, since $G(F)$ permutes the cosets $P(F) \backslash G(F)$. The term of $P = G$ is $K(x, x)$. The other terms subtract, in each cusp, the constant terms of the kernel along the parabolic subgroups attached to that cusp.

**Example 4.3.4 ($PGL_2$).** For $G = PGL_2$ the standard parabolic subgroups are $B$ and $G$, so
$$k^T(x) = K(x, x) - \sum_{\delta \in B(F) \backslash G(F)} K_B(\delta x, \delta x) \, \hat\tau(H(\delta x) - T).$$
In the coordinate $\alpha$ of Example 4.1.7 this is the modified kernel of Definition 3.3.4 of Chapter 3, summed over the classes.

**Example 4.3.5 ($GL_3$).** For $G = GL_3$,
$$k^T(x) = K(x, x) - \sum_{\delta} K_{P_{(2,1)}}(\delta x, \delta x) \hat\tau_{P_{(2,1)}}(\cdot) - \sum_{\delta} K_{P_{(1,2)}}(\delta x, \delta x) \hat\tau_{P_{(1,2)}}(\cdot) + \sum_{\delta} K_{P_0}(\delta x, \delta x) \hat\tau_0(\cdot),$$
where each $\delta$ runs over the cosets of the corresponding parabolic subgroup and the argument of $\hat\tau_P$ is $H_P(\delta x) - T$. Think of a point $x$ deep in the corner of the cusp where both $\alpha_1(H_0(x))$ and $\alpha_2(H_0(x))$ are large. There the two middle terms each subtract a constant term along a maximal parabolic subgroup, and the last term adds back the constant term along the Borel subgroup, which was subtracted twice. This is inclusion and exclusion. The cones in the definition are the obtuse cones $\hat\tau_P$, not the chambers $\tau_P$, and Proposition 4.2.5 is what makes the inclusion and exclusion exact.

### Reduction theory and the partition

Arthur's analysis of $k^T$ uses a partition of $G(\mathbb{A})$ into pieces attached to the parabolic subgroups. We state it with a reference. It is a form of the reduction theory of Borel and Harish-Chandra; for $GL_n$ the underlying Siegel sets are those of Volume 7, Theorem 1.1.7.

**Definition 4.3.6 (the function $F^P(x, T)$).** For a standard parabolic subgroup $P$, $T \in \mathfrak{a}_0$ and $x \in G(\mathbb{A})$, let $F^P(x, T)$ be the characteristic function of the set of $x$ such that
$$\varpi(H_0(\delta x) - T) \le 0 \quad \text{for all } \delta \in P_0(F) \backslash P(F) \text{ and all } \varpi \in \hat\Delta_0^P.$$

The function $F^P(\cdot, T)$ is left invariant under $A_P^\infty N_P(\mathbb{A}) M_P(F)$, and for $T$ suitably regular it is the characteristic function of a set that is compact modulo this group. In particular $F^G(\cdot, T)$ is the characteristic function of a compact subset of $G(F) \backslash G(\mathbb{A})^1$. "Suitably regular" means that $\beta(T)$ is larger than a certain constant for every $\beta \in \Delta_0$. For the facts of reduction theory the constant depends only on $G$ and $K$. For the analytic results below we allow it to depend also on the support of $f$, as in Theorem 3.5.2 of Chapter 3. These facts are in Arthur's notes, Section 6.

**Proposition 4.3.7 (Arthur's partition).** Let $T$ be suitably regular and let $P$ be a standard parabolic subgroup. Then for every $x \in G(\mathbb{A})$,
$$\sum_{P_1 \subset P} \ \sum_{\delta \in P_1(F) \backslash P(F)} F^{P_1}(\delta x, T) \, \tau_1^P(H_1(\delta x) - T) = 1.$$

Lean: not stated yet

This is a lemma of Arthur, in *A trace formula for reductive groups I*, Duke Mathematical Journal 45 (1978), and in Arthur's notes, Section 6. We do not prove it. In words: every point of $P(F) \backslash G(\mathbb{A})$ lies in exactly one region. The region of $P_1$ consists of the points that are high in the cusp of $P_1$ inside $P$, that is with $\tau_1^P(H_1(\delta x) - T) = 1$, and that are in a compact part of $M_{P_1}$, that is with $F^{P_1}(\delta x, T) = 1$.

For $G = PGL_2$ and $P = G$ the proposition reads
$$F^G(x, T) + \sum_{\delta \in B(F) \backslash G(F)} \hat\tau(H(\delta x) - T) = 1,$$
since $F^B = 1$. This is Lemma 3.3.1 of Chapter 3. There we proved it directly: at most one coset $B(F)\delta$ has $H(\delta x) > T$. The general proof follows the same idea, one parabolic subgroup at a time.

The terms of the partition are $0$ or $1$ and their sum is $1$. So for fixed $x$ exactly one pair $(P_1, \delta)$ gives a nonzero term. This makes all the rearrangements below finite.

### Arthur's form of the modified kernel

For $P_1 \subset P_2$ put
$$k_{P_1, P_2}(x) = \sum_{P_1 \subset P \subset P_2} (-1)^{\dim \mathfrak{a}_P^G} K_P(x, x).$$

**Theorem 4.3.8 (Arthur's decomposition of $k^T$).** Let $T$ be suitably regular. Then for $x \in G(\mathbb{A})^1$,
$$k^T(x) = \sum_{P_1 \subset P_2} \ \sum_{\delta \in P_1(F) \backslash G(F)} F^{P_1}(\delta x, T) \, \sigma_1^2(H_1(\delta x) - T) \, k_{P_1, P_2}(\delta x).$$

Lean: not stated yet

*Proof.* Fix $P$ and $\delta \in P(F) \backslash G(F)$. Apply Proposition 4.3.7 at the point $\delta x$, and insert the result in the term of $(P, \delta)$ of $k^T(x)$. The pairs $(\xi, \delta)$ with $\xi \in P_1(F) \backslash P(F)$ and $\delta \in P(F) \backslash G(F)$ give the cosets $\xi\delta \in P_1(F) \backslash G(F)$, each once. Also $K_P(\xi \delta x, \xi \delta x) = K_P(\delta x, \delta x)$ by Lemma 4.3.2, and
$$\hat\tau_P(H_P(\delta x) - T) = \hat\tau_P(H_P(\xi\delta x) - T) = \hat\tau_P(H_1(\xi \delta x) - T),$$
because $\hat\tau_P$ only depends on the projection to $\mathfrak{a}_P$ and the projection of $H_1$ to $\mathfrak{a}_P$ is $H_P$. So
$$k^T(x) = \sum_{P_1 \subset P} (-1)^{\dim \mathfrak{a}_P^G} \sum_{\delta \in P_1(F) \backslash G(F)} F^{P_1}(\delta x, T) \, \tau_1^P(H_1(\delta x) - T) \, \hat\tau_P(H_1(\delta x) - T) \, K_P(\delta x, \delta x).$$
All the sums are finite for fixed $x$. By Corollary 4.2.10, $\tau_1^P \hat\tau_P = \sum_{P_2 \supset P} \sigma_1^2$. Insert this and collect the terms with fixed $P_1 \subset P_2$. The sum over $P$ with $P_1 \subset P \subset P_2$ gives $k_{P_1, P_2}(\delta x)$. $\square$

The terms with $P_1 = P_2$ are simple. By Proposition 4.2.9, $\sigma_1^1 = 0$ unless $P_1 = G$, and $\sigma_G^G = 1$. So these terms reduce to the single term $F^G(x, T) K(x, x)$. Its integral over $G(F) \backslash G(\mathbb{A})^1$ converges, since $F^G(\cdot, T)$ has compact support there. All the other terms have $P_1 \subsetneq P_2$. In them $\delta x$ is high in the cusp of $P_1$, in the region $\sigma_1^2$, and the kernel is the alternating sum $k_{P_1, P_2}$. The heart of Arthur's proof is that this alternating sum is small there. For each $P$ between $P_1$ and $P_2$, Arthur applies the Poisson summation formula to the sum over the rational points of the Lie algebra of $N_P$ that is hidden in $K_P$. The alternating sum over $P$ then cancels the main terms, and what remains is controlled by the positivity conditions 1 to 3 of Proposition 4.2.9. These conditions say that $H_1(\delta x) - T$ is large in the directions of $\Delta_1^2$ while it is bounded in the other directions. The decay of the remaining terms in the directions of $\Delta_1^2$ beats the growth of the volume of the region.

For $PGL_2$ the decomposition has two terms:
$$k^T(x) = F^G(x, T) K(x, x) + \sum_{\delta \in B(F) \backslash G(F)} \hat\tau(H(\delta x) - T) \big( K(\delta x, \delta x) - K_B(\delta x, \delta x) \big).$$
Indeed $k_{B, G} = K - K_B$, $\sigma_B^G = \tau_B$ and $F^B = 1$. So in the cusp the kernel $K$ is replaced by $K - K_B$, and Chapter 3 proved the integrability of this difference class by class in Theorem 3.3.5.

**Theorem 4.3.9 (Arthur: integrability of the modified kernel).** Let $T$ be suitably regular. Then
$$\sum_{P_1 \subset P_2} \int_{P_1(F) \backslash G(\mathbb{A})^1} F^{P_1}(x, T) \, \sigma_1^2(H_1(x) - T) \, |k_{P_1, P_2}(x)| \, dx < \infty.$$
In particular $k^T$ is integrable over $G(F) \backslash G(\mathbb{A})^1$.

Lean: not stated yet

This is the main theorem of Arthur, *A trace formula for reductive groups I*, Duke Mathematical Journal 45 (1978). In Arthur's notes it is Theorem 6.1, which is stated in the stronger form of Theorem 4.4.6 below, with the absolute values inside the sum over the classes $\mathfrak{o}$. Section 8 of the notes outlines the proof. The second claim follows from the first and Theorem 4.3.8: the integral of $|k^T|$ over $G(F) \backslash G(\mathbb{A})^1$ is at most the sum of the integrals of the absolute values of the terms, and the sum over $\delta \in P_1(F) \backslash G(F)$ unfolds the integral to $P_1(F) \backslash G(\mathbb{A})^1$.

**Definition 4.3.10 (the distribution $J^T$).** For $T$ suitably regular and $f \in C_c^\infty(G(\mathbb{A})^1)$ put
$$J^T(f) = \int_{G(F) \backslash G(\mathbb{A})^1} k^T(x) \, dx.$$

The function $T \mapsto J^T(f)$ is defined on a translate of the positive chamber. In Section 4.6 we prove that it is the restriction of a polynomial, and we use this polynomial to define $J^T(f)$ for every $T \in \mathfrak{a}_0$.

**Remark 4.3.11 (the truncation operator).** For a function $\phi$ on $G(F) \backslash G(\mathbb{A})^1$ that is smooth and of moderate growth, Arthur defines
$$(\Lambda^T \phi)(x) = \sum_{P \supset P_0} (-1)^{\dim \mathfrak{a}_P^G} \sum_{\delta \in P(F) \backslash G(F)} \phi_P(\delta x) \, \hat\tau_P(H_P(\delta x) - T).$$
This is the general form of Definition 3.3.2 of Chapter 3. For $T$ suitably regular, $\Lambda^T$ is an orthogonal projection, and $\Lambda^T \phi$ is rapidly decreasing when $\phi$ is of moderate growth. The kernel $k^T(x)$ is not exactly $\Lambda^T$ applied to $K(x, y)$ in one variable, but the two lead to the same distribution up to terms that decay as $T$ becomes regular. Arthur uses $\Lambda^T$ to study the spectral side. See Arthur's notes, Section 13, and Arthur, *A trace formula for reductive groups II*, Compositio Mathematica 40 (1980).
