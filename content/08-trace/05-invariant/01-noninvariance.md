---
title: The problem of invariance
nodes: []
sources: [JL70, AC89]
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## The problem of invariance

This section recalls the trace formula of Arthur in its noninvariant form and explains why it is not invariant. The main results are the formulas of Arthur for the change of a weighted orbital integral and of the linear form $J$ under conjugation of the test function, and the descent formula for weighted orbital integrals. The first two are cited, with a sketch of the argument. The descent formula and its special case for ordinary orbital integrals are proved, given the combinatorics of $(G, M)$-families from Chapter 4.

### Notation

Let $F$ be a number field with adele ring $\mathbb{A}$, and let $G$ be a connected reductive group over $F$. We use the notation of Arthur's notes, which is also the notation of Chapter 4. Fix a minimal Levi subgroup $M_0$ of $G$ over $F$ and a maximal compact subgroup $K = \prod_v K_v$ of $G(\mathbb{A})$ that is admissible relative to $M_0$. Let $\mathcal{L} = \mathcal{L}(M_0)$ be the finite set of Levi subgroups of $G$ over $F$ that contain $M_0$. For $M \in \mathcal{L}$ we write $\mathcal{L}(M)$ for the set of $L \in \mathcal{L}$ that contain $M$, $\mathcal{F}(M)$ for the set of parabolic subgroups of $G$ over $F$ that contain $M$, and $\mathcal{P}(M)$ for the subset of $P \in \mathcal{F}(M)$ with Levi component $M$. For $Q \in \mathcal{F}(M)$ we write $M_Q$ for the Levi component of $Q$ that contains $M$, and $N_Q$ for the unipotent radical. Let $\mathfrak{a}_M = \mathrm{Hom}(X(M)_F, \mathbb{R})$, let $\mathfrak{a}_M^G$ be the kernel of the natural projection $\mathfrak{a}_M \to \mathfrak{a}_G$, and let $H_M : M(\mathbb{A}) \to \mathfrak{a}_M$ be the map with $e^{\langle \chi, H_M(m) \rangle} = |\chi(m)|_\mathbb{A}$ for $\chi \in X(M)_F$. For $P \in \mathcal{P}(M)$ and $x = n m k$ with $n \in N_P(\mathbb{A})$, $m \in M(\mathbb{A})$ and $k \in K$, put $H_P(x) = H_M(m)$, and write $k_P(x)$ for a choice of the component $k$. Let $G(\mathbb{A})^1$ be the kernel of $H_G$. Let $W_0^M$ be the Weyl group of $(M, A_{M_0})$, where $A_{M_0}$ is the split component of the center of $M_0$, and put
$$w_M = \frac{|W_0^M|}{|W_0^G|}.$$

For a finite set $S$ of places of $F$ we put $F_S = \prod_{v \in S} F_v$ and $G(F_S) = \prod_{v \in S} G(F_v)$, with the maps $H_M$ and $H_P$ defined by the same formulas with $|\cdot|_S = \prod_{v \in S} |\cdot|_v$ in place of $|\cdot|_\mathbb{A}$. Let $G(F_S)^1$ be the kernel of $H_G$ on $G(F_S)$. We write $\mathcal{H}(G(F_S))$ for the space of smooth compactly supported functions on $G(F_S)$ that are $K_S$-finite on both sides, with $K_S = \prod_{v \in S} K_v$. For $f$ on $G(F_S)$ and $y \in G(F_S)$ we put
$$f^y(x) = f(y x y^{-1}).$$
For $P \in \mathcal{F}(M_0)$ with Levi component $M_P \in \mathcal{L}$, the constant term of $f$ along $P$, averaged over $K$, is the function
$$f_P(m) = \delta_P(m)^{1/2} \int_{K_S} \int_{N_P(F_S)} f(k^{-1} m n k) \, dn \, dk, \qquad m \in M_P(F_S),$$
where $\delta_P$ is the modulus function of $P(F_S)$. For $G = PGL_2$ and $P = B$ this is the function $f_B$ of Proposition 3.4.5 and Lemma 3.6.4.

**Definition 5.1.1 (invariant distributions).** A linear form $\Theta$ on $\mathcal{H}(G(F_S))$, or on $C_c^\infty(G(\mathbb{A})^1)$, is *invariant* if $\Theta(f^y) = \Theta(f)$ for every $f$ and every $y$ in $G(F_S)$, respectively in $G(\mathbb{A})$.

The basic examples are the orbital integrals and the characters. For a semisimple element $\gamma \in G(F_S)$ with centralizer $G_\gamma$, the orbital integral $\int_{G_\gamma(F_S) \backslash G(F_S)} f(x^{-1} \gamma x) \, dx$ is invariant, because the substitution $x \mapsto x y$ preserves the right invariant measure on $G_\gamma(F_S) \backslash G(F_S)$. For an admissible representation $\pi$ of $G(F_S)$, the trace $\mathrm{tr} \, \pi(f)$ is invariant, because $\pi(f^y) = \pi(y)^{-1} \pi(f) \pi(y)$.

### The noninvariant trace formula

Chapter 4 proved the coarse expansions of the trace formula and described the fine expansions. We recall the fine expansions in the form of Arthur's notes, Sections 19 and 21. Let $S$ be a finite set of places of $F$ that contains the archimedean places. A function $f \in C_c^\infty(G(F_S)^1)$ is identified with the function $f \times \mathbf{1}_{K^S}$ on $G(\mathbb{A})^1$, where $\mathbf{1}_{K^S}$ is the characteristic function of $K^S = \prod_{v \notin S} K_v$. Arthur introduces a set $(M(F))_{M, S}$ of equivalence classes in $M(F)$: two elements are equivalent if their semisimple parts are conjugate in $M(F)$ and their unipotent parts are conjugate in the centralizer of the semisimple part over $F_S$. For a semisimple element whose centralizer is a torus, the class is an ordinary conjugacy class.

**Theorem 5.1.2 (the fine geometric expansion).** Let $\Delta \subset G(\mathbb{A})^1$ be compact. There is a finite set $S_\Delta$ of places, containing the archimedean places, with the following property. Let $S \supset S_\Delta$ be finite, and let $f \in C_c^\infty(G(F_S)^1)$ with support in $\Delta \cap G(F_S)^1$. Then
$$J(f) = \sum_{M \in \mathcal{L}} w_M \sum_{\gamma \in (M(F))_{M, S}} a^M(S, \gamma) \, J_M(\gamma, f).$$
Here $a^M(S, \gamma)$ are global coefficients that depend on $S$ and on the class of $\gamma$, and $J_M(\gamma, f)$ are the weighted orbital integrals of Definition 5.1.4 and their extensions to all $\gamma$. Only finitely many terms are not zero.

Lean: not stated yet

This is the main theorem of Arthur's notes, Section 19, and of Arthur, *On a family of distributions obtained from orbits*, Canadian Journal of Mathematics 38 (1986). The coefficients $a^M(S, \gamma)$ are known explicitly only in some cases. If $\gamma \in M(F)$ is semisimple and its centralizer $M_\gamma$ is a torus that is anisotropic modulo $A_M$, then $a^M(S, \gamma) = \mathrm{vol}(M_\gamma(F) \backslash M_\gamma(\mathbb{A})^1)$. The coefficients of the unipotent classes are not known in general. For $G = PGL_2$ the formula is Theorem 3.4.7: the identity term and the elliptic terms are the terms with $M = G$, the hyperbolic terms are the terms with $M = T$, and the constant $I_0(f)$ of Theorem 3.4.6 is a combination of the terms of the unipotent classes with $M = G$ and $M = T$ (Remark 3.4.8 and Exercise 7 of Section 3.8).

**Theorem 5.1.3 (the fine spectral expansion).** For $f \in C_c^\infty(G(\mathbb{A})^1)$,
$$J(f) = \sum_{t \ge 0} \sum_{M \in \mathcal{L}} w_M \sum_{L \in \mathcal{L}(M)} \sum_{s \in W^L(M)_{\mathrm{reg}}} |\det(s - 1)_{\mathfrak{a}_M^L}|^{-1} \int_{i \mathfrak{a}_L^* / i \mathfrak{a}_G^*} \mathrm{tr}\big( \mathcal{M}_L(P, \lambda) M_P(s, 0) \rho_{P, t}(\lambda, f) \big) \, d\lambda,$$
with absolute convergence. Here $P \in \mathcal{P}(M)$ is fixed, $t$ runs over the nonnegative values of the norms of the imaginary parts of the archimedean infinitesimal characters, $W^L(M)_{\mathrm{reg}}$ is the set of elements $s$ of the Weyl set $W^L(M)$ with $\det(s - 1)_{\mathfrak{a}_M^L} \ne 0$, $\rho_{P, t}(\lambda, f)$ is the induced representation of $f$ on the space of automorphic forms on $N_P(\mathbb{A}) M(F) \backslash G(\mathbb{A})$ in the discrete spectrum of $M$, with archimedean infinitesimal characters of norm $t$, $M_P(s, 0)$ is the global intertwining operator, and $\mathcal{M}_L(P, \lambda)$ is the $L$-value of the $(G, L)$-family of logarithmic derivatives of intertwining operators.

Lean: not stated yet

This is the main theorem of Arthur's notes, Section 21. The absolute convergence of the sum over $t$ and of the integrals was proved by Finis, Lapid and Müller, *On the spectral side of Arthur's trace formula: absolute convergence*, Annals of Mathematics 174 (2011). For $G = PGL_2$ the formula is Theorem 3.5.6. The terms with $M = G$ give $\mathrm{tr} \, R_{\mathrm{disc}}(f)$, the cuspidal and residual terms. The term with $M = T$, $L = G$ and $s = w$ gives $\frac12 \cdot \frac12 \sum_{\mu^2 = 1} \mathrm{tr}(M(0) I(\mu, 0, f))$, since $w_T = \frac12$ and $|\det(w - 1)_{\mathfrak{a}_T^G}| = 2$. The term with $M = L = T$ and $s = 1$ gives the integral of the logarithmic derivative $M(s)^{-1} M'(s)$.

On each side the terms with $M = G$ are invariant: $J_G(\gamma, f)$ is an invariant orbital integral, and the term with $M = L = G$ on the spectral side is the trace of $f$ on the discrete spectrum. All other terms depend on the choice of $K$.

### Weighted orbital integrals and their variance

Recall from Chapter 4 the weight functions of Arthur. Let $M \in \mathcal{L}$. For $x \in G(F_S)$ and $P \in \mathcal{P}(M)$ put $v_P(\lambda, x) = e^{-\lambda(H_P(x))}$ for $\lambda \in i \mathfrak{a}_M^*$. These functions form a $(G, M)$-family, and
$$v_M(x) = \lim_{\lambda \to 0} \sum_{P \in \mathcal{P}(M)} v_P(\lambda, x) \, \theta_P(\lambda)^{-1}, \qquad \theta_P(\lambda) = \mathrm{vol}\big(\mathfrak{a}_M^G / \mathbb{Z}(\Delta_P^\vee)\big)^{-1} \prod_{\alpha \in \Delta_P} \lambda(\alpha^\vee),$$
is its value at $M$. It is the volume of the convex hull in $\mathfrak{a}_M^G$ of the projections of the points $-H_P(x)$, $P \in \mathcal{P}(M)$. It is left invariant under $M(F_S)$ and right invariant under $K_S$.

**Definition 5.1.4 (weighted orbital integrals).** Let $\gamma \in M(F_S)$ be semisimple with $G_\gamma \subset M$. For $f \in C_c^\infty(G(F_S))$ put
$$J_M(\gamma, f) = |D(\gamma)|^{1/2} \int_{G_\gamma(F_S) \backslash G(F_S)} f(x^{-1} \gamma x) \, v_M(x) \, dx,$$
where $D(\gamma) = \det(1 - \mathrm{Ad}(\gamma))_{\mathfrak{g} / \mathfrak{g}_\gamma}$ and $|D(\gamma)| = \prod_{v \in S} |D(\gamma)|_v$.

For $M = G$ the weight is $v_G = 1$, and $J_G(\gamma, f)$ is the normalized orbital integral, which we also write $f_G(\gamma)$. For $G = PGL_2$, $M = T$ and $\gamma = m(a)$ with $a \ne 1$, the set $\mathcal{P}(T)$ is $\{B, \bar B\}$, the weight is $v(x) = -H(x) - H(w x)$ of Definition 3.4.2, and $|D(m(a))|^{1/2} = |1 - a| \, |a|^{-1/2}$. So $J_T(m(a), f) = |1 - a| \, |a|^{-1/2} J_a(f)$, with $J_a(f)$ the local version of the weighted orbital integral of Definition 3.4.2. At a global $\alpha \in F^\times$ the factor is $1$ by the product formula. The definition of $J_M(\gamma, f)$ for general $\gamma \in M(F_S)$, by a limit of linear combinations of the integrals of Definition 5.1.4, is in Arthur's notes, Section 18.

To state the variance we need one more construction of Arthur. Fix $y \in G(F_S)$. For $k \in K_S$ and $P \in \mathcal{P}(M)$ the functions $u_P(\lambda, k, y) = e^{-\lambda(H_P(k y))}$ form a $(G, M)$-family. For $Q \in \mathcal{F}(M)$ let $u_Q'(k, y)$ be the number attached to $Q$ by the product formula for $(G, M)$-families of Chapter 4 (Arthur's notes, Section 17). Explicitly,
$$u_Q'(k, y) = \int_{\mathfrak{a}_Q^G} \Gamma_Q'\big(H, -H_Q(k y)\big) \, dH, \qquad \Gamma_Q'(H, X) = \sum_{R \supset Q} (-1)^{\dim(A_R / A_G)} \, \tau_Q^R(H) \, \hat \tau_R(H - X),$$
where $\tau_Q^R$ and $\hat \tau_R$ are the characteristic functions of Chapter 4. It depends only on $M_Q$ and on $Q$, not on $M$, and $u_G' = 1$. For $Q \in \mathcal{F}(M)$ define a function on $M_Q(F_S)$ by
$$f_{Q, y}(m) = \delta_Q(m)^{1/2} \int_{K_S} \int_{N_Q(F_S)} f(k^{-1} m n k) \, u_Q'(k, y) \, dn \, dk.$$
So $f_{G, y} = f$. For $G = PGL_2$ and $Q = B$ the region of integration in $\mathfrak{a}_B^G \cong \mathbb{R}$ is the segment between $0$ and $-H(k y)$, counted with a sign, and $u_B'(k, y) = -H(k y)$.

**Proposition 5.1.5 (variance of weighted orbital integrals).** Let $\gamma \in M(F_S)$ be semisimple with $G_\gamma \subset M$, let $f \in C_c^\infty(G(F_S))$ and let $y \in G(F_S)$. Then
$$J_M(\gamma, f^y) = \sum_{Q \in \mathcal{F}(M)} J_M^{M_Q}(\gamma, f_{Q, y}),$$
where $J_M^{M_Q}$ is the weighted orbital integral of Definition 5.1.4 for the group $M_Q$ in place of $G$.

Lean: not stated yet

*Sketch of proof.* The substitution $x \mapsto x y^{-1}$ gives
$$J_M(\gamma, f^y) = |D(\gamma)|^{1/2} \int_{G_\gamma(F_S) \backslash G(F_S)} f(x^{-1} \gamma x) \, v_M(x y) \, dx.$$
For $P \in \mathcal{P}(M)$ we have $H_P(x y) = H_P(x) + H_P(k_P(x) y)$, so $v_P(\lambda, x y) = v_P(\lambda, x) u_P(\lambda, k_P(x), y)$. The product formula for $(G, M)$-families (Arthur's notes, Section 17) expresses the value at $M$ of a product $c_P d_P$ of two $(G, M)$-families as $\sum_{Q \in \mathcal{F}(M)} c_M^Q d_Q'$, where $c_M^Q$ is the value at $M$ of the $(M_Q, M)$-family obtained from $c$. Applied to $v$ and $u$, it gives $v_M(x y) = \sum_{Q} v_M^Q(x) u_Q'(k_Q(x), y)$. Write $x = m n k$ with $m \in M_Q(F_S)$, $n \in N_Q(F_S)$ and $k \in K_S$. Then $v_M^Q(x) = v_M^{M_Q}(m)$ is the weight of $M_Q$ at $m$, and $u_Q'(k_Q(x), y) = u_Q'(k, y)$. The integral over $n$ is changed into an integral over $N_Q(F_S)$ of $f(k^{-1} m^{-1} \gamma m n k)$ by the substitution of the proof of Proposition 5.1.7 below, and the Jacobian turns $|D(\gamma)|^{1/2}$ into $|D^{M_Q}(\gamma)|^{1/2} \delta_Q(\gamma)^{1/2}$. What is left is $J_M^{M_Q}(\gamma, f_{Q, y})$. The details are in Arthur's notes, Section 22, and in Arthur, *The trace formula in invariant form*, Annals of Mathematics 114 (1981). $\square$

For $G = PGL_2$ and $M = T$ the formula reads $J_T(\gamma, f^y) = J_T(\gamma, f) + f_{B, y}(\gamma) + f_{\bar B, y}(\gamma)$, since the weighted orbital integral of a torus is the value at $\gamma$. Proposition 5.4.2 below proves this case directly from the definition of $v$.

The linear form $J$ itself has a similar variance. For $Q \in \mathcal{F}(M_0)$ and $f \in C_c^\infty(G(\mathbb{A})^1)$ the function $f_{Q, y}$ is defined by the same formula over $\mathbb{A}$, and its restriction to $M_Q(\mathbb{A})^1$ is in $C_c^\infty(M_Q(\mathbb{A})^1)$.

**Theorem 5.1.6 (variance of J).** For $f \in C_c^\infty(G(\mathbb{A})^1)$ and $y \in G(\mathbb{A})$,
$$J(f^y) = \sum_{Q \in \mathcal{F}(M_0)} w_{M_Q} \, J^{M_Q}(f_{Q, y}),$$
where $J^{M_Q}$ is the linear form $J$ of the group $M_Q$, and the term with $Q = G$ is $J(f)$.

Lean: not stated yet

This is proved in Arthur's notes, in the section on the qualitative behaviour of $J^T(f)$, and recalled in Section 22. The proof is a computation with the truncated kernel, like the proof that $J^T(f)$ is a polynomial in $T$. The point $T$ of the truncation is moved by the translation by $y$, and the change of $J^T$ is expressed through the polynomials $J^{M_Q, T}$ of the Levi subgroups. For $G = PGL_2$ the formula says that $J(f^y) - J(f) = \sum_{\alpha \in F^\times} f_{B, y}(\alpha)$. Corollary 5.4.11 below proves this from the formula of Chapter 3. Remark 3.6.2 stated Theorem 5.1.6 without the weights $w_{M_Q}$; for $PGL_2$ the weight of $Q = B$ and of $Q = \bar B$ is $\frac12$, and the two terms are equal.

### Descent of orbital integrals

The next proposition is elementary, and it is used many times below. It says that the normalized orbital integral of $f$ at an element of a Levi subgroup $M_1$ is the normalized orbital integral of the constant term $f_{P_1}$ on $M_1$.

**Proposition 5.1.7 (descent of orbital integrals).** Let $M_1 \in \mathcal{L}$ and $P_1 \in \mathcal{P}(M_1)$, and let $\gamma \in M_1(F_S)$ be semisimple with $G_\gamma \subset M_1$. Then for $f \in C_c^\infty(G(F_S))$,
$$f_G(\gamma) = (f_{P_1})_{M_1}(\gamma),$$
where the right side is the normalized orbital integral of $f_{P_1}$ in $M_1(F_S)$. In particular it does not depend on the choice of $P_1 \in \mathcal{P}(M_1)$.

Lean: not stated yet

*Proof.* Write $N_1 = N_{P_1}$, and let $\mathfrak{n}_1$ and $\bar{\mathfrak{n}}_1$ be the Lie algebras of $N_1$ and of the opposite unipotent radical. Since $G_\gamma \subset M_1$, we have $\mathfrak{g} / \mathfrak{g}_\gamma = \mathfrak{m}_1 / \mathfrak{m}_{1, \gamma} \oplus \mathfrak{n}_1 \oplus \bar{\mathfrak{n}}_1$, and $1 - \mathrm{Ad}(\gamma)$ is invertible on $\mathfrak{n}_1$ and on $\bar{\mathfrak{n}}_1$. The eigenvalues of $\mathrm{Ad}(\gamma)$ on $\bar{\mathfrak{n}}_1$ are the inverses of those on $\mathfrak{n}_1$, so
$$|\det(1 - \mathrm{Ad}(\gamma))_{\bar{\mathfrak{n}}_1}| = |\det(1 - \mathrm{Ad}(\gamma)^{-1})_{\mathfrak{n}_1}| = \delta_{P_1}(\gamma)^{-1} |\det(1 - \mathrm{Ad}(\gamma))_{\mathfrak{n}_1}|,$$
using $|\det \mathrm{Ad}(\gamma)_{\mathfrak{n}_1}| = \delta_{P_1}(\gamma)$. Hence
$$|D^G(\gamma)|^{1/2} = |D^{M_1}(\gamma)|^{1/2} \, \delta_{P_1}(\gamma)^{1/2} \, |\det(1 - \mathrm{Ad}(\gamma)^{-1})_{\mathfrak{n}_1}|.$$
By the Iwasawa decomposition $G(F_S) = M_1(F_S) N_1(F_S) K_S$, the measure on $G_\gamma(F_S) \backslash G(F_S)$ is $dm \, dn \, dk$ in the coordinates $x = m n k$, with $m \in G_\gamma(F_S) \backslash M_1(F_S)$. So
$$\int_{G_\gamma(F_S) \backslash G(F_S)} f(x^{-1} \gamma x) \, dx = \int_{G_\gamma(F_S) \backslash M_1(F_S)} \int_{K_S} \int_{N_1(F_S)} f(k^{-1} n^{-1} \gamma' n k) \, dn \, dk \, dm, \qquad \gamma' = m^{-1} \gamma m.$$
The map $n \mapsto \gamma'^{-1} n^{-1} \gamma' n$ is a bijection of $N_1(F_S)$ onto itself, because $1 - \mathrm{Ad}(\gamma'^{-1})$ is invertible on $\mathfrak{n}_1$, and its Jacobian is the constant $|\det(1 - \mathrm{Ad}(\gamma'^{-1}))_{\mathfrak{n}_1}| = |\det(1 - \mathrm{Ad}(\gamma)^{-1})_{\mathfrak{n}_1}|$. This is clear on the successive quotients of the lower central series of $N_1$, where the map is affine with linear part $1 - \mathrm{Ad}(\gamma'^{-1})$. So the inner integral is
$$|\det(1 - \mathrm{Ad}(\gamma)^{-1})_{\mathfrak{n}_1}|^{-1} \int_{K_S} \int_{N_1(F_S)} f(k^{-1} \gamma' n k) \, dn \, dk = |\det(1 - \mathrm{Ad}(\gamma)^{-1})_{\mathfrak{n}_1}|^{-1} \delta_{P_1}(\gamma)^{-1/2} f_{P_1}(\gamma').$$
Multiply by $|D^G(\gamma)|^{1/2}$ and integrate over $m$. The result is $|D^{M_1}(\gamma)|^{1/2} \int_{G_\gamma(F_S) \backslash M_1(F_S)} f_{P_1}(m^{-1} \gamma m) \, dm$, which is the right side. The left side does not depend on $P_1$, so neither does the right side. $\square$

For $G = PGL_2$, $M_1 = T$ and $\gamma = m(a)$ the proposition says $f_G(m(a)) = f_B(a)$. This is the local version of Proposition 3.4.5, part 2, used in the proof of Lemma 3.6.4.

### The descent formula

Weighted orbital integrals have a descent property of the same kind, but with several terms. Let $M_1 \subset M$ be two elements of $\mathcal{L}$. For $L_1, L_2 \in \mathcal{L}(M_1)$ the coefficient $d_{M_1}^G(L_1, L_2)$ of Chapter 4 is defined as follows. If the natural map $\mathfrak{a}_{M_1}^{L_1} \oplus \mathfrak{a}_{M_1}^{L_2} \to \mathfrak{a}_{M_1}^G$ is an isomorphism, then $d_{M_1}^G(L_1, L_2)$ is the factor by which it multiplies the Haar measures, and otherwise $d_{M_1}^G(L_1, L_2) = 0$. Fix a point $\xi \in \mathfrak{a}_{M_1}$ in general position. For each $L \in \mathcal{L}(M_1)$ with $d_{M_1}^G(M, L) \ne 0$ there is a parabolic subgroup $Q_L \in \mathcal{P}(L)$ determined by $\xi$ (Arthur's notes, Section 17). The descent formula for $(G, M)$-families, proved in Chapter 4, is the following identity. Let $\{c_{P_1} : P_1 \in \mathcal{P}(M_1)\}$ be a $(G, M_1)$-family, and let $c_P(\lambda) = c_{P_1}(\lambda)$ for $P \in \mathcal{P}(M)$, $\lambda \in i \mathfrak{a}_M^*$ and any $P_1 \in \mathcal{P}(M_1)$ contained in $P$. This is a $(G, M)$-family, and
$$c_M = \sum_{L \in \mathcal{L}(M_1)} d_{M_1}^G(M, L) \, c_{M_1}^{Q_L},$$
where $c_{M_1}^{Q_L}$ is the value at $M_1$ of the $(L, M_1)$-family obtained from $c$ and $Q_L$.

**Proposition 5.1.8 (the descent formula).** Let $M_1 \subset M$ be elements of $\mathcal{L}$, and let $\gamma \in M_1(F_S)$ be semisimple with $G_\gamma \subset M_1$. Then for $f \in C_c^\infty(G(F_S))$,
$$J_M(\gamma, f) = \sum_{L \in \mathcal{L}(M_1)} d_{M_1}^G(M, L) \, J_{M_1}^L(\gamma, f_{Q_L}).$$

Lean: not stated yet

*Proof.* For $P \in \mathcal{P}(M)$ and $P_1 \in \mathcal{P}(M_1)$ with $P_1 \subset P$, the point $H_P(x)$ is the projection of $H_{P_1}(x)$ onto $\mathfrak{a}_M$. So $v_P(\lambda, x) = v_{P_1}(\lambda, x)$ for $\lambda \in i \mathfrak{a}_M^*$, and the $(G, M)$-family $\{v_P(\lambda, x)\}$ is obtained from the $(G, M_1)$-family $\{v_{P_1}(\lambda, x)\}$ as in the descent formula. Hence
$$v_M(x) = \sum_{L \in \mathcal{L}(M_1)} d_{M_1}^G(M, L) \, v_{M_1}^{Q_L}(x).$$
For $x = m n k$ with $m \in L(F_S)$, $n \in N_{Q_L}(F_S)$ and $k \in K_S$, and for $R \in \mathcal{P}^L(M_1)$, we have $H_{R N_{Q_L}}(x) = H_R(m)$. So $v_{M_1}^{Q_L}(x) = v_{M_1}^L(m)$ is the weight function of $L$. Insert this in Definition 5.1.4, and compute the integral over $G_\gamma(F_S) \backslash G(F_S)$ in the coordinates $x = m n k$ for the parabolic subgroup $Q_L$, exactly as in the proof of Proposition 5.1.7. Since $G_\gamma \subset M_1 \subset L$, this gives
$$|D^G(\gamma)|^{1/2} \int_{G_\gamma(F_S) \backslash G(F_S)} f(x^{-1} \gamma x) \, v_{M_1}^{Q_L}(x) \, dx = |D^L(\gamma)|^{1/2} \int_{G_\gamma(F_S) \backslash L(F_S)} f_{Q_L}(m^{-1} \gamma m) \, v_{M_1}^L(m) \, dm,$$
which is $J_{M_1}^L(\gamma, f_{Q_L})$. $\square$

Two cases are worth noting. If $M = M_1$, then $d_{M}^G(M, L) \ne 0$ only for $L = G$, and the formula is a tautology. If $M = G$, then $d_{M_1}^G(G, L) \ne 0$ only for $L = M_1$, with $d = 1$, and the formula is Proposition 5.1.7. In general the coefficient $d_{M_1}^G(M, L)$ vanishes unless $\dim \mathfrak{a}_L^G = \dim \mathfrak{a}_{M_1}^M$, so that $L$ and $M$ are complementary above $M_1$.

**Remark 5.1.9 (the spectral side).** The spectral side has the same defect. The terms of Theorem 5.1.3 with $M \ne G$ contain the operators $\mathcal{M}_L(P, \lambda)$, which are built from the logarithmic derivatives of the intertwining operators $M_{Q|P}(\lambda)$. These derivatives are not intertwining operators, because the derivative of the induced representation $\rho_P(\lambda, y)$ in $\lambda$ is multiplication by the function $H_P(k y)$ on $K$, which depends on $K$. For $PGL_2$ this was explained in Remark 3.6.2, and Section 5.4 computes it exactly. Arthur's method for the spectral side is to factor the global intertwining operators into a scalar normalizing factor and a product of local normalized operators, as in Proposition 3.6.3. The scalar part is invariant. The local part gives the weighted characters of Section 5.2. Their variance is described by a formula of the same shape as Proposition 5.1.5 (Proposition 5.2.5 below).

The three results above suggest the strategy of the next two sections. The variance of $J_M(\gamma, f)$ is a sum of terms indexed by $Q \in \mathcal{F}(M)$, each a weighted orbital integral on a smaller group $M_Q$ of the function $f_{Q, y}$. The variance of $J$ has the same form. If we can find, for each $L \in \mathcal{L}(M)$, a map $\phi_L$ from functions on $G$ to invariant objects on $L$ whose variance has the same form, then the difference $J_M(\gamma, f) - \sum_L (\cdots)(\phi_L(f))$ is invariant, provided the induction is set up correctly. Arthur's choice of $\phi_L$ is the map that sends $f$ to its weighted characters.
