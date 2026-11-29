---
title: Trace class operators
nodes: []
sources: []
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## Trace class operators

The operator $R(f)$ is a Hilbert-Schmidt operator for each $f \in C_c(G)$, but it need not have a trace. This section proves that $R(f)$ is a trace class operator with trace $\int_{\Gamma \backslash G} K_f(x, x) \, dx$ when $f$ is a finite sum of convolutions $g * h$ with $g, h \in C_c(G)$. On a Lie group every smooth $f$ with compact support is such a sum, by a theorem of Dixmier and Malliavin. We also give the older argument of Duflo and Labesse, which writes $f$ as a sum of two convolutions with the help of a parametrix of an elliptic operator. For $\mathbb{Z} \backslash \mathbb{R}$ the operator $R(f)$ has the eigenvalues $\hat f(n)$, and it is a trace class operator exactly when $\sum_n |\hat f(n)| < \infty$.

### Trace class operators

Let $H$ be a separable Hilbert space. For a bounded operator $T$ let $|T| = (T^* T)^{1/2}$. Then $T$ is a *trace class operator* if $\|T\|_1 = \sum_i \langle |T| e_i, e_i \rangle$ is finite for an orthonormal basis $(e_i)$. This sum does not depend on the basis.

**Proposition 1.4.1 (trace class and Hilbert-Schmidt operators).** Let $H$ be a separable Hilbert space.
1. The Hilbert-Schmidt operators form a Hilbert space for the inner product $\langle A, B \rangle_{HS} = \sum_i \langle A e_i, B e_i \rangle$, which does not depend on the orthonormal basis $(e_i)$.
2. If $T$ is a trace class operator, then $\sum_i \langle T e_i, e_i \rangle$ converges absolutely for every orthonormal basis and its value $\mathrm{tr}\, T$ does not depend on the basis. Also $|\mathrm{tr}\, T| \le \|T\|_1$, and $\mathrm{tr}(S T) = \mathrm{tr}(T S)$ for every bounded $S$.
3. If $A$ and $B$ are Hilbert-Schmidt operators, then $A B$ is a trace class operator, with $\|AB\|_1 \le \|A\|_{HS} \|B\|_{HS}$ and $\mathrm{tr}(A B) = \langle B, A^* \rangle_{HS}$.

Lean: not stated yet

These are standard facts, proved in Reed and Simon, *Methods of modern mathematical physics I*, Chapter VI. We note only the formula in part 3: $\mathrm{tr}(AB) = \sum_i \langle A B e_i, e_i \rangle = \sum_i \langle B e_i, A^* e_i \rangle$, and the last sum converges absolutely by the Cauchy-Schwarz inequality, since $\sum_i \|B e_i\|^2$ and $\sum_i \|A^* e_i\|^2$ are finite. For a normal trace class operator, $\|T\|_1$ is the sum of the absolute values of its eigenvalues, counted with multiplicity.

**Corollary 1.4.2 (traces of integral operators).** Let $(X, \mu)$ be as in Lemma 1.2.3, and let $a, b \in L^2(X \times X)$ with integral operators $T_a$ and $T_b$. Then $T_a T_b$ is a trace class operator, and
$$\mathrm{tr}(T_a T_b) = \int_X \int_X a(x, y) \, b(y, x) \, d\mu(y) \, d\mu(x).$$

Lean: not stated yet

*Proof.* By Lemma 1.2.3 the map $a \mapsto T_a$ is a linear isometry from $L^2(X \times X)$ to the Hilbert-Schmidt operators. By polarization it preserves the inner products. The adjoint $T_a^*$ is the integral operator with the kernel $a^*(x, y) = \overline{a(y, x)}$. So part 3 of Proposition 1.4.1 gives
$$\mathrm{tr}(T_a T_b) = \langle T_b, T_a^* \rangle_{HS} = \int_{X \times X} b(x, y) \overline{a^*(x, y)} \, d\mu \, d\mu = \int_{X \times X} b(x, y) \, a(y, x) \, d\mu(x) \, d\mu(y). \qquad \square$$

### Convolutions

**Proposition 1.4.3 (the trace of R(g * h)).** Let $G$ be unimodular, $\Gamma$ a uniform lattice and $f = \sum_{j=1}^r g_j * h_j$ with $g_j, h_j \in C_c(G)$. Then $R(f)$ is a trace class operator on $L^2(\Gamma \backslash G)$, and
$$\mathrm{tr}\, R(f) = \int_{\Gamma \backslash G} K_f(x, x) \, dx.$$

Lean: not stated yet

*Proof.* Both sides are linear in $f$, so we may assume $f = g * h$. By Lemma 1.2.1, $R(f) = R(g) R(h)$, and by Corollary 1.2.4 both factors are Hilbert-Schmidt operators. So $R(f)$ is a trace class operator by Proposition 1.4.1, and Corollary 1.4.2 gives
$$\mathrm{tr}\, R(f) = \int_{\Gamma \backslash G} \int_{\Gamma \backslash G} K_g(x, y) K_h(y, x) \, dy \, dx.$$
We show that $\int_{\Gamma \backslash G} K_g(x, y) K_h(y, z) \, dy = K_f(x, z)$ for all $x, z \in G$. The function $y \mapsto K_h(y, z)$ is left invariant under $\Gamma$. So Proposition 1.1.6, applied to $y \mapsto g(x^{-1} y) K_h(y, z)$, gives
$$\int_{\Gamma \backslash G} \sum_{\gamma \in \Gamma} g(x^{-1} \gamma y) K_h(y, z) \, dy = \int_G g(x^{-1} y) K_h(y, z) \, dy = \sum_{\delta \in \Gamma} \int_G g(x^{-1} y) h(y^{-1} \delta z) \, dy.$$
The exchange of the sum and the integral is allowed, because for $y$ in the compact set $x \, \mathrm{supp}(g)$ only finitely many $\delta$ give a nonzero term. The substitution $y \mapsto x y$ turns the last integral into $\int_G g(y) h(y^{-1} x^{-1} \delta z) \, dy = (g * h)(x^{-1} \delta z)$. Summing over $\delta$ gives $K_f(x, z)$. With $z = x$ and the previous formula we obtain the claim. $\square$

The trace of $R(f)$ is thus the left side of Theorem 1.3.5. The hypothesis on $f$ cannot be dropped, as the next example shows.

**Example 1.4.4 (an operator R(f) without a trace).** Let $G = \mathbb{R}$ and $\Gamma = \mathbb{Z}$. For $f \in C_c(\mathbb{R})$ and $e_n(x) = e^{2\pi i n x}$ we have $R(f) e_n = \hat f(-n) e_n$. So $R(f)$ is a normal operator, and it is a trace class operator if and only if $\sum_n |\hat f(n)| < \infty$. Now $\hat f(n) = \int_0^1 (P f)(x) e^{-2\pi i n x} \, dx$ is the $n$-th Fourier coefficient of the periodization $P f(x) = \sum_m f(x + m)$, and every continuous function $u$ on $\mathbb{Z} \backslash \mathbb{R}$ is of the form $P f$, with $f = \phi u$ for a Bruhat function $\phi$. There are continuous functions $u$ on the circle with $\sum_n |\hat u(n)| = \infty$ (Exercise 4). For the corresponding $f$, the operator $R(f)$ is not a trace class operator. On the other hand, if $f$ is of class $C^2$, then $|\hat f(n)| \le C n^{-2}$ by two integrations by parts, and $R(f)$ is a trace class operator.

### Smooth functions on Lie groups

Let $G$ be a Lie group of dimension $n$, with Lie algebra $\mathfrak{g}$. For $X \in \mathfrak{g}$ and a function $u$ of class $C^1$ on $G$ we put
$$(X u)(x) = \frac{d}{dt} u(x \exp(t X)) \Big|_{t = 0}, \qquad (X' u)(x) = \frac{d}{dt} u(\exp(t X) x) \Big|_{t = 0}.$$
The operator $X$ is the left invariant vector field with value $X$ at $1$, and $X'$ is the right invariant one.

**Theorem 1.4.5 (Dixmier and Malliavin).** Let $G$ be a Lie group. Every $f \in C_c^\infty(G)$ is a finite sum $f = \sum_{j=1}^r g_j * h_j$ with $g_j, h_j \in C_c^\infty(G)$.

Lean: not stated yet

This is a special case of the theorem of Dixmier and Malliavin (Bull. Sci. Math. 102, 1978) on smooth vectors: for a representation $\pi$ of $G$ on a Fréchet space, every smooth vector is a finite sum of vectors $\pi(g_j) v_j$ with $g_j \in C_c^\infty(G)$ and $v_j$ smooth. Applied to the left regular representation on $C_c^\infty(G)$, it gives Theorem 1.4.5. The proof is delicate. In one variable it writes the Dirac measure at $0$ as the sum of a smooth function with compact support and of an operator of infinite order $\sum_k a_k (d/dt)^{2k}$ applied to a smooth function with compact support, where the coefficients $a_k$ may be chosen to decrease as fast as one wishes. The general case follows by applying this along one-parameter subgroups.

**Corollary 1.4.6.** Let $G$ be a unimodular Lie group, $\Gamma$ a uniform lattice and $f \in C_c^\infty(G)$. Then $R(f)$ is a trace class operator on $L^2(\Gamma \backslash G)$, and $\mathrm{tr}\, R(f) = \int_{\Gamma \backslash G} K_f(x, x) \, dx$.

Lean: not stated yet

*Proof.* Combine Theorem 1.4.5 with Proposition 1.4.3. $\square$

For the trace formula one needs much less than Theorem 1.4.5: it suffices that $f$ is a finite sum of convolutions of continuous functions. This weaker statement has an elementary proof, which we now give. It also shows that $f \in C_c^{k}(G)$ suffices for $k$ large.

**Lemma 1.4.7 (moving derivatives across a convolution).** Let $G$ be a unimodular Lie group, $X \in \mathfrak{g}$, and let $f, u \in C_c^1(G)$. Then $f * (X' u) = (X f) * u$.

Lean: not stated yet

*Proof.* We have $(f * u(\exp(tX) \cdot))(x) = \int_G f(y) u(\exp(t X) y^{-1} x) \, dy$. Put $y = w \exp(t X)$, so that $\exp(t X) y^{-1} = w^{-1}$. The Haar measure is right invariant, so the integral is $\int_G f(w \exp(tX)) u(w^{-1} x) \, dw$. Differentiate at $t = 0$ under the integral sign. $\square$

The same computation holds when $u$ is a distribution with compact support, if $f * u$ is read in the sense of distributions. Let $X_1, \ldots, X_n$ be a basis of $\mathfrak{g}$, and put
$$D = 1 - \sum_{i=1}^n X_i^2, \qquad D' = 1 - \sum_{i=1}^n X_i'^2.$$
The vector fields $X'_1, \ldots, X'_n$ form a frame of the tangent bundle of $G$, so $D'$ is an elliptic operator of order $2$ with smooth coefficients, and $D'^m$ is elliptic of order $2m$. By Lemma 1.4.7, applied $2m$ times, $f * (D'^m u) = (D^m f) * u$.

**Lemma 1.4.8 (a parametrix).** Let $m$ be an integer with $2m > n$. There are a continuous function $E$ on $G$ with compact support and a function $\eta \in C_c^\infty(G)$ such that $D'^m E = \delta_1 + \eta$ in the sense of distributions, where $\delta_1$ is the Dirac measure at $1$.

Lean: not stated yet

*Proof sketch.* The elliptic operator $D'^m$ has a parametrix near $1$: a distribution $E_0$ on a neighbourhood of $1$ with $D'^m E_0 - \delta_1$ smooth. The distribution $E_0$ is smooth away from $1$, and near $1$ it behaves like $|x|^{2m - n}$ in local coordinates, with a factor $\log |x|$ when $2m - n$ is even. So it is continuous when $2m > n$. This is the theory of pseudodifferential operators, see Hörmander, *The analysis of linear partial differential operators III*, Chapter 18. Let $\chi \in C_c^\infty(G)$ be equal to $1$ near $1$ and supported in the domain of $E_0$, and put $E = \chi E_0$. Then $D'^m E - \delta_1$ is $\chi (D'^m E_0 - \delta_1)$ plus terms that involve the derivatives of $\chi$. These vanish near $1$, where $\chi = 1$, and away from $1$ the distribution $E_0$ is smooth. So $\eta = D'^m E - \delta_1$ lies in $C_c^\infty(G)$. $\square$

**Proposition 1.4.9 (Duflo and Labesse).** Let $G$ be a unimodular Lie group of dimension $n$, let $2m > n$, and let $E$ and $\eta$ be as in Lemma 1.4.8. Every $f \in C_c^{2m}(G)$ satisfies
$$f = (D^m f) * E - f * \eta,$$
a sum of two convolutions of functions in $C_c(G)$. So for every uniform lattice $\Gamma$ the operator $R(f)$ is a trace class operator on $L^2(\Gamma \backslash G)$, with trace $\int_{\Gamma \backslash G} K_f(x, x) \, dx$.

Lean: not stated yet

*Proof.* We have $f * \delta_1 = f$. By Lemma 1.4.8 and the distribution form of Lemma 1.4.7,
$$f = f * (D'^m E - \eta) = (D^m f) * E - f * \eta.$$
The functions $D^m f$, $E$, $f$ and $\eta$ are continuous with compact support. Apply Proposition 1.4.3. $\square$

Duflo and Labesse used this argument in their paper on the Selberg trace formula (Ann. Sci. École Norm. Sup. 4, 1971), and Arthur's Clay notes, Section 1, explain the trace class property in the same way, by a factorization of $f$ into convolutions. The parametrix plays the role of an inverse of $D^m$: on $L^2(\Gamma \backslash G)$ the operator $D^m$ becomes $1 + \Delta$ raised to the power $m$ for a Laplace operator $\Delta \ge 0$ of the compact manifold $\Gamma \backslash G$, and the inverse of $(1 + \Delta)^m$ is a trace class operator when $2m > n$, by Weyl's law for $\Gamma \backslash G$.

**Remark 1.4.10 (totally disconnected and adelic groups).** Let $G$ be a totally disconnected unimodular group, for example a $p$-adic group, and let $f$ be a locally constant function with compact support. Then $f$ is right invariant under a compact open subgroup $U$, and $f = f * e_U$ with $e_U = \mathrm{vol}(U)^{-1} \mathbf{1}_U$. So $R(f) = R(f) R(e_U)$ is a trace class operator, and $R(e_U)$ is the orthogonal projection onto the $U$-invariant vectors. For an adelic group $G = G_\infty \times G_f$, a smooth function with compact support is a finite sum of functions $f_\infty \otimes f_f$ with $f_\infty \in C_c^\infty(G_\infty)$ and $f_f$ locally constant with compact support. Theorem 1.4.5 for $f_\infty$ and the identity $f_f = f_f * e_U$ write each such function as a finite sum of convolutions. So the trace formula of Section 1.5 holds for these functions, for example in the setting of Remark 1.1.13.
