---
title: The dependence on T and the trace formula
nodes: []
sources: [AC89]
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## The dependence on $T$ and the trace formula

For $T$ suitably regular we now have two expansions of the same number $J^T(f)$. In this section we prove that $J^T(f)$ is a polynomial in $T$. The proof moves the truncation parameter from $T$ to $T + X$ and uses Lemma 4.2.12 to write the difference in terms of the functions $\Gamma_Q$. The integral of $\Gamma_Q$ is the polynomial $p_Q$ of Theorem 4.2.15, and the rest of the integral is the truncated distribution of the Levi subgroup $M_Q$. The same argument works for each class $\mathfrak{o}$ and each datum $\chi$. Then we define the point $T_0$ and the distribution $J(f) = J^{T_0}(f)$, and we state the trace formula. For $PGL_2$ the polynomial is the linear function of Theorem 3.4.7 of Chapter 3, and the point $T_0$ is $0$.

Throughout, $T$ is suitably regular in the sense of Section 4.3. The integrals of the modified kernels over $G(F) \backslash G(\mathbb{A})^1$ converge absolutely by Theorems 4.3.9, 4.4.6 and 4.5.6. We use these theorems for $G$ and also for the Levi subgroups $M_Q$.

### Descent to Levi subgroups

Let $Q$ be a standard parabolic subgroup. The group $M_Q$ is a connected reductive group over $F$. Its standard parabolic subgroups, relative to the minimal parabolic subgroup $P_0 \cap M_Q$, are the groups $P \cap M_Q$ with $P_0 \subset P \subset Q$. The group $K \cap M_Q(\mathbb{A})$ is admissible for $M_Q$, and the space $\mathfrak{a}_0^Q$ plays the role of $\mathfrak{a}_0^G$. So every construction of Sections 4.3 to 4.5 applies to $M_Q$. For $\phi \in C_c^\infty(M_Q(\mathbb{A})^1)$ we write $k^{M_Q, T}(m; \phi)$ and $J^{M_Q, T}(\phi)$ for the modified kernel and its integral, where $T$ is replaced by its projection to $\mathfrak{a}_0^Q$. If $T$ is suitably regular for $G$, then its projection is suitably regular for $M_Q$, since the simple roots of $M_Q$ form a subset of $\Delta_0$.

**Definition 4.6.1 (the constant term of $f$ along $Q$).** For $k \in K$ and $m \in M_Q(\mathbb{A})$ put
$$f_{Q, k}(m) = \delta_Q(m)^{1/2} \int_{N_Q(\mathbb{A})} f(k^{-1} m n k) \, dn.$$
Its restriction to $M_Q(\mathbb{A})^1$ is a function in $C_c^\infty(M_Q(\mathbb{A})^1)$, and its support lies in a compact set independent of $k$. Put
$$J_Q^T(f) = \int_K J^{M_Q, T}(f_{Q, k}) \, dk.$$

For $Q = G$ we have $f_{G, k}(x) = f(k^{-1} x k)$. The modified kernel of this function at $x$ is $k^T(x k; f)$, since $H_P(\delta x k) = H_P(\delta x)$. Since the measure on $G(F) \backslash G(\mathbb{A})^1$ is right invariant, $J_G^T(f) = J^T(f)$. For $Q = P_0$ the group $M_0$ has only one parabolic subgroup, and $J^{M_0, T}(\phi) = \int_{M_0(F) \backslash M_0(\mathbb{A})^1} \sum_{\gamma \in M_0(F)} \phi(m^{-1} \gamma m) \, dm$ does not depend on $T$.

The factor $\delta_Q^{1/2}$ is the normalization of Chapter 3, where for $PGL_2$ the average of $f_{B, k}$ over $k$ is the function $f_B$ of Proposition 3.4.5. On $M_Q(\mathbb{A})^1$ the factor equals $1$, so it plays no role in this section. It matters for the comparison with induced representations: $\mathrm{tr} \, I_Q(\sigma, f)$ is the trace of $\sigma$ applied to the average of $f_{Q, k}$ over $K$, as in Lemma 3.5.1 of Chapter 3.

**Lemma 4.6.2 (the modified kernel along $Q$).** Let $Q$ be standard. For $y \in G(\mathbb{A})^1$ put
$$k_Q^T(y) = \sum_{P_0 \subset P \subset Q} (-1)^{\dim \mathfrak{a}_P^Q} \sum_{\xi \in P(F) \backslash Q(F)} K_P(\xi y, \xi y) \, \hat\tau_P^Q(H_P(\xi y) - T).$$
1. For $X \in \mathfrak{a}_0$ and $x \in G(\mathbb{A})^1$,
$$k^{T + X}(x) = \sum_{Q \supset P_0} (-1)^{\dim \mathfrak{a}_Q^G} \sum_{\eta \in Q(F) \backslash G(F)} \Gamma_Q(H_Q(\eta x) - T, X) \, k_Q^T(\eta x).$$
2. For $n \in N_Q(\mathbb{A})$, $m \in M_Q(\mathbb{A})^1$, $a \in A_Q^\infty$ and $k \in K$,
$$k_Q^T(n m a k) = \delta_Q(a) \, k^{M_Q, T}(m; f_{Q, k}).$$

Lean: not stated yet

*Proof.* 1. By Lemma 4.2.12 applied to $H_P(\delta x) - T$ and $X$,
$$\hat\tau_P(H_P(\delta x) - T - X) = \sum_{Q \supset P} \hat\tau_P^Q(H_P(\delta x) - T) \, \Gamma_Q(H_P(\delta x) - T, X).$$
The function $\Gamma_Q(H, X)$ depends only on the projection of $H$ to $\mathfrak{a}_Q^G$, and the projection of $H_P(\delta x)$ to $\mathfrak{a}_Q$ is $H_Q(\delta x)$. Insert this into Definition 4.3.3 for $k^{T + X}$ and exchange the sums over $P$ and $Q$. Write $\delta = \xi \eta$ with $\eta \in Q(F) \backslash G(F)$ and $\xi \in P(F) \backslash Q(F)$. Then $H_Q(\xi \eta x) = H_Q(\eta x)$, and $(-1)^{\dim \mathfrak{a}_P^G} = (-1)^{\dim \mathfrak{a}_P^Q} (-1)^{\dim \mathfrak{a}_Q^G}$. The result is the formula.

2. The cosets $P(F) \backslash Q(F)$ are represented by elements $\xi \in M_Q(F)$, and they form the set $(P \cap M_Q)(F) \backslash M_Q(F)$. For such $\xi$ and $n \in N_Q(\mathbb{A})$ we have $\xi n = (\xi n \xi^{-1}) \xi$ with $\xi n \xi^{-1} \in N_Q(\mathbb{A}) \subset N_P(\mathbb{A})$. So the term of $\xi$ does not change when $y$ is replaced by $n y$, by part 1 of Lemma 4.3.2 and since $H_P(u z) = H_P(z)$ for $u \in N_P(\mathbb{A})$. So we may take $n = 1$.

Next let $a \in A_Q^\infty$. It is central in $M_Q$, so it commutes with $\xi$, with $m$ and with $M_P(F)$. In
$$K_P(a z, a z) = \sum_{\gamma \in M_P(F)} \int_{N_P(\mathbb{A})} f(z^{-1} a^{-1} \gamma n a z) \, dn$$
write $a^{-1} \gamma n a = \gamma (a^{-1} n a)$ and change the variable $n$ to $a n a^{-1}$. This gives $K_P(a z, a z) = \delta_P(a) K_P(z, z)$. The roots of $A_P$ in $N_P \cap M_Q$ are trivial on $A_Q$, so $\delta_P(a) = \delta_Q(a)$. Also $H_P(\xi m a k) = H_P(\xi m) + H_Q(a)$, and $H_Q(a) \in \mathfrak{a}_Q$ has projection $0$ to $\mathfrak{a}_P^Q$. So $\hat\tau_P^Q(H_P(\xi m a k) - T) = \hat\tau_P^Q(H_P(\xi m) - T)$. Hence $k_Q^T(m a k) = \delta_Q(a) k_Q^T(m k)$.

Finally let $z = \xi m \in M_Q(\mathbb{A})^1$. Write $N_P = N_P^Q N_Q$ with $N_P^Q = N_P \cap M_Q$, and $dn = dn_1 \, dn_2$ accordingly. Then
$$K_P(z k, z k) = \sum_{\gamma \in M_P(F)} \int_{N_P^Q(\mathbb{A})} \int_{N_Q(\mathbb{A})} f(k^{-1} (z^{-1} \gamma n_1 z)(z^{-1} n_2 z) k) \, dn_2 \, dn_1.$$
The change of variable $n_2 \mapsto z n_2 z^{-1}$ multiplies the measure by $\delta_Q(z)$, which is $1$ since $z \in M_Q(\mathbb{A})^1$. The element $z^{-1} \gamma n_1 z$ lies in $M_Q(\mathbb{A})^1$, so the inner integral is $f_{Q, k}(z^{-1} \gamma n_1 z)$. So $K_P(z k, z k)$ is the kernel of Definition 4.3.1 for the group $M_Q$, the parabolic subgroup $P \cap M_Q$ and the function $f_{Q, k}$, at the point $(z, z)$. Summing over $P$ and $\xi$ gives $k_Q^T(m k) = k^{M_Q, T}(m; f_{Q, k})$. $\square$

### The polynomial

**Theorem 4.6.3 ($J^T$ is a polynomial).** Let $T$ be suitably regular and let $X \in \mathfrak{a}_0$ with $T + X$ suitably regular. Then
$$J^{T + X}(f) = \sum_{Q \supset P_0} (-1)^{\dim \mathfrak{a}_Q^G} \, p_Q(X) \, J_Q^T(f).$$
So $J^T(f)$ is the restriction to the suitably regular points of a polynomial function of $T \in \mathfrak{a}_0$. This polynomial depends only on the projection of $T$ to $\mathfrak{a}_0^G$, and its degree is at most $\dim \mathfrak{a}_0^G$.

Lean: not stated yet

*Proof.* Integrate part 1 of Lemma 4.6.2 over $G(F) \backslash G(\mathbb{A})^1$. The sum over $Q$ is finite. For each $Q$, the sum over $\eta \in Q(F) \backslash G(F)$ unfolds the integral to an integral over $Q(F) \backslash G(\mathbb{A})^1$, if the integrand is absolutely integrable there. We check this and compute the integral at the same time.

Use the decomposition $Q(F) \backslash G(\mathbb{A})^1 = N_Q(F) \backslash N_Q(\mathbb{A}) \cdot M_Q(F) \backslash M_Q(\mathbb{A})^1 \cdot (A_Q^\infty \cap G(\mathbb{A})^1) \cdot K$ of Section 4.1, with $dx = e^{-2\rho_Q(H_Q(a))} \, dn \, dm \, da \, dk$. We identify $A_Q^\infty \cap G(\mathbb{A})^1$ with $\mathfrak{a}_Q^G$ by $H_Q$, with the measures of Section 4.1. For $x = n m a k$ we have $H_Q(x) = H_Q(a)$, since $H_Q(m) = 0$ and $H_Q(n k) = 0$. By part 2 of Lemma 4.6.2 the factor $\delta_Q(a) = e^{2\rho_Q(H_Q(a))}$ cancels the factor of the measure. So
$$\int_{Q(F) \backslash G(\mathbb{A})^1} |\Gamma_Q(H_Q(x) - T, X) \, k_Q^T(x)| \, dx = \int_{\mathfrak{a}_Q^G} |\Gamma_Q(H - T, X)| \, dH \cdot \int_K \int_{M_Q(F) \backslash M_Q(\mathbb{A})^1} |k^{M_Q, T}(m; f_{Q, k})| \, dm \, dk.$$
The first factor is finite by Lemma 4.2.13. The inner integral of the second factor is finite by Theorem 4.3.9 for $M_Q$, and it is bounded uniformly in $k$, because the functions $f_{Q, k}$ form a bounded set in $C_c^\infty(M_Q(\mathbb{A})^1)$ with support in a fixed compact set. Arthur's proof bounds the integral by a continuous seminorm of the function, for functions with support in a fixed compact set (Arthur's notes, Sections 6 and 8). So the integral is finite, and the same computation without absolute values gives
$$\int_{Q(F) \backslash G(\mathbb{A})^1} \Gamma_Q(H_Q(x) - T, X) \, k_Q^T(x) \, dx = \int_{\mathfrak{a}_Q^G} \Gamma_Q(H - T, X) \, dH \cdot J_Q^T(f).$$
The translation $H \mapsto H + T$ in $\mathfrak{a}_Q^G$ shows that the first factor is $p_Q(X)$, since $\Gamma_Q(H, X)$ depends only on the projection of $H$ to $\mathfrak{a}_Q^G$. This proves the formula.

For the second statement fix one suitably regular $T_1$. Then for every suitably regular $T$,
$$J^T(f) = \sum_Q (-1)^{\dim \mathfrak{a}_Q^G} p_Q(T - T_1) J_Q^{T_1}(f),$$
and the right side is a polynomial in $T$ by Theorem 4.2.15. Its degree is at most $\max_Q \dim \mathfrak{a}_Q^G = \dim \mathfrak{a}_0^G$. Each $p_Q$ depends only on the projection of its argument to $\mathfrak{a}_Q^G \subset \mathfrak{a}_0^G$. $\square$

From now on $J^T(f)$ denotes this polynomial, for every $T \in \mathfrak{a}_0$. The polynomial is determined by its values on the suitably regular points, since these contain a nonempty open set.

The formula has a geometric reading for $X$ in the closed positive chamber. By Proposition 4.2.14 and Theorem 4.2.15, $(-1)^{\dim \mathfrak{a}_Q^G} p_Q(X)$ is then the volume of a polytope in $\mathfrak{a}_Q^G$. The theorem says that moving the vertex of the truncation from $T$ to $T + X$ adds, for each $Q$, the distribution $J_Q^T(f)$ of the Levi subgroup $M_Q$ times the volume of the region that the cusp of $Q$ gains.

**Example 4.6.4 ($PGL_2$).** For $G = PGL_2$ the theorem has two terms. The term of $G$ is $J^T(f)$. For $Q = B$, Example 4.2.16 gives $p_B(X) = -c x$ with $x = \alpha(X)$, and $(-1)^{\dim \mathfrak{a}_B^G} = -1$. So
$$J^{T + X}(f) = J^T(f) + c \, x \, J_B^T(f).$$
The group $M_B$ is the torus $T$, its modified kernel is $\sum_{\gamma \in T(F)} \phi(\gamma)$, and
$$J_B^T(f) = \mathrm{vol}(T(F) \backslash T(\mathbb{A})^1) \sum_{\gamma \in T(F)} \int_K f_{B, k}(\gamma) \, dk.$$
The average of $f_{B, k}$ over $K$ is the function $f_B$ of Proposition 3.4.5 of Chapter 3. So the coefficient of $x$ is a multiple of $\sum_{\alpha \in F^\times} f_B(\alpha)$. This is the linear term of Theorem 3.4.7, up to the normalization of the measures on $T(F) \backslash T(\mathbb{A})^1$ and on $\mathfrak{a}_B$.

**Example 4.6.5 ($GL_3$).** Let $G = GL_3$, with $Q_1 = P_{(1,2)}$ and $Q_2 = P_{(2,1)}$, and the coordinates of Example 4.1.6. Let $X$ lie in the closed positive chamber, and put $X_1 = \varpi_1(X)$ and $X_2 = \varpi_2(X)$. The line $\mathfrak{a}_{Q_1}^G$ is spanned by $\varpi_1$, and $\mathfrak{a}_{Q_2}^G$ by $\varpi_2$. By Example 4.2.17,
$$J^{T + X}(f) = J^T(f) + \ell_1(X) \, J_{Q_1}^T(f) + \ell_2(X) \, J_{Q_2}^T(f) + A(X) \, J_{P_0}^T(f),$$
where $\ell_i(X) = |X_{Q_i}^G| = X_i / |\varpi_i| = \sqrt{3/2} \, X_i$ is the length of the projection of $X$ to $\mathfrak{a}_{Q_i}^G$, and
$$A(X) = \sqrt3 \left( X_1 X_2 - \tfrac14 X_1^2 - \tfrac14 X_2^2 \right)$$
is the area of the quadrilateral of Example 4.2.17. All four coefficients are nonnegative on the chamber. The terms $J_{Q_i}^T(f)$ are the truncated distributions of $GL_1 \times GL_2$ and $GL_2 \times GL_1$, and they are themselves polynomials of degree at most one in $T$, by Theorem 4.6.3 for $M_{Q_i}$, since $\dim \mathfrak{a}_0^{Q_i} = 1$. The term $J_{P_0}^T(f)$ is the trace of the diagonal torus and does not depend on $T$. So $J^T(f)$ is a polynomial of degree at most two in $T$, and its homogeneous part of degree two is $A(T) J_{P_0}(f)$. Here $A$ is the quadratic form $p_{P_0}$ on all of $\mathfrak{a}_0^G$.

### The classes and the cuspidal data

The proof of Theorem 4.6.3 uses only the shape of the modified kernel. So it applies to the modified kernels $k^T_\mathfrak{o}$ of Section 4.4 and $k^T_\chi$ of Section 4.5.

For a class $\mathfrak{o}$, replace $K_P$ by $K_{P, \mathfrak{o}}$ in Lemma 4.6.2. In part 2 the sum over $\gamma \in M_P(F) \cap \mathfrak{o}$ appears. By Lemma 4.4.3, $\mathfrak{o} \cap M_Q(F)$ is a finite union of classes $\mathfrak{o}_1, \ldots, \mathfrak{o}_r$ of the group $M_Q$, possibly empty. So $k_{Q, \mathfrak{o}}^T(m k) = \sum_i k^{M_Q, T}_{\mathfrak{o}_i}(m; f_{Q, k})$, and
$$J^{T + X}_\mathfrak{o}(f) = \sum_Q (-1)^{\dim \mathfrak{a}_Q^G} p_Q(X) \, J_{Q, \mathfrak{o}}^T(f), \qquad J_{Q, \mathfrak{o}}^T(f) = \sum_{i = 1}^r \int_K J^{M_Q, T}_{\mathfrak{o}_i}(f_{Q, k}) \, dk.$$
For a cuspidal datum $\chi$ the same holds, with the finitely many cuspidal data of $M_Q$ that map to $\chi$ in place of the classes $\mathfrak{o}_i$. The integrability needed in the proof is given by Theorems 4.4.6 and 4.5.6 for $M_Q$. See Arthur's notes, Section 9, and Arthur, *The trace formula in invariant form*, Annals of Mathematics 114 (1981), Section 2.

**Corollary 4.6.6 (the terms are polynomials).** For every class $\mathfrak{o}$ and every cuspidal datum $\chi$, the functions $T \mapsto J^T_\mathfrak{o}(f)$ and $T \mapsto J^T_\chi(f)$ on the suitably regular points are restrictions of polynomials of degree at most $\dim \mathfrak{a}_0^G$.

Lean: not stated yet

**Example 4.6.7 (a class that meets no proper parabolic subgroup).** If $\mathfrak{o}$ meets no proper parabolic subgroup, then $\mathfrak{o} \cap M_Q(F)$ is empty for $Q \ne G$, so $J^T_\mathfrak{o}(f)$ does not depend on $T$. This agrees with Proposition 4.4.9. For $PGL_2$ the hyperbolic class of $\alpha \ne \pm 1$ meets the torus $M_B$ in the two classes $\{m(\alpha)\}$ and $\{m(\alpha^{-1})\}$, and $J^T_\mathfrak{o}(f)$ is linear in $T$ with the coefficient $f_B(\alpha) + f_B(\alpha^{-1})$, up to normalization. This is Theorem 3.4.4 of Chapter 3.

### The point $T_0$

The polynomial $J^T(f)$ depends on the choice of $P_0$ and of $K$. Arthur picks a special value of $T$ that removes the dependence on $P_0$. It is defined through the representatives of the Weyl group.

Recall that $W_0$ is the Weyl group of $(G, A_0)$, the quotient of the normalizer of $A_0$ in $G(F)$ by $M_0(F)$. For $s \in W_0$ let $w_s \in G(F)$ be a representative. As in Arthur's work we assume that $K$ is admissible relative to $M_0$. Then $K$ contains a representative $\omega_s$ of $s$ (Arthur's notes, Section 2). Then $m_s = w_s \omega_s^{-1}$ centralizes $A_0$, so $m_s \in M_0(\mathbb{A})$. For $s \in W_0$ and $H \in \mathfrak{a}_0$ we write $s H$ for the action of $W_0$ on $\mathfrak{a}_0$, so that $H_0(w_s m w_s^{-1}) = s H_0(m)$ for $m \in M_0(\mathbb{A})$.

**Lemma 4.6.8 (the point $T_0$).** There is a unique point $T_0 \in \mathfrak{a}_0^G$ such that
$$H_0(w_s^{-1}) = T_0 - s^{-1} T_0$$
for every $s \in W_0$ and every representative $w_s \in G(F)$ of $s$.

Lean: not stated yet

*Proof.* First, $H_0(w_s^{-1})$ does not depend on the representative. Another representative is $w_s \mu$ with $\mu \in M_0(F)$, and $H_0(\mu^{-1} w_s^{-1}) = H_0(\mu^{-1}) + H_0(w_s^{-1})$, with $H_0(\mu^{-1}) = 0$ by the product formula.

Put $a(s) = H_0(m_s) = H_0(w_s)$. We claim that $a(s t) = a(s) + s \, a(t)$. Indeed
$$w_s w_t = m_s \omega_s m_t \omega_t = m_s (\omega_s m_t \omega_s^{-1}) \, \omega_s \omega_t,$$
with $\omega_s m_t \omega_s^{-1} \in M_0(\mathbb{A})$ and $\omega_s \omega_t \in K$. So $H_0(w_s w_t) = a(s) + s \, a(t)$. On the other hand $w_s w_t = w_{st} \mu$ for some $\mu \in M_0(F)$, and $w_{st} \mu = (w_{st} \mu w_{st}^{-1}) w_{st}$ with $w_{st} \mu w_{st}^{-1} \in M_0(F)$. So $H_0(w_s w_t) = a(st)$.

So $a$ is a cocycle of the finite group $W_0$ with values in $\mathfrak{a}_0$. Put $T_1 = |W_0|^{-1} \sum_{t \in W_0} a(t)$. Then
$$T_1 - s T_1 = \frac{1}{|W_0|} \sum_t (a(t) - s \, a(t)) = \frac{1}{|W_0|} \sum_t (a(t) - a(st) + a(s)) = a(s),$$
since $st$ runs over $W_0$ with $t$. Next, $w_s^{-1} = (\omega_s^{-1} m_s^{-1} \omega_s) \, \omega_s^{-1}$, so
$$H_0(w_s^{-1}) = -s^{-1} a(s) = -s^{-1} T_1 + T_1.$$
Let $T_0$ be the projection of $T_1$ to $\mathfrak{a}_0^G$. Since $W_0$ acts trivially on $\mathfrak{a}_G$, the formula holds for $T_0$. If $T_0'$ is another solution, then $T_0 - T_0'$ is fixed by $W_0$. The fixed vectors of $W_0$ in $\mathfrak{a}_0$ form $\mathfrak{a}_G$, since the simple reflections fix exactly the hyperplanes orthogonal to the simple roots. So $T_0 - T_0' \in \mathfrak{a}_G \cap \mathfrak{a}_0^G = 0$. $\square$

**Example 4.6.9 ($GL_n$).** For $G = GL_n$ with the standard group $K$, the permutation matrices lie in $G(F) \cap K$. So we may take $w_s = \omega_s$, and then $a(s) = 0$ for all $s$ and $T_0 = 0$. The same holds for $PGL_2$, which is why Chapter 3 evaluates its polynomial at $T = 0$.

**Definition 4.6.10 (the distributions $J$, $J_\mathfrak{o}$ and $J_\chi$).** Put
$$J(f) = J^{T_0}(f), \qquad J_\mathfrak{o}(f) = J^{T_0}_\mathfrak{o}(f), \qquad J_\chi(f) = J^{T_0}_\chi(f),$$
the values at $T_0$ of the polynomials of Theorem 4.6.3 and Corollary 4.6.6.

The point $T_0$ need not be suitably regular, so $J(f)$ is in general not the integral of a modified kernel. It is the value of a polynomial outside the region where the polynomial was defined by an integral. Arthur shows that with this choice $J(f)$ depends on $M_0$ and $K$ but not on the minimal parabolic subgroup $P_0 \supset M_0$. The idea is that the conjugation by $w_s$ moves the standard parabolic subgroups for $P_0$ to those for $w_s^{-1} P_0 w_s$. It changes the variable $T$ of the polynomial by an affine map whose linear part is $s^{-1}$ and whose translation part comes from $H_0(w_s^{-1})$. By Lemma 4.6.8 the point $T_0$ is fixed by all these maps. See Arthur's notes, Section 9, and Arthur, *The trace formula in invariant form*, Section 1. We do not use this independence.

### The trace formula

**Theorem 4.6.11 (Arthur's trace formula).** Let $f \in C_c^\infty(G(\mathbb{A})^1)$. Then the sums
$$\sum_{\mathfrak{o} \in \mathcal{O}} J_\mathfrak{o}(f) \quad \text{and} \quad \sum_{\chi \in \mathfrak{X}} J_\chi(f)$$
converge absolutely, and
$$\sum_{\mathfrak{o} \in \mathcal{O}} J_\mathfrak{o}(f) = J(f) = \sum_{\chi \in \mathfrak{X}} J_\chi(f).$$

Lean: not stated yet

*Proof.* Let $d = \dim \mathfrak{a}_0^G$ and fix a basis $e_1, \ldots, e_d$ of $\mathfrak{a}_0^G$. For a point $T'$ consider the points $T_j = T' + \sum_i j_i e_i$, where $j = (j_1, \ldots, j_d)$ runs over the tuples of nonnegative integers with $j_1 + \dots + j_d \le d$. A polynomial of degree at most $d$ on $\mathfrak{a}_0^G$ is determined by its values at these points. This is the classical fact that the points of a simplex of the lattice are unisolvent for polynomials of bounded degree, and it follows by induction on $d$. So there are real numbers $c_j$, depending only on $T'$, $T_0$ and the basis, such that
$$P(T_0) = \sum_j c_j P(T_j)$$
for every polynomial $P$ of degree at most $d$. Choose $T'$ so far inside the positive chamber that all the $T_j$ are suitably regular.

Apply this to the polynomials $J^T_\mathfrak{o}(f)$ of Corollary 4.6.6. Then
$$\sum_\mathfrak{o} |J_\mathfrak{o}(f)| \le \sum_j |c_j| \sum_\mathfrak{o} |J^{T_j}_\mathfrak{o}(f)| \le \sum_j |c_j| \sum_\mathfrak{o} \int |k^{T_j}_\mathfrak{o}(x)| \, dx,$$
which is finite by Theorem 4.4.6. So the sum over $\mathfrak{o}$ converges absolutely, and
$$\sum_\mathfrak{o} J_\mathfrak{o}(f) = \sum_j c_j \sum_\mathfrak{o} J^{T_j}_\mathfrak{o}(f) = \sum_j c_j J^{T_j}(f) = J^{T_0}(f),$$
by Corollary 4.4.8 at each $T_j$ and the choice of the $c_j$. The same argument with Theorem 4.5.6 and Corollary 4.5.8 gives the spectral side. $\square$

The geometric side contains the terms of Proposition 4.4.9, which are invariant orbital integrals. The spectral side contains the terms of Example 4.5.9, which are traces of cuspidal representations. All the other terms are new. They are not invariant under conjugation: in general $J(f^y) \ne J(f)$ for $f^y(x) = f(y x y^{-1})$, because the truncation depends on $K$ through the maps $H_P$. This is the same phenomenon as in Remark 3.6.2 of Chapter 3. Arthur's notes, Sections 10 and 14, compute $J(f^y) - J(f)$ as a sum over proper standard $Q$ of distributions of the Levi subgroups $M_Q$ applied to a modified constant term of $f$. This formula is the starting point of the invariant trace formula; see Arthur, *The trace formula in invariant form*, Annals of Mathematics 114 (1981), and Arthur's notes, Sections 22 and 23.

The trace formula of Theorem 4.6.11 is still coarse. The terms $J_\mathfrak{o}(f)$ and $J_\chi(f)$ are defined as values of polynomials and not as explicit integrals. The next section computes $J_\mathfrak{o}(f)$ for the classes of regular semisimple elements.
