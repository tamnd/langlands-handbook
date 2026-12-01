---
title: Cuspidal data and the coarse spectral expansion
nodes: []
sources: [AC89]
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## Cuspidal data and the coarse spectral expansion

On the spectral side the role of the classes $\mathfrak{o}$ is played by the cuspidal data $\chi$. A cuspidal datum records the Levi subgroup and the cuspidal representation from which a part of the spectrum is induced. Langlands' theory of Eisenstein series decomposes $L^2(G(F) \backslash G(\mathbb{A})^1)$ along the cuspidal data, compatibly with constant terms. The coarse spectral expansion $J^T(f) = \sum_\chi J^T_\chi(f)$ follows from this decomposition and a convergence theorem of Arthur. In this section the inputs from the theory of Eisenstein series are stated with references. We prove the formal steps and work out the examples.

### Cuspidal data

Let $M$ be a standard Levi subgroup. The space $L^2_{\mathrm{cusp}}(M(F) \backslash M(\mathbb{A})^1)$ of cusp forms is the space of square integrable functions whose constant terms along all proper parabolic subgroups of $M$ vanish. It decomposes discretely, with finite multiplicities, into irreducible representations of $M(\mathbb{A})^1$. This is the theorem of Gelfand, Graev and Piatetski-Shapiro; see Moeglin and Waldspurger, *Spectral decomposition and Eisenstein series*, Cambridge Tracts in Mathematics 113 (1995), Chapter I. For $GL_n$ it is Theorem 1.3.2 of Volume 7. The irreducible summands are the *cuspidal automorphic representations* of $M(\mathbb{A})^1$.

**Definition 4.5.1 (cuspidal data).** Consider the pairs $(M_B, \sigma)$, where $B$ is a standard parabolic subgroup and $\sigma$ is a cuspidal automorphic representation of $M_B(\mathbb{A})^1$. Two pairs $(M, \sigma)$ and $(M', \sigma')$ are *equivalent* if there is $s \in W_0$ with representative $w_s$ such that $w_s M w_s^{-1} = M'$ and $\sigma'$ is equivalent to the representation $m' \mapsto \sigma(w_s^{-1} m' w_s)$. A *cuspidal datum* $\chi$ is an equivalence class. Let $\mathfrak{X}$ be the set of cuspidal data.

The cuspidal data play the role of the classes $\mathfrak{o}$. The Levi subgroup $M$ of $\chi$ is the analogue of the smallest Levi subgroup that contains a semisimple element of $\mathfrak{o}$, and $\sigma$ is the analogue of that semisimple element.

**Example 4.5.2 (cuspidal data of $GL_n$).** For $G = GL_n$, a standard Levi subgroup is $GL_{n_1} \times \dots \times GL_{n_r}$, and a cuspidal representation of it is a tensor product $\sigma_1 \otimes \dots \otimes \sigma_r$ of cuspidal representations of the factors, restricted to $M(\mathbb{A})^1$. The group $W_0 = S_n$ acts by permuting the blocks of equal size. So a cuspidal datum of $GL_n$ is an unordered list $\{(n_1, \sigma_1), \ldots, (n_r, \sigma_r)\}$ with $\sum n_i = n$. Here the $\sigma_i$ matter only through their restrictions to $GL_{n_i}(\mathbb{A})^1$, that is, up to twists by the characters $|\det|^{s}$.

**Example 4.5.3 (cuspidal data of $PGL_2$).** For $G = PGL_2$ there are two kinds of data. A datum $\{(G, \pi)\}$ with $\pi$ a cuspidal automorphic representation of $PGL_2(\mathbb{A})$. And a datum $\{(T, \mu), (T, \mu^{-1})\}$ with $\mu$ a character of $T(F) \backslash T(\mathbb{A})^1 \cong F^\times \backslash \mathbb{A}^1$, where $\mathbb{A}^1$ is the group of ideles of norm one. The nontrivial Weyl element acts by $\mu \mapsto \mu^{-1}$. These are the data of Chapter 3: the cuspidal spectrum, and the continuous spectrum $I(\mu, s)$ of Section 3.2, with the residual spectrum attached to the $\mu$ with $\mu^2 = 1$.

### Pseudo-Eisenstein series and the decomposition along cuspidal data

Let $(M_B, \sigma)$ be a pair as above. Let $\mathcal{A}_{B, \sigma}$ be the space of smooth $K$-finite functions $\phi$ on $N_B(\mathbb{A}) M_B(F) A_B^\infty \backslash G(\mathbb{A})$ such that for every $k \in K$ the function $m \mapsto \phi(m k)$ on $M_B(F) \backslash M_B(\mathbb{A})^1$ lies in the $\sigma$-isotypic subspace of the cusp forms. For $\phi \in \mathcal{A}_{B, \sigma}$ and $\psi \in C_c^\infty(\mathfrak{a}_B^G)$ the *pseudo-Eisenstein series* is
$$\theta_{\phi, \psi}(x) = \sum_{\delta \in B(F) \backslash G(F)} \psi(H_B(\delta x)) \, \phi(\delta x), \qquad x \in G(\mathbb{A})^1.$$
The sum is finite for each $x$, and $\theta_{\phi, \psi}$ is rapidly decreasing on $G(F) \backslash G(\mathbb{A})^1$ (Moeglin and Waldspurger, Chapter II). For $B = G$ it is a cusp form in $\sigma$.

**Theorem 4.5.4 (Langlands: decomposition along cuspidal data).** For $\chi \in \mathfrak{X}$ let $L^2_\chi(G(F) \backslash G(\mathbb{A})^1)$ be the closed span of the pseudo-Eisenstein series $\theta_{\phi, \psi}$ with $(M_B, \sigma) \in \chi$. Then these spaces are invariant under $G(\mathbb{A})^1$, mutually orthogonal, and
$$L^2(G(F) \backslash G(\mathbb{A})^1) = \widehat{\bigoplus_{\chi \in \mathfrak{X}}} \, L^2_\chi(G(F) \backslash G(\mathbb{A})^1).$$

Lean: not stated yet

This is due to Langlands, *On the functional equations satisfied by Eisenstein series*, Lecture Notes in Mathematics 544 (1976). A complete account is Moeglin and Waldspurger, Chapter II. The orthogonality comes from the computation of the inner product of two pseudo-Eisenstein series. Unfolding one of them reduces the inner product to an integral over $B(F) N_B(\mathbb{A}) \backslash G(\mathbb{A})^1$ of $\psi \phi$ against the cuspidal part of the constant term along $B$ of the other one. That cuspidal part only involves the conjugates of the second cuspidal pair under $W_0$, and different cuspidal representations are orthogonal. The density of the sum is the harder part. For $PGL_2$ this is the decomposition of Section 3.2 of Chapter 3, regrouped: the cuspidal spectrum, and for each pair $\{\mu, \mu^{-1}\}$ the continuous spectrum of $I(\mu, s)$ together with the residual characters when $\mu^2 = 1$.

The decomposition holds for every standard Levi subgroup $M_P$ in place of $G$. A cuspidal datum of $M_P$ determines a cuspidal datum of $G$, since a pair $(M_B, \sigma)$ for $M_P$, with $B \subset P$, is also a pair for $G$, and equivalence under the Weyl group of $M_P$ implies equivalence under $W_0$. Each datum of $G$ comes from finitely many data of $M_P$. Now consider the functions on $N_P(\mathbb{A}) M_P(F) \backslash G(\mathbb{A})^1$. For each $k \in K$ and each value of $H_P$ they restrict to functions on $M_P(F) \backslash M_P(\mathbb{A})^1$, and we decompose these along the cuspidal data of $M_P$. Grouping the data of $M_P$ by their image in $\mathfrak{X}$ gives a decomposition of the space of functions on $N_P(\mathbb{A}) M_P(F) \backslash G(\mathbb{A})^1$ indexed by $\mathfrak{X}$. The operators $R_P(f)$ of right convolution respect it.

**Definition 4.5.5 (the kernels of a cuspidal datum).** For $\chi \in \mathfrak{X}$ and a standard $P$, let $K_{P, \chi}(x, y)$ be the kernel of the restriction of $R_P(f)$ to the $\chi$-part of the functions on $N_P(\mathbb{A}) M_P(F) \backslash G(\mathbb{A})^1$. Put
$$k^T_\chi(x) = \sum_{P \supset P_0} (-1)^{\dim \mathfrak{a}_P^G} \sum_{\delta \in P(F) \backslash G(F)} K_{P, \chi}(\delta x, \delta x) \, \hat\tau_P(H_P(\delta x) - T).$$

In Arthur's notes, Section 12, $K_{P, \chi}$ is written explicitly as a sum over the standard $B \subset P$ and an integral over $i(\mathfrak{a}_B^P)^*$ of products of Eisenstein series of $M_P$, induced to $G$, as in the formula for the continuous part of the kernel of $PGL_2$ in Chapter 3. The kernels satisfy
$$K_P(x, y) = \sum_{\chi \in \mathfrak{X}} K_{P, \chi}(x, y),$$
with absolute convergence, for $f$ in $C_c^\infty(G(\mathbb{A})^1)$; see Arthur's notes, Section 12. As for the classes $\mathfrak{o}$, the kernel $K_{P, \chi}$ is the part of the constant term along $P$ that belongs to $\chi$. By part 3 of Lemma 4.3.2, $R(f)$ maps $L^2_\chi$ to $L^2_\chi$ and constant terms along $P$ of functions in $L^2_\chi$ lie in the $\chi$-part for $P$.

### The expansion

**Theorem 4.5.6 (Arthur: convergence of the spectral side).** Let $T$ be suitably regular. Then
$$\sum_{\chi \in \mathfrak{X}} \int_{G(F) \backslash G(\mathbb{A})^1} |k^T_\chi(x)| \, dx < \infty.$$

Lean: not stated yet

This is due to Arthur, *A trace formula for reductive groups II. Applications of a truncation operator*, Compositio Mathematica 40 (1980); see also Arthur's notes, Section 14. The proof does not use Theorem 4.3.8 directly. Instead Arthur compares $k^T_\chi$ with the truncation $\Lambda^T$ of Remark 4.3.11 applied to $K_\chi(x, y)$ in one variable, and uses the facts that $\Lambda^T$ is an orthogonal projection and that $\Lambda^T$ of a function of moderate growth is rapidly decreasing. For $PGL_2$ this is Theorem 3.5.2 of Chapter 3.

**Definition 4.5.7 (the terms of the cuspidal data).** For $T$ suitably regular and $\chi \in \mathfrak{X}$ put
$$J^T_\chi(f) = \int_{G(F) \backslash G(\mathbb{A})^1} k^T_\chi(x) \, dx.$$

**Corollary 4.5.8 (the coarse spectral expansion).** For $T$ suitably regular,
$$J^T(f) = \sum_{\chi \in \mathfrak{X}} J^T_\chi(f),$$
and the sum converges absolutely.

Lean: not stated yet

*Proof.* Fix $x$. The sums over $\delta$ in $k^T(x)$ are finite, and $K_P(\delta x, \delta x) = \sum_\chi K_{P, \chi}(\delta x, \delta x)$ with absolute convergence. So $k^T(x) = \sum_\chi k^T_\chi(x)$. By Theorem 4.5.6 we may integrate term by term: the function $\sum_\chi |k^T_\chi|$ is integrable, and dominated convergence applies to the partial sums. $\square$

Together with Corollary 4.4.8 this gives, for $T$ suitably regular,
$$\sum_{\mathfrak{o} \in \mathcal{O}} J^T_\mathfrak{o}(f) = J^T(f) = \sum_{\chi \in \mathfrak{X}} J^T_\chi(f).$$
This is already a trace formula, but it depends on the parameter $T$. Section 4.6 shows that both sides are polynomials in $T$ and removes the parameter.

### Examples

**Example 4.5.9 (a cuspidal datum of $G$ itself).** Let $\chi = \{(G, \pi)\}$ with $\pi$ a cuspidal automorphic representation of $G(\mathbb{A})^1$. A pair for $M_P$ with $P \ne G$ has its Levi subgroup inside $M_P$, so it cannot be equivalent to $(G, \pi)$. So $K_{P, \chi} = 0$ for $P \ne G$, and
$$k^T_\chi(x) = K_\chi(x, x) = \sum_\phi (R(f)\phi)(x) \overline{\phi(x)},$$
where $\phi$ runs over an orthonormal basis of the $\pi$-isotypic subspace of the cusp forms. The space $L^2_\chi$ is this isotypic subspace, and $R(f)$ restricted to it is of trace class. Integrating term by term, as in the compact case of Chapter 1, gives
$$J^T_\chi(f) = \mathrm{tr} \, R_\chi(f) = m(\pi) \, \mathrm{tr} \, \pi(f),$$
where $m(\pi)$ is the multiplicity of $\pi$ in the cusp forms. It does not depend on $T$. For $GL_n$, multiplicity one gives $m(\pi) = 1$.

**Example 4.5.10 (the data of a torus for $PGL_2$).** Let $G = PGL_2$ and $\chi = \{(T, \mu), (T, \mu^{-1})\}$. If $\mu^2 \ne 1$, then $L^2_\chi$ is the continuous spectrum built from the induced representations $I(\mu, s)$ and $I(\mu^{-1}, s)$, and by Section 3.5 of Chapter 3, $J^T_\chi(f)$ is the sum of a term linear in $T$ and the integral of the trace of $M(iy)^{-1}M'(iy) I(\mu, iy, f)$. If $\mu^2 = 1$, then $L^2_\chi$ contains in addition the one dimensional residual representation $\mu \circ \det$. Then $J^T_\chi(f)$ contains in addition $\mu(f)$ and the sum of a term that oscillates in $T$ and a term that decays like $e^{-T}$. By Corollary 4.6.6 below this sum is constant in $T$, and Chapter 3 computes it as its limit as $T \to \infty$, which is $\frac14 \mathrm{tr}(M(0) I(\mu, 0, f))$. Summing over $\chi$ gives the spectral side of Theorem 3.6.1 of Chapter 3, and Example 4.5.9 gives its cuspidal terms.

**Example 4.5.11 (the residual spectrum of $GL_n$).** Let $G = GL_n$, let $n = mb$, and let $\sigma$ be a cuspidal automorphic representation of $GL_m(\mathbb{A})$. Let $\chi$ be the datum of $(GL_m \times \dots \times GL_m, \sigma \otimes \dots \otimes \sigma)$ with $b$ factors. Moeglin and Waldspurger proved that the discrete spectrum of $L^2_\chi$ is one irreducible representation, the Speh representation $J(\sigma, b)$, obtained as an iterated residue of Eisenstein series at the point $(\frac{b-1}{2}, \frac{b-3}{2}, \ldots, \frac{1-b}{2})$. Its local components are the Langlands quotients of the corresponding induced representations. Data of any other form contribute no discrete spectrum. So the discrete spectrum of $GL_n$ is the sum of the cuspidal spectrum and the representations $J(\sigma, b)$ with $b > 1$, each with multiplicity one. See Moeglin and Waldspurger, *Le spectre résiduel de GL(n)*, Annales Scientifiques de l'École Normale Supérieure 22 (1989). For $n = 2$, $m = 1$ and $b = 2$ these are the characters $\mu \circ \det$ of Example 4.5.10.

**Remark 4.5.12 (the fine spectral expansion).** The analogue of Proposition 4.4.9 on the spectral side is Example 4.5.9: data that live on $G$ itself give traces. For the other data, Arthur computed $J_\chi(f)$, the value at the point $T_0$ of Section 4.6, in *On a family of distributions obtained from Eisenstein series I, II*, American Journal of Mathematics 104 (1982). The result is a sum over standard Levi subgroups $L$, over elements of the Weyl group, and over integrals on the imaginary dual of $\mathfrak{a}_L$, of traces of operators built from the induced representations $I_P(\lambda, f)$ and the logarithmic derivatives of intertwining operators. The terms without integrals form the discrete part
$$I_{\mathrm{disc}}(f) = \sum_L \frac{|W_0^L|}{|W_0^G|} \sum_{s \in W(\mathfrak{a}_L)_{\mathrm{reg}}} |\det(s - 1)_{\mathfrak{a}_L^G}|^{-1} \, \mathrm{tr}\big(M_P(s, 0) \, I_{P, \mathrm{disc}}(0, f)\big),$$
where $P$ is a parabolic subgroup with Levi component $L$, $W(\mathfrak{a}_L)_{\mathrm{reg}}$ is the set of Weyl elements acting on $\mathfrak{a}_L$ without fixed points in $\mathfrak{a}_L^G$, $I_{P, \mathrm{disc}}(0, f)$ is the representation induced from the discrete spectrum of $L$, and $M_P(s, 0)$ is the intertwining operator. See Arthur's notes, Section 21. For $L = G$ the term is $\mathrm{tr} \, R_{\mathrm{disc}}(f)$. For $PGL_2$ and $L = T$ the coefficient is $\frac12 \cdot \frac12 = \frac14$, since $s$ acts by $-1$ on the line $\mathfrak{a}_T^G$ and $|\det(s - 1)| = 2$. This is the coefficient of $\mathrm{tr}(M(0) I(\mu, 0, f))$ in Theorem 3.6.1 of Chapter 3.
