---
title: The adelic quotient for PGL(2)
nodes: []
sources: [JL70]
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## The adelic quotient for PGL(2)

This section fixes the setting of the chapter for $GL_2$. We work with trivial central character, so the group is $PGL_2$ and the quotient is $PGL_2(F) \backslash PGL_2(\mathbb{A})$. We prove that this quotient is not compact, and we show where the formula of Chapter 1 fails for it: the integral of the kernel over the diagonal diverges, the hyperbolic and the unipotent classes give infinite terms, and the Eisenstein series give a continuous spectrum. We then state the spectral decomposition, with the cuspidal part as the part that the trace formula can see.

### The setting

Let $F$ be a number field, $\mathbb{A}$ its ring of adeles and $\mathbb{A}_f$ its ring of finite adeles. For a place $v$ let $F_v$ be the completion, and for $v$ finite let $\mathcal{O}_v$ be its ring of integers and $q_v$ the order of its residue field. Let $|\cdot|_v$ be the normalized absolute value and $|x|_\mathbb{A} = \prod_v |x_v|_v$ for $x \in \mathbb{A}^\times$. The product formula says that $|x|_\mathbb{A} = 1$ for $x \in F^\times$.

In this chapter $G$ is the algebraic group $PGL_2$ over $F$, so $G(R) = GL_2(R)/R^\times$ for each $F$-algebra $R$ that is a field or a ring of adeles, and $G(\mathbb{A}) = GL_2(\mathbb{A})/\mathbb{A}^\times$. We write $B$, $T$ and $N$ for the images in $G$ of the upper triangular matrices, the diagonal matrices and the matrices $n(x) = \left(\begin{smallmatrix} 1 & x \\ 0 & 1 \end{smallmatrix}\right)$. For $v$ finite let $K_v = PGL_2(\mathcal{O}_v)$, for $v$ real let $K_v = PO(2)$, and for $v$ complex let $K_v = PU(2)$. Then $K = \prod_v K_v$ is a maximal compact subgroup of $G(\mathbb{A})$, and $G(\mathbb{A}) = B(\mathbb{A}) K$ (the Iwasawa decomposition).

**Definition 2.1.1 (the quotient).** Let $X_G = G(F) \backslash G(\mathbb{A}) = Z(\mathbb{A}) GL_2(F) \backslash GL_2(\mathbb{A})$. We give $G(\mathbb{A})$ a Haar measure $dx = \prod_v dx_v$ with $\mathrm{vol}(K_v) = 1$ for almost all $v$, and $X_G$ the quotient of this measure by the counting measure on $G(F)$. The group $G(\mathbb{A})$ acts on $L^2(X_G)$ by right translation, $(R(y)\varphi)(x) = \varphi(xy)$, and a function $f \in C_c^\infty(G(\mathbb{A}))$ acts by $R(f) = \int_{G(\mathbb{A})} f(y) R(y) \, dy$.

Here and below a function in $C_c^\infty(G(\mathbb{A}))$ is a finite sum of products $\bigotimes_v f_v$, where $f_v \in C_c^\infty(G(F_v))$ for each $v$, and $f_v = 1_{K_v}$ for almost all $v$. For $v$ finite, smooth means locally constant. The group $G(F)$ is discrete in $G(\mathbb{A})$, because $GL_2(F)$ is discrete in $GL_2(\mathbb{A})$ and $Z(\mathbb{A})GL_2(F)$ is closed.

**Proposition 2.1.2 (finite volume).** The quotient $X_G$ has finite volume.

Lean: not stated yet

*Proof.* For $F = \mathbb{Q}$ this is Corollary 2.3.7 of Volume 5, which deduces it from a Siegel set: every $x \in GL_2(\mathbb{A})$ is in $Z(\mathbb{A}) GL_2(\mathbb{Q}) \, n(u) \, \mathrm{diag}(t, 1) \, K$ with $u$ in a compact set and $|t|_\mathbb{A} \ge c$ for a constant $c > 0$, and the Haar measure of this Siegel set is a constant times $\int_c^\infty t^{-2} \, dt < \infty$. For a general number field the same argument works with the reduction theory of Borel and of Godement, which gives a Siegel set of the same shape, the factor $t^{-2}$ being the modular function of $B(\mathbb{A})$. See [JL70, Chapter 10] or Godement, *Domaines fondamentaux des groupes arithmétiques*, Séminaire Bourbaki 257 (1963).

The space $X_G$ is not compact. We give a full proof, because the argument shows where the noncompactness comes from: an element $\mathrm{diag}(t, 1)$ with $|t|_\mathbb{A}$ large moves the line $F^2 \cdot (0, 1)$ close to $0$.

For $\xi = (\xi_1, \xi_2) \in \mathbb{A}^2$ put $\|\xi\|_v = \max(|\xi_{1,v}|_v, |\xi_{2,v}|_v)$ and $\|\xi\|_\mathbb{A} = \prod_v \|\xi\|_v$, a finite product or $0$ if $\xi_{1,v}$ and $\xi_{2,v}$ are in $\mathcal{O}_v$ for almost all $v$. If $\xi \in F^2$ and $\xi \neq 0$, then one coordinate, say $\xi_i$, is not zero, and $\|\xi\|_\mathbb{A} \ge \prod_v |\xi_i|_v = 1$ by the product formula. For $g \in GL_2(\mathbb{A})$ put
$$m(g) = \inf_{\xi \in F^2 \smallsetminus \{0\}} \frac{\|\xi g\|_\mathbb{A}}{|\det g|_\mathbb{A}^{1/2}}.$$

**Proposition 2.1.3 (noncompactness).** The function $m$ is well defined on $X_G$, it is positive and bounded below on each compact subset of $X_G$, and $m(\mathrm{diag}(t, 1)) \le |t|_\mathbb{A}^{-1/2}$ for each $t \in \mathbb{A}^\times$. In particular $X_G$ is not compact.

Lean: not stated yet

*Proof.* For $\gamma \in GL_2(F)$ the map $\xi \mapsto \xi\gamma$ is a bijection of $F^2 \smallsetminus \{0\}$, and $|\det \gamma|_\mathbb{A} = 1$, so $m(\gamma g) = m(g)$. For $z \in \mathbb{A}^\times$ we have $\|\xi g z\|_\mathbb{A} = |z|_\mathbb{A}\|\xi g\|_\mathbb{A}$ and $|\det(gz)|_\mathbb{A}^{1/2} = |z|_\mathbb{A} |\det g|_\mathbb{A}^{1/2}$, so $m(gz) = m(g)$. So $m$ is a function on $X_G$.

Let $C \subset GL_2(\mathbb{A})$ be compact. For each finite $v$ the set $C_v$ of components at $v$ is compact, and for almost all $v$ it is in $GL_2(\mathcal{O}_v)$. So there is a finite set $P$ of places and constants $a_v > 0$ for $v \in P$ with $\|\xi g\|_v \ge a_v \|\xi\|_v$ for all $g \in C$ and $\xi \in F_v^2$, and with $\|\xi g\|_v = \|\xi\|_v$ for $v \notin P$, since $GL_2(\mathcal{O}_v)$ keeps $\|\cdot\|_v$. Also $|\det g|_\mathbb{A}$ is bounded above on $C$, say by $b$. For $\xi \in F^2 \smallsetminus \{0\}$ we get $\|\xi g\|_\mathbb{A} \ge \prod_{v \in P} a_v \cdot \|\xi\|_\mathbb{A} \ge \prod_{v \in P} a_v$. So $m \ge b^{-1/2} \prod_{v \in P} a_v > 0$ on $C$.

For $g = \mathrm{diag}(t, 1)$ take $\xi = (0, 1)$. Then $\xi g = (0, 1)$, $\|\xi g\|_\mathbb{A} = 1$ and $|\det g|_\mathbb{A} = |t|_\mathbb{A}$, so $m(g) \le |t|_\mathbb{A}^{-1/2}$. The idele norm takes arbitrarily large values, for example on ideles that are $1$ at all places except one archimedean place. If $X_G$ were compact, it would be the image of a compact set $C \subset GL_2(\mathbb{A})$ (the proof of Lemma 1.1.2 applies to this quotient), and $m$ would be bounded below by a positive constant on all of $X_G$. This is false.

**Remark 2.1.4 (the role of the unipotent subgroup).** The proof of Proposition 2.1.3 is the adelic form of the cusp of $SL_2(\mathbb{Z}) \backslash \mathbb{H}$. The function $m$ is small at $x$ when some vector of the lattice $F^2 x$ is short, and this happens exactly when $x$ is close to the cusp. In the compact case of Chapter 1, Proposition 1.3.1 shows that no element of a uniform lattice is unipotent. Here the unipotent elements $n(\xi)$, $\xi \in F$, are in $G(F)$, and their conjugacy classes in $G(\mathbb{A})$ are not closed (Exercise 1). This is the source of the divergent terms below.

### Where the formula of Chapter 1 fails

For $f \in C_c^\infty(G(\mathbb{A}))$ the operator $R(f)$ is an integral operator on $L^2(X_G)$ with the kernel
$$K_f(x, y) = \sum_{\gamma \in G(F)} f(x^{-1} \gamma y).$$
For $x$ and $y$ in a compact set, only finitely many $\gamma$ give a term that is not zero, since $G(F)$ is discrete. So $K_f$ is smooth on $X_G \times X_G$, and the proof of Proposition 1.2.2 of Chapter 1 shows that $(R(f)\varphi)(x) = \int_{X_G} K_f(x, y) \varphi(y) \, dy$. If $X_G$ were compact, the trace of $R(f)$ would be $\int_{X_G} K_f(x, x) \, dx$, and we would group the terms of $K_f(x, x)$ by conjugacy classes as in Theorem 1.3.5. Three things go wrong.

The first problem is the hyperbolic classes. Let $\gamma = \mathrm{diag}(a, 1)$ with $a \in F^\times$, $a \neq 1$. The centralizer of $\gamma$ in $G$ is $T$ (if $a \neq -1$), and the term of $\gamma$ in Theorem 1.3.5 is $\mathrm{vol}(T(F) \backslash T(\mathbb{A})) \, O_\gamma(f)$. But $T(F) \backslash T(\mathbb{A}) \cong F^\times \backslash \mathbb{A}^\times$, through $\mathrm{diag}(t, 1) \mapsto t$, and this group has infinite volume, since the idele norm maps it onto $\mathbb{R}_{>0}$. The orbital integral $O_\gamma(f) = \int_{T(\mathbb{A}) \backslash G(\mathbb{A})} f(x^{-1}\gamma x) \, dx$ converges and is not zero in general, so the term is infinite.

The second problem is the unipotent class. The elements $n(\xi)$ with $\xi \in F^\times$ form one conjugacy class in $G(F)$, since $\mathrm{diag}(\xi, 1) n(1) \mathrm{diag}(\xi, 1)^{-1} = n(\xi)$, and the centralizer of $n(1)$ in $G(F)$ is $N(F)$. If we unfold its contribution to the integral of the kernel as in Theorem 1.3.5, we get
$$\int_{X_G} \sum_{\xi \in F^\times} f(x^{-1} n(\xi) x) \, dx = \int_{N(F) \backslash G(\mathbb{A})} f(x^{-1} n(1) x) \, dx = \int_{N(\mathbb{A}) \backslash G(\mathbb{A})} f(x^{-1} n(1) x) \, dx,$$
since $N(F) \backslash N(\mathbb{A})$ has volume $1$. Write $x = \mathrm{diag}(t, 1) k$ with $t \in \mathbb{A}^\times$ and $k \in K$. The measure on $N(\mathbb{A}) \backslash G(\mathbb{A})$ is then $|t|_\mathbb{A}^{-1} \, d^\times t \, dk$, and $x^{-1} n(1) x = k^{-1} n(t^{-1}) k$. With $\phi(t) = \int_K f(k^{-1} n(t) k) \, dk$, a Schwartz-Bruhat function on $\mathbb{A}$, the integral becomes
$$\int_{\mathbb{A}^\times} \phi(t^{-1}) |t|_\mathbb{A}^{-1} \, d^\times t = \int_{\mathbb{A}^\times} \phi(t) |t|_\mathbb{A} \, d^\times t.$$
This is the zeta integral $Z(\phi, s) = \int_{\mathbb{A}^\times} \phi(t) |t|_\mathbb{A}^s \, d^\times t$ of Tate at $s = 1$. By Tate's thesis (Volume 3, Chapter 5) it converges only for $\mathrm{Re}(s) > 1$, and for $\phi = \bigotimes_v \phi_v$ with $\phi_v = 1_{\mathcal{O}_v}$ at almost all $v$ it is a finite product of local integrals times the partial zeta function $\prod_{v} (1 - q_v^{-s})^{-1}$, which diverges at $s = 1$. So the divergence of the unipotent term is the pole of $\zeta_F$ at $s = 1$.

The third problem is on the spectral side. The space $L^2(X_G)$ contains a continuous part, the direct integral of the Eisenstein series $E(x, \varphi, s)$ with $\mathrm{Re}(s) = 0$. The operator $R(f)$ acts on this part with continuous spectrum. It is not compact there, so it is not of trace class on $L^2(X_G)$. The two problems on the geometric side and the problem on the spectral side are related: in the trace formula of Arthur the divergent terms on the two sides are truncated by the same parameter and cancel.

### The spectral decomposition

**Definition 2.1.5 (cusp forms).** A function $\varphi \in L^2(X_G)$ is *cuspidal* if its constant term
$$\varphi_N(x) = \int_{N(F) \backslash N(\mathbb{A})} \varphi(n x) \, dn$$
vanishes for almost all $x \in G(\mathbb{A})$. The cuspidal functions form a closed subspace $L^2_{\mathrm{cusp}}(X_G)$, which $R$ keeps. An irreducible representation of $G(\mathbb{A})$ that occurs in it is a *cuspidal automorphic representation* with trivial central character.

The measure on $N(F) \backslash N(\mathbb{A}) \cong F \backslash \mathbb{A}$ has total mass $1$. The constant term is defined for almost all $x$ by the theorem of Fubini, since $N(F) \backslash N(\mathbb{A})$ is compact.

**Theorem 2.1.6 (Gelfand, Graev and Piatetski-Shapiro).** For $f \in C_c^\infty(G(\mathbb{A}))$ the restriction $R_{\mathrm{cusp}}(f)$ of $R(f)$ to $L^2_{\mathrm{cusp}}(X_G)$ is an operator of trace class. The representation $L^2_{\mathrm{cusp}}(X_G)$ is a Hilbert direct sum of irreducible representations, each with multiplicity one, and
$$\mathrm{tr} \, R_{\mathrm{cusp}}(f) = \sum_{\pi} \mathrm{tr} \, \pi(f),$$
the sum over the cuspidal automorphic representations $\pi$ with trivial central character, with absolute convergence.

Lean: not stated yet

*Proof.* Volume 5, Theorem 2.3.14, proves over $\mathbb{Q}$ that $R_{\mathrm{cusp}}(f)$ is compact and that the representation is a direct sum with finite multiplicities, and Volume 5, Theorem 2.5.4, proves that the multiplicities are one. The proofs work over any number field. That $R_{\mathrm{cusp}}(f)$ is of trace class follows from the compactness in the same way as in Chapter 1. By Remark 1.4.10 of Chapter 1, $f$ is a finite sum of convolutions $g * h$ of functions in $C_c^\infty(G(\mathbb{A}))$, and the estimate behind Theorem 2.3.14 gives a constant $C_g$ with $\sup |R(g)\varphi| \le C_g \|\varphi\|_2$ for all cuspidal $\varphi$. This estimate comes from the rapid decay of cusp forms on a Siegel set. A bounded operator from a Hilbert space to the bounded functions on a space of finite measure is a Hilbert-Schmidt operator, so $R_{\mathrm{cusp}}(g)$ is a Hilbert-Schmidt operator. A product of two Hilbert-Schmidt operators is of trace class, and Lemma 1.5.1 of Chapter 1 gives the formula for the trace. See also Gelbart, *Lectures on the Arthur-Selberg trace formula*, Lecture II.

**Theorem 2.1.7 (the spectral decomposition).** There is an orthogonal decomposition into closed invariant subspaces
$$L^2(X_G) = L^2_{\mathrm{cusp}}(X_G) \oplus L^2_{\mathrm{res}}(X_G) \oplus L^2_{\mathrm{cont}}(X_G).$$
The residual part $L^2_{\mathrm{res}}(X_G)$ is the direct sum of the lines spanned by the functions $x \mapsto \chi(\det x)$, where $\chi$ runs through the characters of $F^\times \backslash \mathbb{A}^\times$ with $\chi^2 = 1$. The continuous part $L^2_{\mathrm{cont}}(X_G)$ is the direct integral of the representations induced from the characters $\mathrm{diag}(a, b) \mapsto \mu(a/b)|a/b|_\mathbb{A}^{s}$ of $T(\mathbb{A})$, with $\mu$ a unitary character of $F^\times \backslash \mathbb{A}^\times$ and $s \in i\mathbb{R}$, realized by Eisenstein series.

Lean: not stated yet

*Proof.* This is the theorem of Selberg and Langlands for $GL_2$, proved in [JL70, Chapter 10]; see also Gelbart and Jacquet, *Forms of GL(2) from the analytic point of view*, Section 3. The function $\chi \circ \det$ is in $L^2(X_G)$ because $X_G$ has finite volume, and it is invariant under $Z(\mathbb{A})$ because $\chi(z^2) = \chi(z)^2 = 1$. It is the residue at $s = 1/2$ of an Eisenstein series, which explains the name.

The trace formula that we use in this chapter only sees the cuspidal and the residual parts. The continuous part has no trace, and the two problems on the geometric side come with it. Section 2.3 chooses test functions that kill the continuous part and the bad geometric terms together.
