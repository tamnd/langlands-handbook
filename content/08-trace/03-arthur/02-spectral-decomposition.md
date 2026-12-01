---
title: The spectral decomposition of Langlands
nodes: []
sources: [JL70]
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## The spectral decomposition of Langlands

This section describes the orthogonal complement of the cuspidal spectrum in $L^2(X_G)$. It is the sum of a residual part, spanned by the functions $\chi(\det x)$ with $\chi^2 = 1$, and a continuous part, made of wave packets of Eisenstein series on the unitary axis. The tool is the pseudo-Eisenstein series of Selberg and Langlands: an incomplete theta series built from a compactly supported function on $N(\mathbb{A}) T(F) \backslash G(\mathbb{A})$. Pseudo-Eisenstein series span the complement of the cusp forms, and their inner products can be computed by unfolding. Given the continuation of Theorem 3.1.7 and the growth of Eisenstein series in vertical strips, a shift of contour gives the decomposition. We prove the formula for the norm of a pseudo-Eisenstein series and sketch the rest. At the end we state the resulting expansion of the kernel $K(x, y)$, which is the starting point of the spectral side of the trace formula.

### Reduction theory

We need one fact from reduction theory. For $x \in G(\mathbb{A})$ put $H_{\max}(x) = \sup_{\delta \in G(F)} H(\delta x)$. By part 3 of Lemma 3.1.2 the supremum is finite, and it is a function on $X_G$.

**Lemma 3.2.1 (reduction theory).** The function $H_{\max}$ is bounded below on $X_G$, and the set $\{x \in X_G : H_{\max}(x) \le c\}$ is compact for every $c \in \mathbb{R}$.

Lean: not stated yet

This is the theory of Siegel sets for $GL_2$, Proposition 2.3.6 and Corollary 2.3.7 of Volume 5. See also Godement, *Domaines fondamentaux des groupes arithmétiques* (Séminaire Bourbaki 257), and Borel, *Introduction aux groupes arithmétiques*. For $F = \mathbb{Q}$ and $x$ with $x_f \in K_f$, it says that $\max_\gamma \mathrm{Im}(\gamma z)$ is bounded below on $\mathbb{H}$, by $\sqrt{3}/2$, and that the part of $\Gamma \backslash \mathbb{H}$ below a given height is compact. The supremum is attained: by part 1 of Lemma 3.1.2, if $H(\delta x) > 0$ for one coset $B(F) \delta$, then this coset is unique.

### Pseudo-Eisenstein series

Let $\mathcal{P}$ be the space of smooth right $K$-finite functions $\Phi$ on $N(\mathbb{A}) T(F) \backslash G(\mathbb{A})$ with compact support modulo $N(\mathbb{A}) T(F)$. Since $N(\mathbb{A}) T(F) \backslash G(\mathbb{A})$ fibers over the compact group $F^\times \backslash \mathbb{A}^1$ times $K$, up to the finite group $T(F) \cap K$, the support condition means that there are constants $c_1 \le c_2$ with $\Phi(x) = 0$ unless $c_1 \le H(x) \le c_2$. We use on $N(\mathbb{A}) T(F) \backslash G(\mathbb{A})$ the measure that corresponds to $|a|^{-1} d^\times a \, dk$ in the coordinates $x = n \, m(a) \, k$, with $a \in F^\times \backslash \mathbb{A}^\times$.

**Definition 3.2.2 (pseudo-Eisenstein series).** For $\Phi \in \mathcal{P}$ the *pseudo-Eisenstein series* is
$$\theta_\Phi(x) = \sum_{\delta \in B(F) \backslash G(F)} \Phi(\delta x).$$

**Lemma 3.2.3 (support and adjointness).** Let $\Phi \in \mathcal{P}$ vanish outside $c_1 \le H \le c_2$.
1. For each $x$ the sum defining $\theta_\Phi(x)$ has at most finitely many nonzero terms, and $\theta_\Phi$ is smooth on $X_G$.
2. If $H_{\max}(x) > \max(c_2, -c_1)$, then $\theta_\Phi(x) = 0$. So $\theta_\Phi$ has compact support on $X_G$.
3. For each locally integrable function $\varphi$ on $X_G$,
$$\int_{X_G} \varphi(x) \overline{\theta_\Phi(x)} \, dx = \int_{N(\mathbb{A}) T(F) \backslash G(\mathbb{A})} \varphi_B(x) \overline{\Phi(x)} \, dx.$$

Lean: not stated yet

*Proof.* Part 1 follows from Proposition 3.1.4, since $|\Phi(y)| \le C e^{\lambda (H(y) - c_1)}$ for any $\lambda > 1$. For part 2, let $H_{\max}(x) = H(\delta_0 x) > \max(c_2, -c_1)$. Then $\Phi(\delta_0 x) = 0$ since $H(\delta_0 x) > c_2$. For $\delta \notin B(F) \delta_0$ part 1 of Lemma 3.1.2, applied to $\gamma = \delta \delta_0^{-1}$ and the point $\delta_0 x$, gives $H(\delta x) \le -H(\delta_0 x) < c_1$, so $\Phi(\delta x) = 0$. Hence $\theta_\Phi(x) = 0$, and the support of $\theta_\Phi$ lies in the compact set $\{H_{\max} \le \max(c_2, -c_1)\}$ of Lemma 3.2.1. For part 3, unfold the sum over $B(F) \backslash G(F)$. This gives the integral of $\varphi \bar \Phi$ over $B(F) \backslash G(\mathbb{A})$. The function $\Phi$ is invariant under $N(\mathbb{A})$ on the left, so the integral over $N(F) \backslash N(\mathbb{A})$, a set of volume $1$, replaces $\varphi$ by $\varphi_B$. The exchanges are allowed because $\theta_{|\Phi|}$ is bounded with compact support, so the same computation with $|\varphi|$ and $|\Phi|$ is finite. $\square$

**Corollary 3.2.4 (the cuspidal subspace).** The space $L^2_{\mathrm{cusp}}(X_G)$ of Definition 2.1.5 is the orthogonal complement in $L^2(X_G)$ of the pseudo-Eisenstein series $\theta_\Phi$, $\Phi \in \mathcal{P}$.

Lean: not stated yet

*Proof.* Let $\varphi \in L^2(X_G)$. By part 3 of Lemma 3.2.3, $\varphi$ is orthogonal to all $\theta_\Phi$ if and only if $\int \varphi_B \bar \Phi = 0$ for all $\Phi \in \mathcal{P}$. The function $\varphi_B$ is locally integrable on $N(\mathbb{A}) T(F) \backslash G(\mathbb{A})$, and the space $\mathcal{P}$ is dense in the compactly supported continuous functions there, for the topology of uniform convergence on compact sets with supports in a fixed compact set. So the condition holds if and only if $\varphi_B(x) = 0$ for almost all $x$, which is the definition of a cuspidal function. $\square$

### The spectral expansion of a pseudo-Eisenstein series

For $\Phi \in \mathcal{P}$, $\mu \in \Omega$ and $s \in \mathbb{C}$ define a function $\hat \Phi_\mu(s)$ on $G(\mathbb{A})$ by
$$\hat \Phi_\mu(s)(x) = e^{-s H(x)} \int_{F^\times \backslash \mathbb{A}^\times} \Phi(m(a) x) \, \mu(a)^{-1} |a|^{-s - 1/2} \, d^\times a.$$
The integral is over a compact set, so $\hat \Phi_\mu(s)$ is an entire function of $s$ with values in $\mathcal{H}(\mu)$. Indeed, the substitution $a \mapsto a b^{-1}$ shows that the integral, as a function of $x$, transforms by $\mu(b) |b|^{s + 1/2}$ under $m(b)$, and dividing by $e^{s H}$ leaves $\mu(b) |b|^{1/2}$. On $K$ we have $H = 0$, so $\hat \Phi_\mu(s)(k)$ is the Mellin transform of $a \mapsto \Phi(m(a) k)$. Integration by parts in the variable $|a|$ shows that $\|\hat \Phi_\mu(s)\|$ decays faster than any power of $|\mathrm{Im}(s)|$, uniformly for $\mathrm{Re}(s)$ in a compact set. The functions $\hat \Phi_\mu(s)$ are the Fourier coefficients of $\Phi$ along the compact group $F^\times \backslash \mathbb{A}^1$, and for smooth $\Phi$ the sum over $\mu$ of their norms converges rapidly. For $F = \mathbb{Q}$ and $\Phi$ invariant under $K_f$, only $\mu = 1$ occurs, because $\mathbb{A}^\times = \mathbb{Q}^\times \mathbb{R}_{>0} \hat{\mathbb{Z}}^\times$.

Mellin inversion on $\mathbb{R}_{>0}$ and Fourier inversion on $F^\times \backslash \mathbb{A}^1$, which has volume $1$, give for each $\sigma \in \mathbb{R}$
$$\Phi(x) = \sum_{\mu \in \Omega} \frac{1}{2\pi i} \int_{\mathrm{Re}(s) = \sigma} \hat \Phi_\mu(s)_s(x) \, ds.$$
Here $\hat \Phi_\mu(s)_s = \hat \Phi_\mu(s) e^{s H}$ as in Definition 3.1.3. Take $\sigma > 1/2$ and sum over $B(F) \backslash G(F)$. By Proposition 3.1.4 and the rapid decay of $\hat \Phi_\mu(s)$, all the sums and integrals converge absolutely, so
$$\theta_\Phi(x) = \sum_{\mu \in \Omega} \frac{1}{2\pi i} \int_{\mathrm{Re}(s) = \sigma} E(x, \hat \Phi_\mu(s), s) \, ds.$$
This is the expansion of $\theta_\Phi$ in Eisenstein series off the unitary axis. To move the contour to $\mathrm{Re}(s) = 0$ we need two facts beyond Proposition 3.1.4: the meromorphic continuation, with the single pole at $s = 1/2$ of part 4 of Theorem 3.1.7, and a bound for $E(x, \phi, s)$ of polynomial growth in $|\mathrm{Im}(s)|$ for $0 \le \mathrm{Re}(s) \le \sigma$ and $|\mathrm{Im}(s)| \ge 1$, locally uniformly in $x$. The second fact is also part of the theory of Langlands; see Section 7 of Arthur's notes and Section 3 of Gelbart and Jacquet. Over $\mathbb{Q}$ and for $\phi = \phi^\circ$ it follows from the integral formula behind Proposition 3.1.9 and the Stirling bound for $\Gamma$.

For $y \in \mathbb{R}$ and $\mu \in \Omega$ put
$$A_\mu(y) = \hat \Phi_\mu(iy) + M(-iy) \hat \Phi_{\mu^{-1}}(-iy) \in \mathcal{H}(\mu).$$

**Proposition 3.2.5 (spectral expansion of a pseudo-Eisenstein series).** Assume Theorem 3.1.7 and the bound in vertical strips just described. Let $\Phi \in \mathcal{P}$. Then:
1. The expansion
$$\theta_\Phi(x) = \sum_{\chi^2 = 1} c_\chi \langle \theta_\Phi, \chi \circ \det \rangle \chi(\det x) + \sum_{\mu \in \Omega} \frac{1}{2\pi} \int_\mathbb{R} E(x, \hat \Phi_\mu(iy), iy) \, dy$$
holds, where $c_\chi$ is the constant of part 4 of Theorem 3.1.7.
2. For $\psi \in \mathcal{H}(\mu)$ we have $\langle \theta_\Phi, E(\cdot, \psi, iy) \rangle = \langle A_\mu(y), \psi \rangle$. The continuous part of the expansion equals $\frac{1}{4\pi} \sum_\mu \int_\mathbb{R} E(x, A_\mu(y), iy) \, dy$.
3. With $c_\chi = \mathrm{vol}(X_G)^{-1}$, which is proved in Example 3.3.9,
$$\|\theta_\Phi\|^2 = \sum_{\chi^2 = 1} \frac{|\langle \theta_\Phi, \chi \circ \det \rangle|^2}{\mathrm{vol}(X_G)} + \frac{1}{4\pi} \sum_{\mu \in \Omega} \int_\mathbb{R} \|A_\mu(y)\|^2 \, dy.$$

Lean: not stated yet

*Proof.* For part 1 shift the contour from $\mathrm{Re}(s) = \sigma$ to $\mathrm{Re}(s) = 0$. The bound in vertical strips and the rapid decay of $\hat \Phi_\mu(s)$ make the horizontal integrals tend to $0$. The only pole crossed is at $s = 1/2$, for $\mu = \chi$ with $\chi^2 = 1$, with residue $c_\chi \langle \hat \Phi_\chi(1/2), \phi_\chi \rangle \chi(\det x)$. Since $H = 0$ on $K$ and $\chi(\det m(a) k) = \chi(a) \chi(\det k)$,
$$\langle \hat \Phi_\chi(1/2), \phi_\chi \rangle = \int_K \int_{F^\times \backslash \mathbb{A}^\times} \Phi(m(a) k) \chi(a) |a|^{-1} \chi(\det k) \, d^\times a \, dk = \int \Phi(x) \chi(\det x) \, dx,$$
the last integral over $N(\mathbb{A}) T(F) \backslash G(\mathbb{A})$. The function $\chi \circ \det$ is its own constant term, and $\chi$ is real, so part 3 of Lemma 3.2.3 identifies this with $\langle \theta_\Phi, \chi \circ \det \rangle$. On $\mathrm{Re}(s) = 0$ write $s = iy$, so $ds = i \, dy$. This proves part 1.

For part 2, let $\psi \in \mathcal{H}(\mu)$. The function $E(\cdot, \psi, iy)$ is smooth of moderate growth and $\theta_\Phi$ has compact support, so part 3 of Lemma 3.2.3 applies with $\varphi = E(\cdot, \psi, iy)$, and the constant term $\psi_{iy} + (M(iy)\psi)_{-iy}$ of Theorem 3.1.7 appears. In the coordinates $x = m(a) k$,
$$\int \Phi \, \overline{\psi_{iy}} = \int_K \int_{F^\times \backslash \mathbb{A}^\times} \Phi(m(a) k) \overline{\mu(a)} |a|^{-iy + 1/2} |a|^{-1} \overline{\psi(k)} \, d^\times a \, dk = \langle \hat \Phi_\mu(iy), \psi \rangle.$$
In the same way, since $M(iy)\psi \in \mathcal{H}(\mu^{-1})$, the second term gives $\langle \hat \Phi_{\mu^{-1}}(-iy), M(iy) \psi \rangle$, and by part 3 of Theorem 3.1.7 this is $\langle M(-iy) \hat \Phi_{\mu^{-1}}(-iy), \psi \rangle$. The sum is $\langle A_\mu(y), \psi \rangle$. For the second claim, the functional equation $E(x, M(s)\phi, -s) = E(x, \phi, s)$ at $s = -iy$ gives
$$E(x, M(-iy) \hat \Phi_{\mu^{-1}}(-iy), iy) = E(x, \hat \Phi_{\mu^{-1}}(-iy), -iy).$$
Under the change of variables $\mu \mapsto \mu^{-1}$, $y \mapsto -y$, the sum over $\mu$ and the integral over $y$ of the right side become the continuous part of part 1. So $\sum_\mu \int E(x, A_\mu(y), iy) \, dy$ is twice the sum $\sum_\mu \int E(x, \hat \Phi_\mu(iy), iy) \, dy$.

For part 3 take the inner product of part 1 with $\theta_\Phi$. The integrals may be exchanged, because $\theta_\Phi$ has compact support and the integrand is bounded there by a rapidly decreasing function of $y$. The residual part gives the first sum. The continuous part gives
$$\frac{1}{2\pi} \sum_\mu \int_\mathbb{R} \overline{\langle \theta_\Phi, E(\cdot, \hat \Phi_\mu(iy), iy) \rangle} \, dy = \frac{1}{2\pi} \sum_\mu \int_\mathbb{R} \langle \hat \Phi_\mu(iy), A_\mu(y) \rangle \, dy.$$
Now $M(iy) A_\mu(y) = M(iy) \hat \Phi_\mu(iy) + \hat \Phi_{\mu^{-1}}(-iy) = A_{\mu^{-1}}(-y)$, by $M(iy) M(-iy) = 1$. Hence, using that $M(-iy)$ and $M(iy)$ are adjoint,
$$\langle M(-iy) \hat \Phi_{\mu^{-1}}(-iy), A_\mu(y) \rangle = \langle \hat \Phi_{\mu^{-1}}(-iy), A_{\mu^{-1}}(-y) \rangle.$$
After the change of variables $\mu \mapsto \mu^{-1}$, $y \mapsto -y$, the sum and integral of the right side equal the sum and integral of $\langle \hat \Phi_\mu(iy), A_\mu(y) \rangle$. So $\sum_\mu \int \|A_\mu(y)\|^2 dy$ is twice $\sum_\mu \int \langle \hat \Phi_\mu(iy), A_\mu(y) \rangle dy$, and the continuous part of $\|\theta_\Phi\|^2$ is $\frac{1}{4\pi} \sum_\mu \int \|A_\mu(y)\|^2 dy$. $\square$

The factor $\frac{1}{4\pi}$ is $\frac{1}{2} \cdot \frac{1}{2\pi}$. The $\frac{1}{2\pi}$ is the Plancherel measure of the Mellin transform on $\mathbb{R}_{>0}$, and the $\frac12$ is the factor $n_P^{-1}$ in Theorem 7.2(b) of Arthur's notes. It appears because the pair $(\mu, iy)$ and the pair $(\mu^{-1}, -iy)$ give the same Eisenstein series, by the functional equation. The function $y \mapsto A_\mu(y)$ is therefore determined by its values for $y \ge 0$, and the relation $M(iy) A_\mu(y) = A_{\mu^{-1}}(-y)$ expresses this.

### The decomposition

Let $L^2_{\mathrm{res}}(X_G)$ be the span of the functions $\chi \circ \det$ with $\chi^2 = 1$. It is a finite sum of one dimensional representations. Let $\widehat{\mathcal{H}}(\mu)$ be the completion of $\mathcal{H}(\mu)$. Let $\mathcal{L}$ be the Hilbert space of families $(F_\mu)_{\mu \in \Omega}$ of measurable functions $F_\mu : \mathbb{R} \to \widehat{\mathcal{H}}(\mu)$ with $F_{\mu^{-1}}(-y) = M(iy) F_\mu(y)$ for almost all $y$, and with the norm $\|F\|^2 = \frac{1}{4\pi} \sum_\mu \int \|F_\mu(y)\|^2 dy$. The group $G(\mathbb{A})$ acts on $\mathcal{L}$ by $(g F)_\mu(y) = I(\mu, iy, g) F_\mu(y)$. This action keeps the relation between $F_\mu$ and $F_{\mu^{-1}}$, by the intertwining property of Proposition 3.1.5.

**Theorem 3.2.6 (Langlands).** There is an orthogonal decomposition
$$L^2(X_G) = L^2_{\mathrm{cusp}}(X_G) \oplus L^2_{\mathrm{res}}(X_G) \oplus L^2_{\mathrm{cont}}(X_G),$$
stable under $G(\mathbb{A})$, such that the map that sends $\theta_\Phi$ to the family $(A_\mu)_\mu$ extends to a $G(\mathbb{A})$-equivariant isometry of $L^2_{\mathrm{cont}}(X_G)$ onto $\mathcal{L}$. For $\varphi$ in $L^2_{\mathrm{cont}}$ and of compact support, the image is $F_\mu(y) = \sum_\psi \langle \varphi, E(\cdot, \psi, iy) \rangle \psi$, the sum over an orthonormal basis of $\mathcal{H}(\mu)$, and the inverse map is $F \mapsto \frac{1}{4\pi} \sum_\mu \int E(x, F_\mu(y), iy) \, dy$, as a limit in $L^2$.

Lean: not stated yet

*Sketch of proof.* By Corollary 3.2.4 the closed span of the $\theta_\Phi$ is the orthogonal complement of $L^2_{\mathrm{cusp}}$. On this span, part 3 of Proposition 3.2.5, applied to $\Phi + \Phi'$ and polarized, shows that $\theta_\Phi \mapsto (\langle \theta_\Phi, \chi \circ \det \rangle)_\chi \oplus (A_\mu)_\mu$ preserves inner products. So it extends to an isometry of the closure. The family $(A_\mu)$ lies in $\mathcal{L}$, by the relation $M(iy) A_\mu(y) = A_{\mu^{-1}}(-y)$ of the proof. The equivariance follows from the intertwining property of $M$ and from $\widehat{(R(g)\Phi)}_\mu(s) = I(\mu, s, g) \hat \Phi_\mu(s)$. Let $L^2_{\mathrm{cont}}$ be the orthogonal complement of $L^2_{\mathrm{res}}$ in the closed span of the $\theta_\Phi$. The functions $\chi \circ \det$ lie in this closed span, by Corollary 3.2.4. Indeed, let $\varphi$ be the orthogonal projection of $\chi \circ \det$ to $L^2_{\mathrm{cusp}}$. It satisfies $R(g) \varphi = \chi(\det g) \varphi$ for all $g$, so $\varphi \cdot (\chi \circ \det)^{-1}$ is invariant under all right translations, and $\varphi = c \, \chi \circ \det$ for a constant $c$. A cuspidal function has constant term $0$, and $\chi \circ \det$ is its own constant term, so $c = 0$. The remaining point is that the image is all of $\mathcal{L}$. It is a closed $G(\mathbb{A})$-stable subspace, and the functions $A_\mu$ already separate the elements of $\mathcal{L}$, since $\hat \Phi_\mu(iy)$ runs through a dense set of smooth functions of $y$ with values in $\mathcal{H}(\mu)$. We refer to Langlands, Lecture Notes in Mathematics 544, Chapter 7, to Arthur's notes, Theorem 7.2(b), and to Gelbart and Jacquet, Section 3, for the details. $\square$

**Remark 3.2.7.** For $PGL_2$ the residual spectrum is very small: it consists of the one dimensional representations $\chi \circ \det$ with $\chi^2 = 1$, which are the residues of Eisenstein series at $s = 1/2$. For a general reductive group the analogue of Theorem 3.2.6 is Langlands' theorem: $L^2$ is a direct integral over associate classes of cuspidal data, and the residual spectrum is spanned by iterated residues of Eisenstein series in several variables. For $GL_n$ the residual spectrum is known by the theorem of Moeglin and Waldspurger, *Le spectre résiduel de GL(n)*. The constant $n_P^{-1}$ in the continuous part is the reciprocal of the number of chambers in $\mathfrak{a}_P$; for $PGL_2$ the space $\mathfrak{a}_B$ is a line and there are two chambers, the half lines.

**Example 3.2.8 (the expansion of Roelcke and Selberg).** Let $F = \mathbb{Q}$ and let $\varphi$ be a function on $X_G$ that is right invariant under $K = PO(2) \times PGL_2(\hat{\mathbb{Z}})$. Then $\varphi$ is a function on $\Gamma \backslash \mathbb{H}$, with $\Gamma = PSL_2(\mathbb{Z})$, and the measure on $X_G$ becomes the measure $d\mu$ of Lemma 1.7.1, since $X_G / (PSO(2) \times PGL_2(\hat{\mathbb{Z}})) = \Gamma \backslash PSL_2(\mathbb{R}) / PSO(2)$ by Lemma 3.7.1. The element $\mathrm{diag}(-1, 1)$ of $PO(2)$ acts on this quotient by $z \mapsto -\bar z$, so $\varphi$ is even: $\varphi(-\bar z) = \varphi(z)$. Only $\mu = 1$ and $\chi = 1$ occur, and $\mathcal{H}(1)^K$ is spanned by the unit vector $\phi^\circ$. By Example 3.1.8, $E(\cdot, \phi^\circ, iy) = E_{\mathrm{cl}}(\cdot, \frac12 + iy)$. Theorem 3.2.6 and Theorem 2.1.6 give, for $\varphi$ smooth with compact support on $\Gamma \backslash \mathbb{H}$,
$$\varphi(z) = \frac{3}{\pi} \langle \varphi, 1 \rangle + \sum_j \langle \varphi, u_j \rangle u_j(z) + \frac{1}{4\pi} \int_\mathbb{R} \langle \varphi, E_{\mathrm{cl}}(\cdot, \tfrac12 + ir) \rangle E_{\mathrm{cl}}(z, \tfrac12 + ir) \, dr,$$
where $u_j$ runs through an orthonormal basis of the even Maass cusp forms. For a function on $\Gamma \backslash \mathbb{H}$ that is not even, the same formula holds with all Maass cusp forms, by the same argument with $PSO(2)$ in place of $PO(2)$; Section 3.7 uses this form. This is the classical expansion of Roelcke and Selberg; compare Iwaniec, *Spectral methods of automorphic forms*, Theorem 7.3, which has the same factor $\frac{1}{4\pi}$. The factor $\frac{3}{\pi}$ is $\mathrm{vol}(\Gamma \backslash \mathbb{H})^{-1}$.

### The kernel

Let $f \in C_c^\infty(G(\mathbb{A}))$ and let $K(x, y) = \sum_{\gamma \in G(F)} f(x^{-1} \gamma y)$ be the kernel of $R(f)$, as in Lemma 2.1.4. We assume that $f$ is $K$-finite on both sides. Then $R(f)$ maps $L^2(X_G)$ into a finite sum of $K$-types, and $I(\mu, s, f) = \int f(g) I(\mu, s, g) \, dg$ is an operator of finite rank on $\mathcal{H}(\mu)$, nonzero for only finitely many $\mu$ when $F = \mathbb{Q}$. The decomposition of Theorem 3.2.6 gives a decomposition of $R(f)$, and so a decomposition of its kernel.

**Proposition 3.2.9 (spectral expansion of the kernel).** For $f$ as above,
$$K(x, y) = K_{\mathrm{cusp}}(x, y) + K_{\mathrm{res}}(x, y) + K_{\mathrm{cont}}(x, y),$$
where $K_{\mathrm{cusp}}(x, y) = \sum_\pi \sum_{\varphi} (R(f)\varphi)(x) \overline{\varphi(y)}$ is the kernel of Lemma 2.3.3, with $\varphi$ running through an orthonormal basis of the space of each cuspidal $\pi$,
$$K_{\mathrm{res}}(x, y) = \frac{1}{\mathrm{vol}(X_G)} \sum_{\chi^2 = 1} \chi(f) \, \chi(\det x) \chi(\det y), \qquad \chi(f) = \int_{G(\mathbb{A})} f(g) \chi(\det g) \, dg,$$
and
$$K_{\mathrm{cont}}(x, y) = \frac{1}{4\pi} \sum_{\mu \in \Omega} \int_\mathbb{R} \sum_{\psi} E(x, I(\mu, iy, f) \psi, iy) \, \overline{E(y, \psi, iy)} \, dy,$$
with $\psi$ running through an orthonormal basis of $\mathcal{H}(\mu)$. The sums and integrals converge absolutely and locally uniformly in $(x, y)$.

Lean: not stated yet

The formal derivation is immediate from Theorem 3.2.6: the operator $R(f)$ acts on $\mathcal{L}$ by $I(\mu, iy, f)$ in each fiber. The convergence is a further point, which Selberg settled by functional analysis: one writes $f$ as a finite sum of convolutions $f_1 * f_2$, with $f_i$ smooth of large but finite differentiability, and applies the Cauchy-Schwarz inequality to the kernels of $R(f_1)$ and $R(f_2)^*$. Then the diagonal values $\sum_\psi |E(x, I(\mu, iy, f_i)\psi, iy)|^2$ are integrable in $y$ because the spectral expansion of the positive kernel of $R(f_i) R(f_i)^*$ on the diagonal is bounded by its geometric value. See Arthur's notes, the discussion of (7.6), and Duflo and Labesse, *Sur la formule des traces de Selberg*, for the factorization. The residual kernel needs no proof: $R(f)$ acts on the line spanned by $\chi \circ \det$ by the scalar $\chi(f)$, and the unit vector of this line is $\mathrm{vol}(X_G)^{-1/2} \chi \circ \det$.

The diagonal values of the three kernels are not integrable on $X_G$ in general. The cuspidal kernel is integrable, by Theorem 2.1.6 and Lemma 2.3.3. The residual kernel is bounded, hence integrable. The continuous kernel at $x = y$ grows in the cusp like $e^{H(x)}$ times a factor that depends on $f$: the constant term of $E(x, \psi, iy)$ has two terms of size $e^{H(x)/2}$. This is the divergence that the geometric side showed in Section 2.1, seen now from the spectral side. The next section removes both divergences at once.
