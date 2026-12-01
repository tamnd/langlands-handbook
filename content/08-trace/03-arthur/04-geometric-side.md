---
title: The geometric side
nodes: []
sources: [JL70, CF67]
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## The geometric side

This section computes $J_o^T(f) = \int_{X_G} k_o^T(x) \, dx$ for each class $o \in \mathcal{O}$ of Definition 3.3.4. The elliptic classes give orbital integrals, as in Chapter 2. A hyperbolic class gives $2T$ times an orbital integral plus a weighted orbital integral, with a weight $v(x)$ that measures the length of a segment. The unipotent class gives the identity term, $T$ times a constant term of $f$, and the constant term of the Laurent expansion of a Tate zeta integral at $s = 1$. In each case $J_o^T(f)$ is a polynomial of degree at most one in $T$. Throughout, $f \in C_c^\infty(G(\mathbb{A}))$ and $T \ge T_f$, with $T_f$ as in Theorem 3.3.5.

### Elliptic classes

**Proposition 3.4.1 (elliptic terms).** Let $o$ be the class of a regular elliptic element $\gamma \in G(F)$, with centralizer $G_\gamma$. Then
$$J_o^T(f) = \mathrm{vol}(G_\gamma(F) \backslash G_\gamma(\mathbb{A})) \, O_\gamma(f), \qquad O_\gamma(f) = \int_{G_\gamma(\mathbb{A}) \backslash G(\mathbb{A})} f(x^{-1} \gamma x) \, dx,$$
and only finitely many elliptic classes give a nonzero term.

Lean: not stated yet

*Proof.* For an elliptic class $k_o^T(x) = K_o(x, x)$, since $o \cap T(F)$ is empty. By Step 1 of the proof of Theorem 3.3.5, $K_o(x, x) = 0$ if $H_{\max}(x) > T_f$, so $K_o(\cdot, \cdot)$ has compact support on the diagonal. The computation is then the one of the proof of Theorem 2.3.6. The finiteness is Lemma 2.3.5. $\square$

The torus $G_\gamma$ is the image in $G$ of $E^\times$, for the quadratic extension $E = F(\gamma)$, possibly extended by an element of order $2$ when the trace of a lift of $\gamma$ is $0$. In that case $\gamma^2$ is a scalar, and the class of $\gamma$ is counted with the centralizer of $\gamma$ in $G(F)$, which contains $E^\times / F^\times$ with index $2$. The volume is finite because $E^\times \mathbb{A}^\times \backslash \mathbb{A}_E^\times$ is compact.

### Hyperbolic classes

Let $\alpha \in F^\times$ with $\alpha \ne 1$, and let $o = o_\alpha$. The centralizer of $m(\alpha)$ in $G(F)$ is $T(F)$ if $\alpha \ne -1$. If $\alpha = -1$, the element $w$ also commutes with $m(-1)$ in $G$, and the centralizer is the normalizer $T(F) \cup w T(F)$ of $T(F)$. Put $\iota_\alpha = 2$ if $\alpha = -1$ and $\iota_\alpha = 1$ otherwise. Then each element of $o_\alpha$ is $\gamma^{-1} m(\alpha) \gamma$ for exactly $\iota_\alpha$ cosets $T(F) \gamma$ in $T(F) \backslash G(F)$, so
$$K_o(x, x) = \frac{1}{\iota_\alpha} \sum_{\gamma \in T(F) \backslash G(F)} f(x^{-1} \gamma^{-1} m(\alpha) \gamma x).$$

**Definition 3.4.2 (the weight and the weighted orbital integral).** For $x \in G(\mathbb{A})$ put $v(x) = -H(x) - H(w x)$. For $\alpha \in F^\times$ with $\alpha \ne 1$ put
$$O_\alpha(f) = \int_{T(\mathbb{A}) \backslash G(\mathbb{A})} f(x^{-1} m(\alpha) x) \, dx, \qquad J_\alpha(f) = \int_{T(\mathbb{A}) \backslash G(\mathbb{A})} f(x^{-1} m(\alpha) x) \, v(x) \, dx.$$
The measure on $T(\mathbb{A}) \backslash G(\mathbb{A})$ is $du \, dk$ in the coordinates $x = n(u) k$. This is the quotient of $dx$ by $d^\times a$, because $n(u) m(a) = m(a) n(u/a)$ turns the measure $|a|^{-1} du \, d^\times a \, dk$ into $du' \, d^\times a \, dk$ in the coordinates $m(a) n(u') k$.

By Lemma 3.1.2, part 1, applied to $\gamma = w$, we have $v(x) \ge 0$. The integral $J_\alpha(f)$ is the *weighted orbital integral*. The next lemma moves the truncation from the constant term to the conjugacy class.

**Lemma 3.4.3 (rearranging the hyperbolic term).** Let $o = o_\alpha$ and put
$$\tilde k_o^T(x) = \frac{1}{\iota_\alpha} \sum_{\gamma \in T(F) \backslash G(F)} f(x^{-1} \gamma^{-1} m(\alpha) \gamma x) \Big( 1 - \hat \tau(H(\gamma x) - T) - \hat \tau(H(w \gamma x) - T) \Big).$$
Then $k_o^T - \tilde k_o^T$ is integrable on $X_G$, with integral $0$.

Lean: not stated yet

This is the case of $PGL_2$ of Theorem 11.1 of Arthur's notes, where the modified kernel $\tilde k_o^T$ is defined for a general group.

*Proof.* In the sum with $\hat \tau(H(w \gamma x) - T)$ replace $\gamma$ by $w \gamma$, which permutes $T(F) \backslash G(F)$. Since $w m(\alpha) w = m(\alpha^{-1})$, the two sums with $\hat \tau$ together become
$$\frac{1}{\iota_\alpha} \sum_{\beta \in \{\alpha, \alpha^{-1}\}} \sum_{\gamma \in T(F) \backslash G(F)} f(x^{-1} \gamma^{-1} m(\beta) \gamma x) \, \hat \tau(H(\gamma x) - T) = \sum_{\beta \in o \cap T(F)} \sum_{\gamma} f(x^{-1} \gamma^{-1} m(\beta) \gamma x) \, \hat \tau(H(\gamma x) - T).$$
The second form holds in both cases: if $\alpha \ne -1$ then $\iota_\alpha = 1$ and $o \cap T(F)$ has two elements, and if $\alpha = -1$ then $\iota_\alpha = 2$ and the two values of $\beta$ coincide. Write $\gamma = n(\xi) \delta$ with $\delta \in B(F) \backslash G(F)$ and $\xi \in F$, using $T(F) \backslash B(F) \cong N(F)$. Since $n(-\xi) m(\beta) n(\xi) = m(\beta) n(c_\beta \xi)$ with $c_\beta = 1 - \beta^{-1}$, we get
$$k_o^T(x) - \tilde k_o^T(x) = \sum_{\beta} \sum_{\delta} \hat \tau(H(\delta x) - T) \, D_\beta(\delta x), \qquad D_\beta(y) = \sum_{\xi \in F} f(y^{-1} m(\beta) n(c_\beta \xi) y) - \int_\mathbb{A} f(y^{-1} m(\beta) n(u) y) \, du.$$
Unfold the sum over $\delta$, and write $y = n(u_0) m(a) k$. As in Step 2 of the proof of Theorem 3.3.5, $D_\beta(y) = \sum_{\xi} \Phi_{k, \beta}(c_\beta(\xi + u_0)/a) - |a| \hat \Phi_{k, \beta}(0)$. The Poisson summation formula, with $|c_\beta|_\mathbb{A} = 1$, bounds $|D_\beta(y)|$ by $|a| \sum_{\eta \in F^\times} |\hat \Phi_{k, \beta}(a \eta / c_\beta)|$, and Step 3 of that proof shows that this bound is integrable over $H(y) > T$. So $k_o^T - \tilde k_o^T$ is integrable, and we may integrate over $u_0 \in F \backslash \mathbb{A}$ first. Folding the sum over $\xi$ with the integral over $u_0$ gives $\int_\mathbb{A} \Phi_{k, \beta}(c_\beta u / a) \, du = |c_\beta|_\mathbb{A}^{-1} |a| \hat \Phi_{k, \beta}(0) = |a| \hat \Phi_{k, \beta}(0)$, by the product formula. So the integral over $u_0$ of $D_\beta(y)$ is $0$ for each $a$ and $k$. $\square$

**Theorem 3.4.4 (hyperbolic terms).** Let $o = o_\alpha$ with $\alpha \ne 1$. Then
$$J_o^T(f) = \frac{1}{\iota_\alpha} \big( 2T \, O_\alpha(f) + J_\alpha(f) \big),$$
and both integrals converge absolutely.

Lean: not stated yet

*Proof.* By Lemma 3.4.3, $J_o^T(f) = \int_{X_G} \tilde k_o^T(x) \, dx$. Unfold the sum over $T(F) \backslash G(F)$ and write $x = m(b) y$ with $b \in F^\times \backslash \mathbb{A}^\times$ and $y \in T(\mathbb{A}) \backslash G(\mathbb{A})$. The value $f(y^{-1} m(\alpha) y)$ does not depend on $b$, since $T$ is commutative. By Lemma 3.1.1, $H(m(b) y) = \log|b| + H(y)$ and $H(w m(b) y) = H(m(b^{-1}) w y) = -\log|b| + H(w y)$. So the bracket in $\tilde k_o^T$ is
$$1 - \hat \tau(\log|b| + H(y) - T) - \hat \tau(H(w y) - T - \log|b|).$$
The two sets where the $\hat \tau$ are $1$ are disjoint: if both held, then $T - H(y) < \log|b| < H(wy) - T$, so $2T < H(y) + H(wy) \le 0$, which is false since $T \ge 0$. So the bracket is the characteristic function of the set $H(w y) - T \le \log|b| \le T - H(y)$, an interval in $\log|b|$ of length $2T - H(y) - H(wy) = 2T + v(y) \ge 0$. The measure $d^\times b$ on $F^\times \backslash \mathbb{A}^\times$ is the product of the measure of total mass $1$ on $F^\times \backslash \mathbb{A}^1$ and $dt/t$ on $\mathbb{R}_{>0}$, so the integral of the bracket over $b$ is $2T + v(y)$. The integrand is now nonnegative up to the factor $f$, and it remains to see that $\int |f(y^{-1} m(\alpha) y)| (2T + v(y)) \, dy$ is finite. In the coordinates $y = n(u) k$ we have $y^{-1} m(\alpha) y = k^{-1} m(\alpha) n(c_\alpha u) k$, so the integrand vanishes unless $c_\alpha u$ lies in a compact subset of $\mathbb{A}$. On such a set $v(n(u) k) = v(n(u))$ is bounded, by Proposition 3.4.5 below. $\square$

**Proposition 3.4.5 (the weight and the orbital integrals).** Let $\alpha \in F^\times$, $\alpha \ne 1$.
1. The function $v$ is invariant under $T(\mathbb{A})$ on the left and under $K$ on the right, and $v(n(u)) = \sum_v \lambda_v(u_v)$ with
$$\lambda_v(u) = 2 \log \max(1, |u|_v) \ (v \text{ finite}), \qquad \lambda_v(u) = \log(1 + u^2) \ (v \text{ real}), \qquad \lambda_v(u) = 2 \log(1 + |u|^2) \ (v \text{ complex}).$$
2. Let $f_B(a) = |a|^{1/2} \int_K \int_{N(\mathbb{A})} f(k^{-1} m(a) n k) \, dn \, dk$ for $a \in \mathbb{A}^\times$. Then $O_\alpha(f) = f_B(\alpha)$.
3. $O_{\alpha^{-1}}(f) = O_\alpha(f)$ and $J_{\alpha^{-1}}(f) = J_\alpha(f)$.
4. If $f = \bigotimes_v f_v$, then
$$J_\alpha(f) = \sum_v J_\alpha(f_v) \prod_{w \ne v} O_\alpha(f_w),$$
where $O_\alpha(f_v)$ and $J_\alpha(f_v)$ are the local integrals over $T(F_v) \backslash G(F_v)$, the second with the weight $\lambda_v$ extended to $T(F_v) \backslash G(F_v) / K_v$. Almost all local factors $O_\alpha(f_w)$ are $1$, and almost all $J_\alpha(f_v)$ are $0$.

Lean: not stated yet

*Proof.* For part 1, $v(m(b) x) = -\log|b| - H(x) + \log|b| - H(wx) = v(x)$ by the computation in the proof of Theorem 3.4.4, and $v(xk) = v(x)$ since $H$ is right $K$-invariant. Every element of $T(\mathbb{A}) \backslash G(\mathbb{A}) / K$ is represented by some $n(u)$, and $v(n(u)) = -H(w n(u))$ since $H(n(u)) = 0$. The table after Lemma 3.1.1 gives $\lambda_v$. For part 2, $n(-u) m(\alpha) n(u) = m(\alpha) n(c_\alpha u)$, so
$$O_\alpha(f) = \int_K \int_\mathbb{A} f(k^{-1} m(\alpha) n(c_\alpha u) k) \, du \, dk = |c_\alpha|_\mathbb{A}^{-1} \int_K \int_\mathbb{A} f(k^{-1} m(\alpha) n(u) k) \, du \, dk = f_B(\alpha),$$
since $|c_\alpha|_\mathbb{A} = |\alpha|_\mathbb{A} = 1$. For part 3 substitute $x \mapsto w x$, which preserves the measure on $T(\mathbb{A}) \backslash G(\mathbb{A})$. It changes $m(\alpha)$ into $m(\alpha^{-1})$ and leaves $v$ unchanged, since $w^2 = 1$. For part 4, write the global integral over $T(\mathbb{A}) \backslash G(\mathbb{A})$ as a product of local integrals. The weight is the sum of the local weights, so the integral of the product against the sum is the sum of the integrals in which one factor carries the weight. At a place $v$ where $f_v$ is the characteristic function of $K_v$, $|\alpha|_v = |1 - \alpha|_v = 1$ and $v$ is unramified, the local orbital integral is $1$ and the local weighted integral is $0$, because then $c_\alpha u \in \mathcal{O}_v$ forces $u \in \mathcal{O}_v$, where $\lambda_v(u) = 0$. $\square$

The function $f_B$ is, up to the factor $|a|^{1/2}$, the constant term of $f$ along $B$ averaged over $K$. It is the global analogue of the Abel transform of Section 1.7, and it controls the traces of $f$ on induced representations: by Lemma 3.5.1 below, $\mathrm{tr} \, I(\mu, s, f)$ is the Mellin transform of $f_B$. The number $v(x)$ has a geometric meaning, as in Arthur's notes, Section 10. The two points $-H(x)$ and $H(wx)$ of the line $\mathfrak{a}_B \cong \mathbb{R}$ are the projections of $x$ attached to the two Borel subgroups $B$ and $w B w$ that contain $T$, and $v(x)$ is the length of the segment between them. For $F = \mathbb{Q}$ and $x = n(u)$ with $u \in \mathbb{R}$, the archimedean part of $v(x)$ is $\log(1 + u^2) = 2 \log |u + i|$.

### The unipotent class

Let $\varphi(u) = \int_K f(k^{-1} n(u) k) \, dk$ for $u \in \mathbb{A}$. This is a finite sum of Schwartz-Bruhat functions on $\mathbb{A}$, and its Fourier transform at $0$ is $\hat \varphi(0) = \int_\mathbb{A} \varphi(u) \, du = f_B(1)$. Let
$$Z(\varphi, s) = \int_{\mathbb{A}^\times} \varphi(a) |a|^s \, d^\times a$$
be its Tate zeta integral, with our measure $d^\times a$. By Theorem 5.4.7 of Volume 3, divided by $\kappa$, it converges for $\mathrm{Re}(s) > 1$ and has a meromorphic continuation with a simple pole at $s = 1$ of residue $\hat \varphi(0)$.

**Theorem 3.4.6 (the unipotent term).** Let $o = o_{\mathrm{unip}}$. Then
$$J_o^T(f) = \mathrm{vol}(X_G) f(1) + I_0(f) + T f_B(1), \qquad I_0(f) = \lim_{s \to 1} \Big( Z(\varphi, s) - \frac{\hat \varphi(0)}{s - 1} \Big).$$

Lean: not stated yet

*Proof.* The centralizer of $n(1)$ in $G(F)$ is $N(F)$, and $m(a)^{-1} n(u) m(a) = n(u/a)$. So the elements of $o \smallsetminus \{1\}$ are the elements $\delta^{-1} n(\xi) \delta$ with $\delta \in B(F) \backslash G(F)$ and $\xi \in F^\times$, each once. Since $o \cap T(F) = \{1\}$,
$$k_o^T(x) = f(1) + \sum_{\delta \in B(F) \backslash G(F)} g(\delta x), \qquad g(y) = \sum_{\xi \in F^\times} f(y^{-1} n(\xi) y) - \hat \tau(H(y) - T) \int_\mathbb{A} f(y^{-1} n(u) y) \, du.$$
For $y = n(u_0) m(a) k$ we have $y^{-1} n(\xi) y = k^{-1} n(\xi/a) k$, so $g(y)$ depends only on $a$ and $k$. Integrated over $k$, it is $\sum_{\xi \in F^\times} \varphi(\xi/a) - \hat \tau(\log|a| - T) |a| \hat \varphi(0)$. We first show that $\int_{B(F) \backslash G(\mathbb{A})} |g(y)| \, dy$ is finite, with the measure $|a|^{-1} du_0 \, d^\times a \, dk$. Replace $a$ by $a^{-1}$. Up to the average over $k$, which we may take inside the absolute value at the end, we must bound
$$\int_{F^\times \backslash \mathbb{A}^\times} \Big| \sum_{\xi \in F^\times} \varphi_k(\xi a) |a| - \mathbf{1}(|a| < e^{-T}) \, \hat \varphi_k(0) \Big| \, d^\times a,$$
where $\varphi_k(u) = f(k^{-1} n(u) k)$. For $|a| \ge 1$ the indicator is $0$ (as $T \ge 0$), and the integral of $\sum_\xi |\varphi_k(\xi a)| |a|$ over $|a| \ge 1$ unfolds to $\int_{|a| \ge 1} |\varphi_k(a)| |a| \, d^\times a < \infty$. For $|a| < 1$ the Poisson summation formula gives
$$\sum_{\xi \in F^\times} \varphi_k(\xi a) |a| = \hat \varphi_k(0) + \sum_{\eta \in F^\times} \hat \varphi_k(\eta / a) - |a| \varphi_k(0).$$
The integrand becomes $\hat \varphi_k(0) \mathbf{1}(e^{-T} \le |a| < 1) + \sum_{\eta \ne 0} \hat \varphi_k(\eta/a) - |a| \varphi_k(0)$, and each term is integrable over $|a| < 1$. These bounds are uniform in $k$. So the unfolding is allowed, and $J_o^T(f) = \mathrm{vol}(X_G) f(1) + I(T)$ with
$$I(T) = \int_{|a| \ge 1} \sum_{\xi \in F^\times} \varphi(\xi a) |a| \, d^\times a + T \hat \varphi(0) + \int_{|a| < 1} \Big( \sum_{\eta \in F^\times} \hat \varphi(\eta / a) - |a| \varphi(0) \Big) d^\times a,$$
since $\int_{e^{-T} \le |a| < 1} d^\times a = T$. Tate's proof of the continuation (Volume 3, Theorem 5.4.7) splits $Z(\varphi, s)$ in the same way:
$$Z(\varphi, s) = \int_{|a| \ge 1} \sum_{\xi \in F^\times} \varphi(\xi a) |a|^s \, d^\times a + \int_{|a| < 1} \Big( \sum_{\eta \in F^\times} \hat \varphi(\eta/a) |a|^{s - 1} - |a|^s \varphi(0) \Big) d^\times a + \frac{\hat \varphi(0)}{s - 1}.$$
The first two integrals are holomorphic near $s = 1$, and at $s = 1$ they are the two integrals in $I(T)$. Hence $I(T) = I_0(f) + T \hat \varphi(0)$, and $\hat \varphi(0) = f_B(1)$. $\square$

The constant $I_0(f)$ is not a local object. For $f = \bigotimes_v f_v$ and a finite set $S$ of places outside of which $f_v = \mathbf{1}_{K_v}$ and $F_v$ is unramified over $\mathbb{Q}_p$, the zeta integral is $Z(\varphi, s) = \kappa^{-1} \zeta_F^S(s) \prod_{v \in S} Z_v(\varphi_v, s)$ for a factorizable $\varphi$, and $I_0(f)$ involves the residue and the constant term of $\zeta_F^S(s)$ at $s = 1$ together with the values and derivatives of the local zeta integrals $Z_v(\varphi_v, s)$ at $s = 1$. This is the "Laurent expansion of $\zeta_F$" mentioned in the sketch of Theorem 2.3.8. In Arthur's general theory the unipotent terms are weighted orbital integrals of unipotent elements, with coefficients that are not determined by local data; see Arthur's notes, Section 19, and Exercise 7 of Section 3.8 for $F = \mathbb{Q}$.

### The polynomial

**Theorem 3.4.7 (the geometric side).** For $T \ge T_f$,
$$J^T(f) = J(f) + T \sum_{\alpha \in F^\times} f_B(\alpha),$$
with
$$J(f) = \mathrm{vol}(X_G) f(1) + \sum_{\{\gamma\} \ \mathrm{ell}} \mathrm{vol}(G_\gamma(F) \backslash G_\gamma(\mathbb{A})) \, O_\gamma(f) + \frac12 \sum_{\alpha \in F^\times, \, \alpha \ne 1} J_\alpha(f) + I_0(f).$$
The sums have finitely many nonzero terms.

Lean: not stated yet

*Proof.* Add Proposition 3.4.1, Theorem 3.4.4 and Theorem 3.4.6. The hyperbolic classes are the sets $o_\alpha = o_{\alpha^{-1}}$. A class with $\alpha \ne \pm 1$ contributes $2T f_B(\alpha) + J_\alpha(f)$, which by part 3 of Proposition 3.4.5 is $T(f_B(\alpha) + f_B(\alpha^{-1})) + \frac12 (J_\alpha(f) + J_{\alpha^{-1}}(f))$. The class with $\alpha = -1$ contributes $T f_B(-1) + \frac12 J_{-1}(f)$. Summed over the classes, this gives $T \sum_{\alpha \ne 1} f_B(\alpha) + \frac12 \sum_{\alpha \ne 1} J_\alpha(f)$. The unipotent class adds $T f_B(1)$. The function $f_B$ has compact support in $\mathbb{A}^\times$, so only finitely many $\alpha \in F^\times$ contribute. $\square$

So $J^T(f)$ is a polynomial of degree at most one in $T$ for $T \ge T_f$. We use this polynomial to define $J^T(f)$ for all $T$, and we put $J(f) = J^0(f)$.

**Remark 3.4.8 (general groups).** For a general reductive group $G$ over $\mathbb{Q}$, Arthur proves that $J^T(f) = \sum_o J_o^T(f)$ is a polynomial in $T \in \mathfrak{a}_0$ of degree at most $\dim \mathfrak{a}_0$ (Arthur's notes, Theorem 9.1), and he defines $J(f)$ as its value at a canonical point $T_0$ that depends on $K$ (Arthur's notes, (9.4)). For $GL_n$ with the standard maximal compact subgroup, $T_0 = 0$, which agrees with our choice. The proof for general $G$ does not compute $J_o^T$ class by class as we did. It shows instead that $J^T$ satisfies a functional equation in $T$ that forces it to be a polynomial. The explicit formulas for the terms, as weighted orbital integrals with weights given by volumes of convex hulls, come later: Section 11 of Arthur's notes treats the classes of regular semisimple elements, and Section 19 the general classes, including the unipotent ones. For $PGL_2$ the convex hull is the segment of Proposition 3.4.5 and its volume is $v(x)$.
