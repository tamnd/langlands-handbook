---
title: The simple trace formula
nodes: []
sources: [JL70, BH06]
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## The simple trace formula

This section proves a trace formula for $PGL_2$ that has the shape of the formula of Chapter 1. The idea is to choose the test function so that the three problems of Section 2.1 do not occur. A local condition at one place makes the kernel cuspidal, so the operator only sees the cuspidal spectrum, which has a trace. A local condition at a second place removes all conjugacy classes except the regular elliptic ones, which have compact quotients of their centralizers. We prove this version in full, apart from the analytic facts about cusp forms in Theorem 2.1.6 and one fact about local orbital integrals. Then we state the stronger version of Arthur, which needs only the weaker local condition at two places and keeps the identity term. The comparison of Section 2.5 uses the version of Arthur.

### Two local conditions

Let $v$ be a place of $F$, and write $G_v = G(F_v) = PGL_2(F_v)$, with the subgroups $N_v$, $T_v$ and $K_v$. An element $\gamma \in G_v$ is *regular semisimple* if a lift of $\gamma$ to $GL_2(F_v)$ has two distinct eigenvalues. It is *split* if these eigenvalues are in $F_v$, and *regular elliptic* if they are not, so that the lift generates a quadratic field extension of $F_v$. The regular elliptic elements form an open subset $G_{v, \mathrm{ell}}$ of $G_v$, stable under conjugation. For a regular semisimple $\gamma$ with centralizer $G_{v, \gamma}$ and $f \in C_c^\infty(G_v)$, the orbital integral is
$$O_\gamma(f) = \int_{G_{v, \gamma} \backslash G_v} f(x^{-1}\gamma x) \, dx.$$
It converges, because the conjugacy class of a regular semisimple element is closed in $G_v$ and the map $G_{v, \gamma} \backslash G_v \to G_v$, $x \mapsto x^{-1}\gamma x$, is a homeomorphism onto it.

**Definition 2.3.1 (cuspidal functions).** Let $f_v \in C_c^\infty(G_v)$.
1. The function $f_v$ is *cuspidal* if $\int_{N_v} f_v(x n y) \, dn = 0$ for all $x, y \in G_v$.
2. The function $f_v$ has *vanishing hyperbolic orbital integrals* if $O_\gamma(f_v) = 0$ for every split regular semisimple $\gamma \in G_v$.
3. The function $f_v$ is *elliptic* if its support is contained in $G_{v, \mathrm{ell}}$.

An elliptic function has vanishing hyperbolic orbital integrals, since the conjugacy class of a split element does not meet $G_{v, \mathrm{ell}}$. Condition 1 is the strongest of the three, and Lemma 2.3.3 shows that it implies condition 2.

**Lemma 2.3.2 (cuspidal functions exist).** Let $v$ be finite, and let $(\pi, V)$ be a supercuspidal representation of $GL_2(F_v)$ with trivial central character, viewed as a representation of $G_v$. For $u \in V$ and $\lambda$ in the smooth dual, the matrix coefficient $f(g) = \lambda(\pi(g) u)$ is a cuspidal function in $C_c^\infty(G_v)$.

Lean: not stated yet

*Proof.* By Theorem 1.4.3 of Volume 6, $f$ has compact support modulo the center of $GL_2(F_v)$, that is, compact support on $G_v$. It is locally constant, because $u$ has an open stabilizer. For $x, y \in G_v$,
$$\int_{N_v} f(x n y) \, dn = \lambda\Big(\pi(x) \int_{N_v} \pi(n) \pi(y) u \, dn\Big),$$
where the integrand is a locally constant function of $n$ with compact support, so the integral is a finite sum. The Jacquet module $V_N$ is $0$, since $\pi$ is supercuspidal. So $w = \pi(y)u$ lies in $V(N)$, and a vector lies in $V(N)$ if and only if $\int_{N_0} \pi(n) w \, dn = 0$ for some compact open subgroup $N_0$ of $N_v$, and then also for every larger one ([BH06], Section 9.1, or Volume 6, Section 1.3). The integral over $N_v$ is the integral over a large enough $N_0$, so it is $0$.

**Lemma 2.3.3 (cuspidal functions and principal series).** Let $f_v \in C_c^\infty(G_v)$ be cuspidal.
1. For each split regular semisimple $\gamma$, $O_\gamma(f_v) = 0$.
2. For each character $\chi$ of $T_v$, the induced representation $\mathrm{Ind}_{B_v}^{G_v} \chi$ has $\mathrm{tr} \, \mathrm{Ind}(\chi)(f_v) = 0$. For each character $\eta$ of $F_v^\times$ with $\eta^2 = 1$, $\int_{G_v} f_v(g) \eta(\det g) \, dg = 0$.

Lean: not stated yet

*Proof.* For part 1, conjugate $\gamma$ into $T_v$, so $\gamma = \mathrm{diag}(a, b)$ with $a \neq b$. Its centralizer is $T_v$ (or contains $T_v$ with index $2$ when $a = -b$, which changes the integral by a factor $2$ and does not matter). By the Iwasawa decomposition $G_v = T_v N_v K_v$ we have $T_v \backslash G_v \cong N_v \times K_v$ as measure spaces, so
$$O_\gamma(f_v) = \int_{K_v} \int_{N_v} f_v(k^{-1} n^{-1} \gamma n k) \, dn \, dk.$$
A direct computation gives $n(x)^{-1} \gamma n(x) = \gamma \, n((1 - b/a)x)$. The change of variables $x \mapsto (1 - b/a)x$ has the modulus $|1 - b/a|_v$, so the inner integral is $|1 - b/a|_v^{-1} \int_{N_v} f_v(k^{-1}\gamma n k) \, dn$. This is $0$ by condition 1 of Definition 2.3.1 with $x = k^{-1}\gamma$ and $y = k$.

For part 2, the trace of $\mathrm{Ind}(\chi)(f_v)$ is the integral over the diagonal of its kernel on $B_v \backslash G_v \cong K_v$ modulo the center (Volume 6, Section 1.3), and it is
$$\int_{K_v} \int_{T_v} \int_{N_v} f_v(k^{-1} t n k) \, \chi(t) \delta_B^{1/2}(t) \, dn \, dt \, dk,$$
with the modulus character $\delta_B$. The integral over $N_v$ is $0$. For the last statement, the function $\eta \circ \det$ is invariant under left translation by $N_v$, so integration in stages gives $\int_{G_v} f_v(g)\eta(\det g) \, dg = \int_{N_v \backslash G_v} \big(\int_{N_v} f_v(n g) \, dn\big) \eta(\det g) \, dg$, and the inner integral is $0$ by condition 1 of Definition 2.3.1 with $x = 1$.

Lemma 2.3.2 gives cuspidal functions at the finite places. At the archimedean places there are no supercuspidal representations, and we never use cuspidal functions there. For functions with vanishing hyperbolic orbital integrals there is no such restriction. At a real place, a pseudo-coefficient of a discrete series representation (Section 2.4) has vanishing hyperbolic orbital integrals.

### The cuspidal kernel

Now let $f = \bigotimes_v f_v \in C_c^\infty(G(\mathbb{A}))$, and let $K_f$ be the kernel of Section 2.1.

**Lemma 2.3.4 (a cuspidal kernel).** Suppose that $f_{v_1}$ is cuspidal for one place $v_1$. Then:
1. For all $x, y \in G(\mathbb{A})$, $\int_{N(F) \backslash N(\mathbb{A})} K_f(n x, y) \, dn = 0$.
2. The operator $R(f)$ maps $L^2(X_G)$ into $L^2_{\mathrm{cusp}}(X_G)$, and it is $0$ on the orthogonal complement of $L^2_{\mathrm{cusp}}(X_G)$. So $R(f) = P R(f) P$, where $P$ is the orthogonal projection onto $L^2_{\mathrm{cusp}}(X_G)$.

Lean: not stated yet

*Proof.* For part 1, the group $N(F)$ acts freely on $G(F)$ by left multiplication, so
$$\int_{N(F) \backslash N(\mathbb{A})} \sum_{\gamma \in G(F)} f(x^{-1} n^{-1} \gamma y) \, dn = \sum_{\gamma \in N(F) \backslash G(F)} \int_{N(\mathbb{A})} f(x^{-1} n \gamma y) \, dn.$$
The exchange of the sum and the integral is allowed, because for $n$ in a compact fundamental domain of $N(F) \backslash N(\mathbb{A})$ only finitely many $\gamma$ give a term that is not zero (the set of $\gamma$ with $\gamma \in n x \, \mathrm{supp}(f) \, y^{-1}$ for some $n$ in a compact set is the intersection of the discrete set $G(F)$ with a compact set). Each integral over $N(\mathbb{A})$ is a product of local integrals $\int_{N_v} f_v(x_v^{-1} n \gamma y_v) \, dn$, and the factor at $v_1$ is $0$.

For part 2, let $\varphi \in L^2(X_G)$. For fixed $x$ the function $y \mapsto K_f(x, y)$ on $X_G$ is bounded and has compact support, since $K_f(x, y) \neq 0$ implies $y \in G(F) x \, \mathrm{supp}(f)$. So $R(f)\varphi(x) = \int_{X_G} K_f(x, y)\varphi(y) \, dy$ is a continuous function of $x$, and by the theorem of Fubini and part 1 its constant term is
$$\int_{N(F) \backslash N(\mathbb{A})} R(f)\varphi(n x) \, dn = \int_{X_G} \Big( \int_{N(F) \backslash N(\mathbb{A})} K_f(n x, y) \, dn \Big) \varphi(y) \, dy = 0.$$
So $R(f)\varphi$ is cuspidal. The adjoint $R(f)^* = R(f^*)$, with $f^*(g) = \overline{f(g^{-1})}$, is also cuspidal at $v_1$, since $f_{v_1}^*$ is cuspidal. If $\psi$ is orthogonal to $L^2_{\mathrm{cusp}}(X_G)$, then $\langle R(f)\psi, \varphi \rangle = \langle \psi, R(f^*)\varphi \rangle = 0$ for all $\varphi$, so $R(f)\psi = 0$.

**Lemma 2.3.5 (finiteness of the elliptic classes).** Let $f = \bigotimes_v f_v \in C_c^\infty(G(\mathbb{A}))$. Only finitely many conjugacy classes of regular semisimple elements of $G(F)$ meet the set $\{x^{-1} \, \mathrm{supp}(f) \, x : x \in G(\mathbb{A})\}$.

Lean: not stated yet

*Proof.* For $\gamma \in GL_2(F)$ put $\tau(\gamma) = \mathrm{tr}(\gamma)^2 / \det(\gamma)$. It is invariant under conjugation and under scalars, so it is a function on the conjugacy classes of $G(F)$. If $\gamma$ is conjugate in $G(\mathbb{A})$ to an element of $\mathrm{supp}(f)$, then $\tau(\gamma)$ lies in the image under $\tau$ of $\mathrm{supp}(f)$ (with $\tau$ extended to $G(\mathbb{A})$), and this image is a compact subset of $\mathbb{A}$: at almost all $v$, $f_v = 1_{K_v}$, and $\tau(K_v) \subset \mathcal{O}_v$. Since $F$ is discrete in $\mathbb{A}$, $\tau(\gamma)$ takes finitely many values. Two regular semisimple elements with the same value $\tau \neq 0$ are conjugate in $G(F)$: after scaling the lifts we may assume that they have the same trace, and then they have the same determinant, so the same characteristic polynomial, and they are conjugate in $GL_2(F)$ by the rational canonical form. If $\tau(\gamma) = 0$, the class of $\gamma$ is determined by the class of $-\det(\gamma)$ in $F^\times / F^{\times 2}$, that is, by the quadratic extension $F(\sqrt{-\det \gamma})$. Let $P$ be a finite set of places that contains the archimedean places, the places above $2$ and the places where $f_v \neq 1_{K_v}$. For $v \notin P$, an element of $K_v$ has a determinant in $\mathcal{O}_v^\times$ up to squares, so the extension is unramified at $v$. By the theorem of Hermite there are only finitely many quadratic extensions of $F$ that are unramified outside $P$.

### The simple trace formula with an elliptic place

For a regular elliptic $\gamma \in G(F)$, let $E = F[\gamma]$ be the quadratic field generated by a lift of $\gamma$. As in Proposition 2.2.6, the centralizer $G_\gamma$ is the torus $T_E = R_{E/F}\mathbb{G}_m / \mathbb{G}_m$, or contains it with index $2$, and $G_\gamma(F) \backslash G_\gamma(\mathbb{A})$ is compact. The global orbital integral $O_\gamma(f) = \int_{G_\gamma(\mathbb{A}) \backslash G(\mathbb{A})} f(x^{-1}\gamma x) \, dx$ is the product of the local orbital integrals $O_\gamma(f_v)$, with the factor $1$ at almost all places. The last fact needs the measures on $T_E(F_v)$ to give $T_E(\mathcal{O}_v)$ the volume $1$ at almost all places, and it is the statement that $O_\gamma(1_{K_v}) = 1$ when $v$ is unramified in $E$, $\gamma \in K_v$ and the discriminant of $\gamma$ is a unit at $v$. It is a computation on the tree of $PGL_2(F_v)$, whose vertices are the cosets $x K_v$. The integrand $1_{K_v}(x^{-1}\gamma x)$ is $1$ exactly when $\gamma$ fixes the vertex $x K_v$, so $O_\gamma(1_{K_v})$ is the number of the vertices fixed by $\gamma$, modulo $G_\gamma(F_v)$, each weighted by the inverse volume of its stabilizer in $G_\gamma(F_v)$. The reduction of $\gamma$ modulo $\varpi_v$ has an irreducible characteristic polynomial over the residue field, so it has no eigenvector there, and $\gamma$ fixes none of the $q_v + 1$ neighbours of the vertex $K_v$. The fixed points of $\gamma$ form a subtree, so $K_v$ is the only fixed vertex, and $O_\gamma(1_{K_v}) = 1$ for the measure that gives $G_\gamma(F_v) \cap K_v$ the volume $1$.

**Theorem 2.3.6 (the simple trace formula, first version).** Let $f = \bigotimes_v f_v \in C_c^\infty(G(\mathbb{A}))$, and suppose that $f_{v_1}$ is cuspidal at one place $v_1$ and that $f_{v_2}$ is elliptic at one place $v_2$. Then $R(f)$ is of trace class on $L^2(X_G)$, and
$$\sum_{\{\gamma\} \ \mathrm{elliptic}} \mathrm{vol}(G_\gamma(F) \backslash G_\gamma(\mathbb{A})) \, O_\gamma(f) = \sum_{\pi} \mathrm{tr} \, \pi(f),$$
where the first sum runs over the finitely many conjugacy classes of regular elliptic elements of $G(F)$ with $O_\gamma(f) \neq 0$, and the second sum runs over the cuspidal automorphic representations of $G(\mathbb{A})$, with absolute convergence.

Lean: not stated yet

*Proof.* By Lemma 2.3.4, $R(f) = P R(f) P$, so $R(f)$ is of trace class with the same trace as $R_{\mathrm{cusp}}(f)$, by Theorem 2.1.6 and Lemma 1.5.1 of Chapter 1. Theorem 2.1.6 gives the spectral side.

For the geometric side we need the trace as an integral of the kernel. The cuspidal kernel $K_{\mathrm{cusp}}(x, y) = \sum_\phi R(f)\phi(x) \overline{\phi(y)}$, the sum over an orthonormal basis of $L^2_{\mathrm{cusp}}(X_G)$ adapted to the decomposition into irreducible representations and to a choice of $K$-types, converges absolutely and uniformly on compact sets to a continuous function, and $\mathrm{tr} \, R_{\mathrm{cusp}}(f) = \int_{X_G} K_{\mathrm{cusp}}(x, x) \, dx$. This is the analytic input; it follows from the rapid decay of cusp forms and the estimate of Theorem 2.1.6, see Gelbart, *Lectures on the Arthur-Selberg trace formula*, Lecture II, and Gelbart and Jacquet, *Forms of GL(2) from the analytic point of view*, Section 2. Since $R(f) = R_{\mathrm{cusp}}(f) P$, the integral operators with the kernels $K_f$ and $K_{\mathrm{cusp}}$ on $L^2(X_G)$ agree. Two continuous kernels that define the same integral operator agree everywhere. So $K_f(x, x) = K_{\mathrm{cusp}}(x, x)$, and
$$\mathrm{tr} \, R(f) = \int_{X_G} \sum_{\gamma \in G(F)} f(x^{-1}\gamma x) \, dx.$$

Now we use $f_{v_2}$. If $f(x^{-1}\gamma x) \neq 0$, then $x_{v_2}^{-1} \gamma x_{v_2}$ is in $G_{v_2, \mathrm{ell}}$, so $\gamma$ is regular elliptic in $G(F_{v_2})$, and hence it is regular elliptic in $G(F)$: its characteristic polynomial has no root in $F_{v_2}$, so it has none in $F$, and it has distinct roots. The terms with $\gamma = 1$, with $\gamma$ unipotent and with $\gamma$ split are all $0$. Group the regular elliptic $\gamma$ by their conjugacy classes in $G(F)$. The class of $\gamma$ is $G_\gamma(F) \backslash G(F)$, so, as in the proof of Theorem 1.3.5 of Chapter 1,
$$\int_{X_G} \sum_{\delta \in G_\gamma(F) \backslash G(F)} f(x^{-1}\delta^{-1}\gamma\delta x) \, dx = \int_{G_\gamma(F) \backslash G(\mathbb{A})} f(x^{-1}\gamma x) \, dx = \mathrm{vol}(G_\gamma(F) \backslash G_\gamma(\mathbb{A})) \, O_\gamma(f).$$
These manipulations are allowed for $|f|$ in place of $f$: the right side for $|f|$ is finite, because the volume is finite by Proposition 2.2.6, part 4, which holds for $G$ with the same proof, and $O_\gamma(|f|)$ is a finite product of convergent local orbital integrals. By Lemma 2.3.5 only finitely many classes contribute. So the theorem of Fubini applies, and the sum of these terms is the integral of the kernel.

**Remark 2.3.7 (what each condition removes).** The cuspidal place removes the whole spectral problem: the continuous spectrum and the residual spectrum are killed by $R(f)$, by Lemma 2.3.4 and Lemma 2.3.3, part 2. It also removes the hyperbolic terms, since their local factor at $v_1$ vanishes by Lemma 2.3.3. But it does not by itself allow the grouping of the terms of the kernel by conjugacy classes. The integral $\int_{X_G} K_f(x, x) \, dx$ converges, since $K_f = K_{\mathrm{cusp}}$, but the contributions of the individual hyperbolic and unipotent classes need not converge absolutely, as in Section 2.1. The elliptic place removes these classes from the kernel itself, before any integration. The price is that the identity term is lost, and the spectral side only sees representations whose component at $v_2$ has a character that is not zero on the elliptic set. Theorem 2.3.6 is the simple trace formula of Deligne and Kazhdan, which they used for $GL_n$; see Bernstein, Deligne, Kazhdan and Vignéras, *Représentations des groupes réductifs sur un corps local*, Hermann, 1984.

### The simple trace formula of Arthur

Arthur's trace formula for $GL_2$ is an identity between a geometric expansion and a spectral expansion that holds for all $f \in C_c^\infty(G(\mathbb{A}))$, after a truncation of the kernel. When $f$ has vanishing hyperbolic orbital integrals at two places, almost all terms of this identity vanish, and the following simple form remains.

**Theorem 2.3.8 (the simple trace formula of Arthur).** Let $f = \bigotimes_v f_v \in C_c^\infty(G(\mathbb{A}))$. Suppose that there are two distinct places $v_1$ and $v_2$ such that $f_{v_1}$ and $f_{v_2}$ have vanishing hyperbolic orbital integrals. Then
$$\mathrm{vol}(X_G) f(1) + \sum_{\{\gamma\} \ \mathrm{elliptic}} \mathrm{vol}(G_\gamma(F) \backslash G_\gamma(\mathbb{A})) \, O_\gamma(f) = \sum_{\pi} \mathrm{tr} \, \pi(f) + \sum_{\chi^2 = 1} \int_{G(\mathbb{A})} f(x) \chi(\det x) \, dx,$$
where the first sum runs over the regular elliptic conjugacy classes of $G(F)$, the second over the cuspidal automorphic representations, and the third over the characters $\chi$ of $F^\times \backslash \mathbb{A}^\times$ with $\chi^2 = 1$. All the sums converge absolutely, and the first has finitely many terms that are not zero.

Lean: not stated yet

*Sketch of proof.* Arthur's trace formula for $G$ has the geometric side
$$\mathrm{vol}(X_G) f(1) + \sum_{\{\gamma\} \ \mathrm{ell}} \mathrm{vol}(G_\gamma(F) \backslash G_\gamma(\mathbb{A})) O_\gamma(f) + J_{\mathrm{hyp}}(f) + J_{\mathrm{unip}}(f)$$
and the spectral side
$$\sum_{\pi \ \mathrm{cusp}} \mathrm{tr}\,\pi(f) + \sum_{\chi^2 = 1} \mathrm{tr}(\chi \circ \det)(f) + J_{\mathrm{cont}}(f).$$
Here $J_{\mathrm{hyp}}(f)$ is a sum over the classes of $\gamma \in T(F)$, $\gamma \neq 1$, of weighted orbital integrals
$$J_T(\gamma, f) = \int_{T(\mathbb{A}) \backslash G(\mathbb{A})} f(x^{-1}\gamma x) \, v(x) \, dx,$$
with the weight $v(x) = -\log|t(x)|_\mathbb{A} - \log|t(wx)|_\mathbb{A}$, where $x = z \, n(u) \, \mathrm{diag}(t(x), 1) \, k$ is the Iwasawa decomposition with $z$ central and $w$ is the Weyl element. This weight is invariant under $T(\mathbb{A})$ on the left (Chapter 3, Remark 3.6.7), plus terms of the same kind with the orbital integrals themselves. The unipotent term $J_{\mathrm{unip}}(f)$ is a combination of the unipotent orbital integral and of a weighted unipotent orbital integral, with coefficients that come from the Laurent expansion of $\zeta_F$ at $s = 1$. The continuous term $J_{\mathrm{cont}}(f)$ is a sum over the characters $\mu$ of an integral over $s \in i\mathbb{R}$ of $\mathrm{tr}(M(s)^{-1} M'(s) \mathcal{I}(\mu, s, f))$, with the intertwining operators $M(s)$ of the induced representations $\mathcal{I}(\mu, s)$, plus a term $\mathrm{tr}(M(0) \mathcal{I}(\mu, 0, f))$.

The weight $v(x)$ is a sum $\sum_v v_v(x_v)$ of local weights. For $f = \bigotimes_v f_v$ this gives the splitting formula
$$J_T(\gamma, f) = \sum_v J_T(\gamma, f_v) \prod_{w \neq v} O_\gamma(f_w),$$
and each term has a factor $O_\gamma(f_w)$ with $w = v_1$ or $w = v_2$ different from $v$. So $J_T(\gamma, f) = 0$, and the unweighted hyperbolic terms vanish too. This is where two places are needed: with one place $v_1$ the term $v = v_1$ of the splitting formula remains. In the same way the logarithmic derivative $M(s)^{-1}M'(s)$ is a sum of local terms, and each local term at $v$ comes with the factor $\prod_{w \neq v} \mathrm{tr} \, \mathcal{I}(\mu_w, s, f_w)$, which vanishes, because a function with vanishing hyperbolic orbital integrals has trace $0$ on every induced representation (Exercise 6). The term $\mathrm{tr}(M(0)\mathcal{I}(\mu, 0, f))$ vanishes for the same reason. The unipotent orbital integral of $f_{v_1}$ is a limit of the hyperbolic orbital integrals $|1 - a|_v O_{\mathrm{diag}(a, 1)}(f_{v_1})$ as $a \to 1$, up to a constant, so it is $0$, and the weighted unipotent term splits as before.

The analytic content is in the trace formula of Arthur itself, which we do not prove: the convergence of the truncated kernel (Arthur, *A trace formula for reductive groups I*, Duke Mathematical Journal 45, 1978), the spectral expansion from the theory of Eisenstein series of Langlands (Arthur, *A trace formula for reductive groups II*, Compositio Mathematica 40, 1980), and the invariant form with the splitting formulas (Arthur, *The invariant trace formula II*, Journal of the AMS 1, 1988, Section 7, where the simple trace formula is proved in the general setting; see also Arthur, *An introduction to the trace formula*, Section 23). For $GL_2$ the whole formula is in [JL70, Chapter 16], in Gelbart and Jacquet, *Forms of GL(2) from the analytic point of view*, Section 6, and in Gelbart's *Lectures on the Arthur-Selberg trace formula*. A version for $GL_2$ written for the comparison is in the book of Getz and Hahn, *An introduction to automorphic representations*, Part III.

**Remark 2.3.9 (the identity term).** The term $\mathrm{vol}(X_G) f(1)$ of Theorem 2.3.8 is the reason why the version of Arthur is better for the comparison than Theorem 2.3.6. At the places of $S$, the functions that match arbitrary functions on $D_v^\times$ have vanishing hyperbolic orbital integrals, but they are neither cuspidal nor elliptic. In particular, the function that matches the constant function on $D_v^\times / F_v^\times$ is a pseudo-coefficient of the Steinberg representation, which is not cuspidal and has $f_v(1) \neq 0$. To see the representations of $D^\times(\mathbb{A})$ that are one-dimensional at a place of $S$, we need these functions, and then the identity term is there.
