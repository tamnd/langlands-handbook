---
title: Eisenstein series
nodes: []
sources: [JL70]
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## Eisenstein series

The continuous spectrum of $L^2(X_G)$ is made of Eisenstein series. This section defines them for $G = PGL_2$, proves that they converge in a half plane, and computes their constant terms. The constant term contains a second function, the intertwining operator $M(s)$, and for unramified data $M(s)$ is a quotient of $L$-functions. The meromorphic continuation of Eisenstein series and their functional equation are the deep part of the theory, due to Selberg for $SL_2(\mathbb{Z})$ and to Langlands in general. We state them with references. Over $\mathbb{Q}$ and for the spherical vector we prove them, because there the Eisenstein series is an Epstein zeta function, and Volume 3 has the functional equation of these functions.

### Notation and measures

We keep the notation of Chapter 2. So $F$ is a number field, $\mathbb{A}$ is its ring of adeles, $G = PGL_2$, and $X_G = G(F) \backslash G(\mathbb{A})$. The subgroups $B$, $T$ and $N$ of $G$ are the images of the upper triangular, the diagonal and the upper unipotent matrices, and $K = \prod_v K_v$ with $K_v = PGL_2(\mathcal{O}_v)$, $PO(2)$ or $PU(2)$. We put
$$n(u) = \begin{pmatrix} 1 & u \\ 0 & 1 \end{pmatrix}, \qquad m(a) = \begin{pmatrix} a & 0 \\ 0 & 1 \end{pmatrix}, \qquad w = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}.$$
Each element of $T$ is $m(a)$ for a unique $a$, and $w \, m(a) \, w = m(a^{-1})$ in $G$. Also $m(a) \, n(u) \, m(a)^{-1} = n(au)$.

On $\mathbb{A}$ we use the Haar measure $du$ for which $\mathrm{vol}(F \backslash \mathbb{A}) = 1$. It is the self-dual measure for the standard character of $F \backslash \mathbb{A}$ (Volume 3, Section 5.3), and the Fourier transform $\hat \phi(\eta) = \int_\mathbb{A} \phi(u) \psi(u \eta) \, du$ satisfies the Poisson summation formula of Theorem 5.3.4 of Volume 3. We give $N(\mathbb{A}) \cong \mathbb{A}$ the same measure $dn$. On $\mathbb{A}^\times$ we use the measure $d^\times a$ that is the product of Tate's local measures (Volume 3, Definition 5.4.3) divided by the volume $\kappa$ of Proposition 5.4.4 of Volume 3. Then the quotient measure on $F^\times \backslash \mathbb{A}^1$ has total mass $1$, where $\mathbb{A}^1$ is the group of ideles of norm $1$, and $d^\times a = d^\times a^1 \, dt/t$ under the isomorphism $\mathbb{A}^\times \cong \mathbb{A}^1 \times \mathbb{R}_{>0}$ of Volume 3. For $F = \mathbb{Q}$ we have $\kappa = 1$, so nothing changes. On $K$ we use the Haar measure $dk$ of total mass $1$. The Iwasawa decomposition $G(\mathbb{A}) = N(\mathbb{A}) T(\mathbb{A}) K$ gives the Haar measure
$$\int_{G(\mathbb{A})} f(x) \, dx = \int_{N(\mathbb{A})} \int_{\mathbb{A}^\times} \int_K f(n \, m(a) \, k) \, |a|^{-1} \, dn \, d^\times a \, dk,$$
because $|a|^{-1} dn \, d^\times a$ is a left Haar measure on $B(\mathbb{A})$. This is a product of local measures of the same form. At almost all places $v$ the local measure gives $K_v$ the volume $1$, as Definition 2.1.1 requires. We give $X_G$ the quotient measure.

For $F = \mathbb{Q}$ and a function supported on the identity component $PSL_2(\mathbb{R})$ of $PGL_2(\mathbb{R})$, the real factor of this measure is $d\mu(z) \, dk$, where $d\mu = y^{-2} dx \, dy$ and $dk$ has mass $1$ on $PSO(2)$. This is the measure of Lemma 1.7.1. Indeed, the elements $n(x) m(a) k$ with $a > 0$ and $k \in PSO(2)$ cover $PSL_2(\mathbb{R})$ once, and so do the elements with $a < 0$ and $k \notin PSO(2)$. Each family has half of the mass of $PO(2)$, and $n(x) m(a) \cdot i = x + ia$ for $a > 0$.

### The height function

For each place $v$ we use a norm on $F_v^2$. At a finite place $\|(\xi_1, \xi_2)\|_v = \max(|\xi_1|_v, |\xi_2|_v)$. At a real place $\|\xi\|_v = (\xi_1^2 + \xi_2^2)^{1/2}$. At a complex place $\|\xi\|_v = |\xi_1|^2 + |\xi_2|^2$, which is compatible with the normalized absolute value $|z|_v = |z|^2$. The group $GL_2(\mathcal{O}_v)$, $O(2)$ or $U(2)$ keeps this norm. For $\xi \in \mathbb{A}^2$ with $\|\xi\|_v = 1$ for almost all $v$ put $\|\xi\|_\mathbb{A} = \prod_v \|\xi\|_v$. Let $e_2 = (0, 1)$.

**Lemma 3.1.1 (the height).** Let $x \in G(\mathbb{A})$ and write $x = n \, m(a) \, k$ with $n \in N(\mathbb{A})$, $a \in \mathbb{A}^\times$ and $k \in K$. Then $|a|_\mathbb{A}$ depends only on $x$. The function $H(x) = \log |a|_\mathbb{A}$ satisfies
$$H(x) = \log |\det \tilde x|_\mathbb{A} - 2 \log \|e_2 \tilde x\|_\mathbb{A}$$
for each lift $\tilde x \in GL_2(\mathbb{A})$ of $x$, and $H(n \, m(b) \, x \, k) = \log|b|_\mathbb{A} + H(x)$ for $n \in N(\mathbb{A})$, $b \in \mathbb{A}^\times$ and $k \in K$. In particular $H(\gamma x) = H(x)$ for $\gamma \in B(F)$.

Lean: not stated yet

*Proof.* The right side of the formula does not change if $\tilde x$ is replaced by $z \tilde x$ with $z \in \mathbb{A}^\times$, since both terms change by $2 \log|z|_\mathbb{A}$. It does not change under $\tilde x \mapsto \tilde x k$ for $k$ in the maximal compact subgroup of $GL_2(\mathbb{A})$, since $|\det k|_\mathbb{A} = 1$ and $k$ keeps each local norm. For $\tilde x = n(u) m(a)$ we have $e_2 \tilde x = e_2$ and $\det \tilde x = a$, so the right side is $\log|a|_\mathbb{A}$. This proves that $|a|_\mathbb{A}$ depends only on $x$ and the formula. The last two statements follow from $n(u) m(b) n(u') m(a) = n(u + b u') m(ba)$ and from the product formula $|b|_\mathbb{A} = 1$ for $b \in F^\times$. $\square$

We write $H_v(x_v)$ for the local height, defined in the same way at the place $v$, so that $H(x) = \sum_v H_v(x_v)$. The local values at $w \, n(u)$ are used several times below. The bottom row of $w \, n(u)$ is $(1, u)$ and its determinant is $-1$, so
$$H_v(w \, n(u)) = \begin{cases} -2 \log \max(1, |u|_v), & v \text{ finite}, \\ -\log(1 + u^2), & v \text{ real}, \\ -2 \log(1 + |u|^2), & v \text{ complex}. \end{cases}$$

**Lemma 3.1.2 (the height of a translate).**
1. If $\gamma \in G(F)$ and $\gamma \notin B(F)$, then $H(x) + H(\gamma x) \le 0$ for all $x \in G(\mathbb{A})$.
2. For each compact set $C \subset G(\mathbb{A})$ there is a constant $c_C \ge 0$ with $|H(xc) - H(x)| \le c_C$ for all $x \in G(\mathbb{A})$ and $c \in C$.
3. For each compact set $C \subset G(\mathbb{A})$ there is a constant $c'_C$ with $H(\gamma x) \le c'_C$ for all $\gamma \in G(F)$ and $x \in C$.

Lean: not stated yet

*Proof.* For part 1 lift $\gamma$ to $GL_2(F)$ and $x$ to $GL_2(\mathbb{A})$. The row vector $\xi = e_2 \gamma \in F^2$ is the bottom row of $\gamma$. It is not a multiple of $e_2$, because $\gamma \notin B(F)$. So the matrix with rows $e_2$ and $\xi$ has a determinant $c \in F^\times$, and the matrix with rows $e_2 x$ and $\xi x$ has determinant $c \det x$. At each place, $|\det(r_1, r_2)|_v \le \|r_1\|_v \|r_2\|_v$ for two rows $r_1$, $r_2$: this is the ultrametric inequality at a finite place, the inequality of Hadamard at a real place, and its square at a complex place. The product over $v$ and the product formula $|c|_\mathbb{A} = 1$ give $|\det x|_\mathbb{A} \le \|e_2 x\|_\mathbb{A} \|\xi x\|_\mathbb{A}$. Since $|\det \gamma|_\mathbb{A} = 1$, Lemma 3.1.1 gives
$$e^{H(x) + H(\gamma x)} = \frac{|\det x|_\mathbb{A}^2}{\|e_2 x\|_\mathbb{A}^2 \, \|\xi x\|_\mathbb{A}^2} \le 1.$$
For part 2, there is a finite set $S$ of places such that for $v \notin S$ the component $c_v$ is in $K_v$, and for $v \in S$ the components and their inverses have bounded operator norms. So $\|e_2 x c\|_\mathbb{A}$ and $\|e_2 x\|_\mathbb{A}$ differ by a bounded factor, and so do $|\det xc|_\mathbb{A}$ and $|\det x|_\mathbb{A}$. For part 3, $\|e_2 \gamma x\|_\mathbb{A} \ge a_C \|e_2 \gamma\|_\mathbb{A} \ge a_C$ for a constant $a_C > 0$, as in the proof of Proposition 2.1.3, because a nonzero vector of $F^2$ has norm at least $1$ by the product formula. Also $|\det x|_\mathbb{A}$ is bounded on $C$. $\square$

Part 1 is the adelic form of a classical fact: for $\gamma = \pm\left(\begin{smallmatrix} a & b \\ c & d \end{smallmatrix}\right) \in SL_2(\mathbb{Z})$ with $c \ne 0$ we have $\mathrm{Im}(z) \, \mathrm{Im}(\gamma z) = y^2 / |cz + d|^2 \le 1/c^2 \le 1$. A point and its image under $\gamma$ can not both be high in the cusp.

### Induced representations and Eisenstein series

Let $\Omega$ be the set of unitary characters of $F^\times \backslash \mathbb{A}^\times$ that are trivial on the subgroup $\mathbb{R}_{>0}$ of $\mathbb{A}^\times$ used in the decomposition $\mathbb{A}^\times \cong \mathbb{A}^1 \times \mathbb{R}_{>0}$. Each unitary character of $F^\times \backslash \mathbb{A}^\times$ is $\mu |\cdot|^{iy}$ for a unique $\mu \in \Omega$ and a unique $y \in \mathbb{R}$.

**Definition 3.1.3 (induced representations and Eisenstein series).** Let $\mu \in \Omega$.
1. Let $\mathcal{H}(\mu)$ be the space of right $K$-finite functions $\phi : G(\mathbb{A}) \to \mathbb{C}$ with $\phi(n \, m(a) \, x) = \mu(a) |a|^{1/2} \phi(x)$ for $n \in N(\mathbb{A})$ and $a \in \mathbb{A}^\times$, with the inner product $\langle \phi, \psi \rangle = \int_K \phi(k) \overline{\psi(k)} \, dk$.
2. For $\phi \in \mathcal{H}(\mu)$ and $s \in \mathbb{C}$ put $\phi_s(x) = \phi(x) e^{s H(x)}$. The group $G(\mathbb{A})$ acts on $\mathcal{H}(\mu)$, and on its completion, by $(I(\mu, s, y) \phi)_s(x) = \phi_s(x y)$. This is the induced representation $I(\mu, s)$.
3. The *Eisenstein series* of $\phi \in \mathcal{H}(\mu)$ is
$$E(x, \phi, s) = \sum_{\delta \in B(F) \backslash G(F)} \phi_s(\delta x).$$

A function in $\mathcal{H}(\mu)$ is determined by its restriction to $K$, and $\phi_s(n \, m(a) \, x) = \mu(a) |a|^{s + 1/2} \phi_s(x)$. So $I(\mu, s)$ is the representation of Theorem 2.1.7, induced from the character $\mathrm{diag}(a, b) \mapsto \mu(a/b) |a/b|^s$ of $T(\mathbb{A})$ with the normalizing factor $|a/b|^{1/2}$. It is unitary for $s \in i\mathbb{R}$. We often view all the spaces $\mathcal{H}(\mu)$ at once, as functions on $N(\mathbb{A}) T(F) \backslash G(\mathbb{A})$, with the inner product
$$\langle \phi, \psi \rangle = \int_{F^\times \backslash \mathbb{A}^1} \int_K \phi(m(a) k) \overline{\psi(m(a) k)} \, dk \, d^\times a.$$
On $\mathcal{H}(\mu)$ this is the inner product of the definition, since $\mathrm{vol}(F^\times \backslash \mathbb{A}^1) = 1$, and $\mathcal{H}(\mu)$ is orthogonal to $\mathcal{H}(\mu')$ for $\mu \ne \mu'$ by the orthogonality of characters. Each term of the Eisenstein series is well defined, because $\phi_s$ is invariant under $B(F)$ on the left: $\mu(\alpha) = 1$ and $|\alpha|_\mathbb{A} = 1$ for $\alpha \in F^\times$. Two other functions appear often. For a character $\chi$ of $F^\times \backslash \mathbb{A}^\times$ with $\chi^2 = 1$, the function $\phi_\chi(x) = \chi(\det x) e^{H(x)/2}$ is a unit vector of $\mathcal{H}(\chi)$ with $(\phi_\chi)_{-1/2} = \chi \circ \det$. Here $\chi \in \Omega$, since $\chi$ has finite order. And for $F = \mathbb{Q}$ and $\mu = 1$ we write $\phi^\circ$ for the $K$-invariant vector with $\phi^\circ(1) = 1$.

**Proposition 3.1.4 (convergence).** Let $\phi \in \mathcal{H}(\mu)$. The series $E(x, \phi, s)$ converges absolutely and uniformly for $x$ in a compact set and $\mathrm{Re}(s)$ in a compact subset of $(1/2, \infty)$. So $E(x, \phi, s)$ is continuous in $x$, holomorphic in $s$ for $\mathrm{Re}(s) > 1/2$, and invariant under $G(F)$ on the left.

Lean: not stated yet

*Proof.* The function $\phi$ is bounded on $K$, and $|\phi_s(n \, m(a) \, k)| = |\phi(k)| \, |a|^{\sigma + 1/2}$ with $\sigma = \mathrm{Re}(s)$. So it is enough to prove that $S_\lambda(x) = \sum_\delta e^{\lambda H(\delta x)}$ is bounded on each compact set $C$, for each $\lambda > 1$. Let $U$ be a compact neighbourhood of $1$ in $G(\mathbb{A})$. By Lemma 3.1.2, part 2, there is a constant $c$ with $e^{\lambda H(y)} \le c \, \mathrm{vol}(U)^{-1} \int_U e^{\lambda H(y u)} \, du$ for all $y$. Hence, for $x \in C$,
$$S_\lambda(x) \le \frac{c}{\mathrm{vol}(U)} \int_{xU} \sum_\delta e^{\lambda H(\delta y)} \, dy \le \frac{c}{\mathrm{vol}(U)} \int_{G(\mathbb{A})} \sum_{\delta} e^{\lambda H(\delta y)} \mathbf{1}_{CU}(y) \, dy.$$
Fold the integral over $G(\mathbb{A})$ to $B(F) \backslash G(\mathbb{A})$. The last integral becomes
$$\int_{B(F) \backslash G(\mathbb{A})} e^{\lambda H(y)} \sum_{\gamma \in G(F)} \mathbf{1}_{CU}(\gamma y) \, dy.$$
The sum over $\gamma$ is at most the number $N$ of elements of the finite set $G(F) \cap (CU)(CU)^{-1}$, because $G(F)$ is discrete. It vanishes unless $y \in G(F) CU$, and then $H(y) \le c'$ for the constant $c' = c'_{CU}$ of Lemma 3.1.2, part 3. So the integral is at most
$$N \int_{N(F) \backslash N(\mathbb{A})} \int_{F^\times \backslash \mathbb{A}^\times} \int_K \mathbf{1}(\log|a| \le c') \, |a|^{\lambda - 1} \, dk \, d^\times a \, dn = N \int_0^{e^{c'}} t^{\lambda - 1} \, \frac{dt}{t},$$
which is finite for $\lambda > 1$. All the terms are positive, so the exchanges of sums and integrals are allowed. The bound is uniform in $x \in C$ and in $\lambda$ in a compact subset of $(1, \infty)$. The invariance under $G(F)$ is clear from the definition. $\square$

The same proof shows that $\sum_\delta e^{\lambda H(\delta x)} \le C_\lambda e^{\lambda H(x)}$ when $H(x)$ is large, because then only $\delta = 1$ gives a large term. So for $\mathrm{Re}(s) > 1/2$ the Eisenstein series grows like $e^{(\mathrm{Re}(s) + 1/2) H(x)}$ in the cusp. In particular it is not square integrable.

### The constant term

The constant term of a continuous function $\varphi$ on $X_G$ is $\varphi_B(x) = \int_{N(F) \backslash N(\mathbb{A})} \varphi(n x) \, dn$, as in Definition 2.1.5.

**Proposition 3.1.5 (the constant term).** Let $\phi \in \mathcal{H}(\mu)$ and $\mathrm{Re}(s) > 1/2$. The integral
$$(M(s) \phi)(x) = e^{s H(x)} \int_{N(\mathbb{A})} \phi_s(w \, n \, x) \, dn$$
converges absolutely, $M(s) \phi \in \mathcal{H}(\mu^{-1})$, and
$$E_B(x, \phi, s) = \phi_s(x) + (M(s) \phi)_{-s}(x).$$
The operator $M(s) : \mathcal{H}(\mu) \to \mathcal{H}(\mu^{-1})$ satisfies $M(s) I(\mu, s, y) = I(\mu^{-1}, -s, y) M(s)$ for $y \in G(\mathbb{A})$.

Lean: not stated yet

*Proof.* By the Bruhat decomposition, $G(F)$ is the disjoint union of $B(F)$ and $B(F) w N(F)$, and the map $\xi \mapsto B(F) w \, n(\xi)$ is a bijection from $F$ onto $B(F) \backslash B(F) w N(F)$. So
$$E(x, \phi, s) = \phi_s(x) + \sum_{\xi \in F} \phi_s(w \, n(\xi) \, x).$$
The first term is invariant under $N(\mathbb{A})$ on the left. Integrate the sum over $u \in F \backslash \mathbb{A}$, with $x$ replaced by $n(u) x$. The sum over $\xi$ and the integral over $F \backslash \mathbb{A}$ combine to one integral over $\mathbb{A}$:
$$\int_{F \backslash \mathbb{A}} \sum_{\xi \in F} \phi_s(w \, n(\xi + u) \, x) \, du = \int_\mathbb{A} \phi_s(w \, n(u) \, x) \, du = (M(s)\phi)_{-s}(x).$$
The exchange is allowed because the same computation with $|\phi_s|$ in place of $\phi_s$ gives the constant term of the convergent series of Proposition 3.1.4, which is finite. This proves the absolute convergence and the formula.

For the transformation law let $b = n(v) \, m(a)$. Then $w \, n(u) \, b = w \, m(a) \, n((u + v)/a) = m(a^{-1}) \, w \, n((u + v)/a)$. The substitution $u' = (u + v)/a$, with $du = |a| \, du'$, gives
$$\int_\mathbb{A} \phi_s(w \, n(u) \, b \, x) \, du = \mu(a)^{-1} |a|^{-s - 1/2} |a| \int_\mathbb{A} \phi_s(w \, n(u') \, x) \, du'.$$
Multiplied by $e^{s H(bx)} = |a|^s e^{s H(x)}$, this is $\mu^{-1}(a) |a|^{1/2}$ times $(M(s)\phi)(x)$. Right translation by $K$ commutes with the integral, so $M(s) \phi$ is $K$-finite and lies in $\mathcal{H}(\mu^{-1})$. The intertwining relation follows from the same commutation for right translation by $y \in G(\mathbb{A})$, applied to $\phi_s(\cdot \, y)$. $\square$

The operator $M(s)$ is the *intertwining operator*. Its domain and target change with $\mu$, but when $\mu^2 = 1$ it maps $\mathcal{H}(\mu)$ to itself. It is a product of local operators. Let $S$ be a finite set of places that contains the infinite places and the places where $\mu_v$ is ramified or $F_v / \mathbb{Q}_p$ is ramified. If $\phi = \bigotimes_v \phi_v$ with $\phi_v$ the $K_v$-invariant vector with $\phi_v(1) = 1$ for $v \notin S$, then the integral over $N(\mathbb{A}) = \prod'_v N(F_v)$ factors, and $M(s) \phi = \bigotimes_v M_v(s) \phi_v$, with the local operators
$$(M_v(s) \phi_v)(x) = e^{s H_v(x)} \int_{F_v} \phi_{v, s}(w \, n(u) \, x) \, du.$$
The factorization is allowed for $\mathrm{Re}(s) > 1/2$ by the absolute convergence of the next proposition.

**Proposition 3.1.6 (the unramified intertwining operator).** Let $v$ be a finite place with $v \notin S$, let $\mu_v$ be unramified, and let $\phi_v^\circ$ be the $K_v$-invariant vector of the local induced space with $\phi_v^\circ(1) = 1$. For $\mathrm{Re}(s) > 0$,
$$M_v(s) \phi_v^\circ = \frac{L(2s, \mu_v^2)}{L(2s + 1, \mu_v^2)} \, \phi_{v}^{\circ}, \qquad L(s, \chi_v) = (1 - \chi_v(\varpi_v) q_v^{-s})^{-1}.$$
At a real place, with $\mu_v = 1$ and $\phi_v^\circ$ the $PO(2)$-invariant vector, $M_v(s) \phi_v^\circ = \frac{\Gamma_\mathbb{R}(2s)}{\Gamma_\mathbb{R}(2s + 1)} \phi_v^\circ = \sqrt{\pi} \, \frac{\Gamma(s)}{\Gamma(s + 1/2)} \, \phi_v^\circ$.

Lean: not stated yet

*Proof.* The function $M_v(s) \phi_v^\circ$ is $K_v$-invariant, so it is a multiple of $\phi_v^\circ$, and the multiple is its value at $1$, namely $\int_{F_v} \phi_{v, s}(w \, n(u)) \, du$. For $|u|_v \le 1$ the element $w \, n(u)$ is in $K_v$, and the integrand is $1$. For $|u|_v > 1$ we use
$$w \, n(u) = n(u^{-1}) \begin{pmatrix} -u^{-1} & 0 \\ 0 & u \end{pmatrix} \begin{pmatrix} 1 & 0 \\ u^{-1} & 1 \end{pmatrix},$$
where the last factor is in $K_v$. In $G$ the diagonal factor is $m(-u^{-2})$. So the integrand is $\mu_v(u)^{-2} |u|_v^{-2s - 1}$, using $\mu_v(-1) = 1$. On the shell $|u|_v = q_v^n$, of measure $q_v^n (1 - q_v^{-1})$, the integrand is $X^n q_v^{-n}$ with $X = \mu_v(\varpi_v)^2 q_v^{-2s}$. So the integral is
$$1 + (1 - q_v^{-1}) \sum_{n \ge 1} X^n = \frac{1 - q_v^{-1} X}{1 - X} = \frac{L(2s, \mu_v^2)}{L(2s + 1, \mu_v^2)}$$
for $|X| < 1$, that is, for $\mathrm{Re}(s) > 0$. At a real place the integrand is $e^{(s + 1/2) H_v(w n(u))} = (1 + u^2)^{-s - 1/2}$, by the table after Lemma 3.1.1, and $\int_\mathbb{R} (1 + u^2)^{-s - 1/2} \, du = \sqrt{\pi} \, \Gamma(s) / \Gamma(s + 1/2)$ is the beta integral. With $\Gamma_\mathbb{R}(s) = \pi^{-s/2} \Gamma(s/2)$ this is $\Gamma_\mathbb{R}(2s) / \Gamma_\mathbb{R}(2s + 1)$. $\square$

So for $\mathrm{Re}(s) > 1/2$ and $\phi$ as above, $M(s) \phi$ is the product of the finitely many operators $M_v(s)$ for $v \in S$ and of the partial quotient $L^S(2s, \mu^2) / L^S(2s + 1, \mu^2)$. The Euler product converges absolutely for $\mathrm{Re}(s) > 1/2$. This is how $L$-functions enter the constant term, and it was the starting point of the method of Langlands and Shahidi.

### The continuation

**Theorem 3.1.7 (Selberg, Langlands).** Let $\mu \in \Omega$ and $\phi \in \mathcal{H}(\mu)$.
1. The functions $E(x, \phi, s)$ and $M(s) \phi$ have meromorphic continuations to $s \in \mathbb{C}$. Away from the poles, $E(x, \phi, s)$ is smooth in $x$ and of moderate growth on $X_G$, locally uniformly in $s$, and the formula for $E_B$ of Proposition 3.1.5 remains true.
2. They satisfy the functional equations $E(x, M(s) \phi, -s) = E(x, \phi, s)$ and $M(-s) M(s) = 1$.
3. For $\phi \in \mathcal{H}(\mu)$ and $\psi \in \mathcal{H}(\mu^{-1})$, $\langle M(s) \phi, \psi \rangle = \langle \phi, M(\bar s) \psi \rangle$. So $M(iy)$ is unitary for $y \in \mathbb{R}$.
4. In the half plane $\mathrm{Re}(s) \ge 0$ the functions are holomorphic, except for a simple pole at $s = 1/2$, which occurs only if $\mu^2 = 1$. In that case $\mu = \chi$ is a character with $\chi^2 = 1$, and there is a constant $c_\chi$ with
$$\mathrm{Res}_{s = 1/2} M(s) \phi = c_\chi \langle \phi, \phi_\chi \rangle \phi_\chi, \qquad \mathrm{Res}_{s = 1/2} E(x, \phi, s) = c_\chi \langle \phi, \phi_\chi \rangle \chi(\det x).$$

Lean: not stated yet

This is the theorem of Langlands for $GL_2$; see Langlands, *On the functional equations satisfied by Eisenstein series*, Lecture Notes in Mathematics 544, and Arthur, *An introduction to the trace formula*, Lemma 7.1 and Theorem 7.2. For $GL_2$ it is proved in [JL70, Chapter 10] and in Gelbart and Jacquet, *Forms of GL(2) from the analytic point of view*, Section 3. The relation $M(-s) M(s) = 1$ follows from the two functional equations: apply the first twice and compare constant terms. The adjoint relation in part 3 can be checked from the integral for $\mathrm{Re}(s) > 1/2$, by the substitution $x \mapsto w x$ used in the proof of Theorem 3.3.7 below, and it then holds everywhere by continuation. We prove in Example 3.3.9 that $c_\chi = \mathrm{vol}(X_G)^{-1}$.

**Example 3.1.8 (the rational numbers).** Let $F = \mathbb{Q}$, $\mu = 1$ and $\phi = \phi^\circ$. Here $S = \{\infty\}$, and Proposition 3.1.6 gives
$$M(s) \phi^\circ = \frac{\xi(2s)}{\xi(2s + 1)} \, \phi^\circ, \qquad \xi(s) = \pi^{-s/2} \Gamma(s/2) \zeta(s).$$
For $g \in PSL_2(\mathbb{R})$ with $g \cdot i = z = x + iy$, Lemma 3.1.1 computes the terms of the Eisenstein series. A coset in $B(\mathbb{Q}) \backslash G(\mathbb{Q})$ is determined by the line spanned by the bottom row, and so it has a representative $\gamma \in SL_2(\mathbb{Z})$ with bottom row $(c, d)$, unique up to sign. Then $e_2 \gamma g$ has norm $1$ at each prime, and at $\infty$ its squared norm is $|cz + d|^2 / y$. So $e^{H(\gamma g)} = y / |cz + d|^2 = \mathrm{Im}(\gamma z)$, and
$$E(g, \phi^\circ, s) = \sum_{\gamma \in \Gamma_\infty \backslash \Gamma} \mathrm{Im}(\gamma z)^{s + 1/2} = E_{\mathrm{cl}}(z, s + 1/2),$$
where $\Gamma = PSL_2(\mathbb{Z})$, $\Gamma_\infty$ is the stabilizer of $\infty$, and $E_{\mathrm{cl}}(z, s) = \sum_{\Gamma_\infty \backslash \Gamma} \mathrm{Im}(\gamma z)^s$ is the classical Eisenstein series. The constant term is $y^{s + 1/2} + \frac{\xi(2s)}{\xi(2s + 1)} y^{1/2 - s}$. In the classical variable $s' = s + 1/2$ this is $y^{s'} + \varphi(s') y^{1 - s'}$ with the *scattering function* $\varphi(s') = \xi(2s' - 1) / \xi(2s')$. The function $\xi$ has a simple pole at $1$ with residue $1$, and $\xi(2) = \pi/6$, so $\mathrm{Res}_{s = 1/2} M(s) \phi^\circ = \frac{1}{2} \cdot \frac{6}{\pi} \phi^\circ = \frac{3}{\pi} \phi^\circ$. Our shift $s = s' - 1/2$ puts the unitary axis at $\mathrm{Re}(s) = 0$, as in Arthur's notes.

**Proposition 3.1.9 (the continuation over the rational numbers).** Let $E^*(z, s) = \xi(2s) E_{\mathrm{cl}}(z, s)$ for $\mathrm{Re}(s) > 1$. For each $z \in \mathbb{H}$, $E^*(z, s)$ has a meromorphic continuation to $\mathbb{C}$, holomorphic outside $s = 0$ and $s = 1$, with a simple pole of residue $1/2$ at $s = 1$, and $E^*(z, 1 - s) = E^*(z, s)$. Hence $E(g, \phi^\circ, s)$ has a meromorphic continuation, and $E(g, \phi^\circ, s) = E(g, M(s)\phi^\circ, -s)$.

Lean: not stated yet. The input is the functional equation of the Epstein zeta function, Theorem 5.3.15 of Volume 3, which is `Langlands.Tate.completedEpsteinZeta_sub`.

*Proof.* Let $V = \mathbb{R}^2 = \mathbb{C}$ with the standard inner product, and let $L_z = y^{-1/2}(\mathbb{Z} + \mathbb{Z} z)$. This lattice has covolume $1$. For a lattice of covolume $1$ in the plane, the dual lattice is the image under the rotation $J$ by a right angle: if $e_1$, $e_2$ is a basis with $\det(e_1, e_2) = 1$, then $\langle J e_1, e_2 \rangle = \pm 1$ and $\langle J e_i, e_i \rangle = 0$. So $L_z^\vee = J L_z$, and $Z_{L_z^\vee} = Z_{L_z}$ in the notation of Definition 5.3.14 of Volume 3. Each nonzero vector of $\mathbb{Z} + \mathbb{Z} z$ is $n(c z + d)$ with $n \ge 1$ and $(c, d)$ coprime, so for $\mathrm{Re}(s) > 1$
$$Z_{L_z}(2s) = \sum_{(m, n) \ne 0} \frac{y^s}{|mz + n|^{2s}} = \zeta(2s) \sum_{(c, d) = 1} \frac{y^s}{|cz + d|^{2s}} = 2 \zeta(2s) E_{\mathrm{cl}}(z, s).$$
The factor $2$ comes from the two signs of $(c, d)$. So the completed function is $\Lambda_{L_z}(2s) = \Gamma_\mathbb{R}(2s) Z_{L_z}(2s) = 2 E^*(z, s)$. Theorem 5.3.15 of Volume 3, with $n = 2$, gives the continuation of $\Lambda_{L_z}$, its holomorphy outside $\{0, 2\}$, the residue $2$ at $2$, and $\Lambda_{L_z}(2 - u) = \Lambda_{L_z}(u)$. In the variable $s = u/2$ this is the claim: the residue in $s$ is $\frac12 \cdot \frac{2}{2} = \frac12$. The functional equation reads $\xi(2s) E_{\mathrm{cl}}(z, s) = \xi(2 - 2s) E_{\mathrm{cl}}(z, 1 - s)$, and $\xi(2 - 2s) = \xi(2s - 1)$, so $E_{\mathrm{cl}}(z, s) = \varphi(s) E_{\mathrm{cl}}(z, 1 - s)$. In the variable of Example 3.1.8 this is $E(g, \phi^\circ, s) = \frac{\xi(2s)}{\xi(2s + 1)} E(g, \phi^\circ, -s) = E(g, M(s) \phi^\circ, -s)$. $\square$

The proof gives the continuation pointwise in $z$. Since the integral formula in the proof of Theorem 5.3.15 of Volume 3 depends smoothly on $L_z$, the continuation is smooth in $z$. The poles of $E_{\mathrm{cl}}(z, s)$ in $\mathrm{Re}(s) \ge 1/2$ are the pole at $s = 1$ and the zeros of $\xi(2s)$, and $\xi(2s)$ has no zero with $\mathrm{Re}(2s) \ge 1$. So $E_{\mathrm{cl}}(z, s)$ is holomorphic on the line $\mathrm{Re}(s) = 1/2$, as part 4 of Theorem 3.1.7 says. This method does not extend to the other vectors of $\mathcal{H}(1)$, nor to other number fields with infinitely many units; compare Remark 5.3.17 of Volume 3.
