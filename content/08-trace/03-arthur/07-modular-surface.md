---
title: The modular surface
nodes: []
sources: [JL70]
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## The modular surface

The first trace formula with a noncompact quotient was proved by Selberg for $\Gamma = PSL_2(\mathbb{Z})$ acting on $\mathbb{H}$, in his paper of 1956. In this section we derive it from Theorem 3.6.1. We take $F = \mathbb{Q}$ and the test function $f = f_\infty \otimes \mathbf{1}_{K_f}$, with $K_f = \prod_p PGL_2(\mathbb{Z}_p)$ and $f_\infty$ given by a point-pair invariant as in Section 1.7. Each term of Theorem 3.6.1 then becomes a term of Selberg's formula. The cuspidal terms give the Maass cusp forms, the residual term gives the constant function, and the Eisenstein terms give the logarithmic derivative of the scattering function $\varphi(s) = \xi(2s - 1)/\xi(2s)$. On the geometric side the weighted orbital integrals vanish, the regular elliptic classes of $PGL_2(\mathbb{Q})$ give the elliptic and the hyperbolic conjugacy classes of $\Gamma$, and the constant $I_0(f)$ gives the parabolic terms with the digamma function. As in Chapter 1 we deduce Weyl's law. We follow Selberg's paper and Chapter 10 of Iwaniec, *Spectral methods of automorphic forms*, for the classical form of the result, and we compare the two at the end.

### The quotient and the test function

Let $G_1 = PSL_2(\mathbb{R})$, the identity component of $PGL_2(\mathbb{R})$. We give $G_1$ the measure $d\mu \, dk$ of Lemma 1.7.1, with $dk$ of mass $1$ on $PSO(2)$. As in Section 3.1, this is the restriction of the measure of $PGL_2(\mathbb{R})$, and $K_f$ has volume $1$.

**Lemma 3.7.1 (the adelic quotient over the rational numbers).** Let $G = PGL_2$ over $\mathbb{Q}$.
1. $G(\mathbb{A}) = G(\mathbb{Q}) (G_1 \times K_f)$, and $G(\mathbb{Q}) \cap (G_1 \times K_f) = \Gamma$, embedded diagonally. So $X_G = \Gamma \backslash (G_1 \times K_f)$.
2. For every integrable function $\phi$ on $X_G$ that is right invariant under $K_f$, $\int_{X_G} \phi(x) \, dx = \int_{\Gamma \backslash G_1} \phi(g) \, dg$.
3. $\mathrm{vol}(X_G) = \mathrm{area}(\Gamma \backslash \mathbb{H}) = \pi/3$.
4. $G(\mathbb{Q}) = B(\mathbb{Q}) \Gamma$, and $G(\mathbb{A}) = B(\mathbb{Q}) (G_1 \times K_f)$.

Lean: not stated yet

*Proof.* By Volume 5, Theorem 1.2.5, $GL_2(\mathbb{A}) = GL_2(\mathbb{Q}) GL_2^+(\mathbb{R}) GL_2(\hat{\mathbb{Z}})$. The image of $GL_2^+(\mathbb{R})$ in $PGL_2(\mathbb{R})$ is $G_1$, and the image of $GL_2(\hat{\mathbb{Z}})$ is $K_f$, so the first claim follows. Let $\gamma \in G(\mathbb{Q})$ lie in $G_1 \times K_f$, and lift $\gamma$ to a matrix $\tilde\gamma$ with integer entries whose greatest common divisor is $1$. At each prime $p$ we have $\tilde\gamma = \lambda k$ with $\lambda \in \mathbb{Q}_p^\times$ and $k \in GL_2(\mathbb{Z}_p)$. Some entry of $k$ is a unit and some entry of $\tilde\gamma$ is a unit, so $\lambda \in \mathbb{Z}_p^\times$, and $\det \tilde\gamma \in \mathbb{Z}_p^\times$. So $\det \tilde\gamma = \pm 1$, and $\det \tilde\gamma > 0$ because $\gamma \in G_1$ at $\infty$. Hence $\tilde\gamma \in SL_2(\mathbb{Z})$. The converse inclusion is clear. If $\gamma y = y'$ with $y, y' \in G_1 \times K_f$ and $\gamma \in G(\mathbb{Q})$, then $\gamma = y' y^{-1} \in \Gamma$. So the map from $\Gamma \backslash (G_1 \times K_f)$ to $X_G$ is a bijection. It is a homeomorphism, because $G_1 \times K_f$ is open in $G(\mathbb{A})$.

For part 2, the measure on $X_G$ restricted to the image of the open set $G_1 \times K_f$ is the quotient of $dg \, dk_f$ by the counting measure on $\Gamma$. If $\phi$ is right invariant under $K_f$, then $\phi(g, k_f) = \phi(g, 1)$, and $g \mapsto \phi(g, 1)$ is left invariant under $\Gamma$, since $\phi(\gamma g, 1) = \phi(\gamma g, \gamma) = \phi(g, 1)$. Integrating over $K_f$, which has volume $1$, gives part 2. Part 3 follows from part 2 with $\phi = 1$ and from the computation of Volume 4, Section 1.4:
$$\mathrm{area}(\mathcal{D}) = \int_{-1/2}^{1/2} \int_{\sqrt{1 - x^2}}^\infty \frac{dy}{y^2} \, dx = \int_{-1/2}^{1/2} \frac{dx}{\sqrt{1 - x^2}} = \frac{\pi}{3}.$$
For part 4, let $g \in G(\mathbb{Q})$. The group $\Gamma$ acts transitively on $\mathbb{P}^1(\mathbb{Q})$, so there is $\gamma \in \Gamma$ with $\gamma g^{-1} \infty = \infty$. Then $g \gamma^{-1}$ fixes $\infty$, so it lies in $B(\mathbb{Q})$. The second statement follows from the first, from part 1, and from $\Gamma \subset G_1 \times K_f$. $\square$

Let $k \in C_c^\infty([0, \infty))$ be real, with transforms $Q$, $g$ and $h$ as in Definition 1.7.5. Define $f_\infty$ on $PGL_2(\mathbb{R})$ by $f_\infty(x) = k(u(x \cdot i, i))$ for $x \in G_1$ and $f_\infty(x) = 0$ on the other component, and put $f = f_\infty \otimes \mathbf{1}_{K_f}$. By Lemma 1.7.3 the function $f_\infty$ is smooth with compact support, and it is invariant under $x \mapsto k x k'$ for $k, k' \in PSO(2)$, under $x \mapsto x^{-1}$, and under conjugation by $\mathrm{diag}(-1, 1)$, since all of these preserve $a^2 + b^2 + c^2 + d^2$. So the translates of $f_\infty$ by $PO(2)$ on both sides span a space of dimension at most $3$, and $f$ is $K$-finite on both sides. Theorem 3.6.1 applies to $f$.

The function $f_\infty$ is invariant under $PSO(2)$ but not under $PO(2)$, and this is deliberate. A function on $X_G$ that is right invariant under $PSO(2) \times K_f$ is, by Lemma 3.7.1, a function on $\Gamma \backslash \mathbb{H}$, with no parity condition. With $PO(2)$ in place of $PSO(2)$ we would see only the functions with $\psi(-\bar z) = \psi(z)$, as in Example 3.2.8.

### The spectral side

Let $L^2_{\mathrm{cusp}}(\Gamma \backslash \mathbb{H})$ be the space of $\psi \in L^2(\Gamma \backslash \mathbb{H})$ with $\int_0^1 \psi(x + iy) \, dx = 0$ for almost every $y > 0$.

**Lemma 3.7.2 (the scattering function).** Let $\varphi(s) = \xi(2s - 1)/\xi(2s)$, as in Example 3.1.8.
1. $\varphi(s) \varphi(1 - s) = 1$, and $|\varphi(\frac12 + ir)| = 1$ for real $r$.
2. $\varphi(\frac12) = -1$.
3. For real $r$,
$$-\frac{\varphi'}{\varphi}\big(\tfrac12 + ir\big) = 4 \, \mathrm{Re} \, \frac{\xi'}{\xi}(1 + 2ir) = -2 \log \pi + 2 \, \mathrm{Re} \, \psi\big(\tfrac12 + ir\big) + 4 \, \mathrm{Re} \, \frac{\zeta'}{\zeta}(1 + 2ir),$$
where $\psi = \Gamma'/\Gamma$. This is a real analytic function of $r \in \mathbb{R}$, including $r = 0$, and it is $O(\log(2 + |r|))$.

Lean: not stated yet

*Proof.* The functional equation $\xi(1 - s) = \xi(s)$ gives $\varphi(1 - s) = \xi(1 - 2s)/\xi(2 - 2s) = \xi(2s)/\xi(2s - 1) = \varphi(s)^{-1}$. Since $\xi$ is real on the real axis, $\xi(\bar s) = \overline{\xi(s)}$, and so $\varphi(\frac12 + ir) = \xi(2ir)/\xi(1 + 2ir) = \xi(1 - 2ir)/\xi(1 + 2ir) = \overline{\xi(1 + 2ir)}/\xi(1 + 2ir)$, which has absolute value $1$. Near $s = 1$ we have $\xi(s) = (s - 1)^{-1} + O(1)$, so the last expression tends to $(-2ir)^{-1}/(2ir)^{-1} = -1$ as $r \to 0$. This is part 2.

For part 3, $\frac{\varphi'}{\varphi}(s) = 2 \frac{\xi'}{\xi}(2s - 1) - 2 \frac{\xi'}{\xi}(2s)$. The functional equation gives $\frac{\xi'}{\xi}(s) = -\frac{\xi'}{\xi}(1 - s)$, so with $X = \frac{\xi'}{\xi}(1 + 2ir)$ we get $\frac{\xi'}{\xi}(2ir) = -\frac{\xi'}{\xi}(1 - 2ir) = -\bar X$, and $\frac{\varphi'}{\varphi}(\frac12 + ir) = -2 \bar X - 2X = -4 \, \mathrm{Re}\, X$. The second expression follows from $\xi(s) = \pi^{-s/2} \Gamma(s/2) \zeta(s)$. Near $r = 0$, $\frac{\zeta'}{\zeta}(1 + 2ir) = -\frac{1}{2ir} + \gamma_E + O(r)$, and the pole term is purely imaginary, so the real part is analytic at $r = 0$. The bound follows from $\mathrm{Re}\, \psi(\frac12 + ir) = \log|r| + O(r^{-2})$, which is Stirling's formula, and from $\frac{\zeta'}{\zeta}(1 + it) = O(\log |t|)$ for $|t| \ge 2$, which is proved in Chapter 3 of Titchmarsh, *The theory of the Riemann zeta-function*. $\square$

**Proposition 3.7.3 (the spectral side over the rational numbers).** Let $(\psi_j)_{j \ge 1}$ be an orthonormal basis of $L^2_{\mathrm{cusp}}(\Gamma \backslash \mathbb{H})$ that consists of smooth functions with $\Delta \psi_j = \lambda_j \psi_j$, and write $\lambda_j = \frac14 + t_j^2$. Such a basis exists, $\lambda_j > 0$, and for the function $f$ above the four terms of the spectral side of Theorem 3.6.1 are
$$\sum_\pi \mathrm{tr} \, \pi(f) = \sum_{j \ge 1} h(t_j), \qquad \sum_{\chi^2 = 1} \chi(f) = h\big(\tfrac{i}{2}\big),$$
$$-\frac{1}{4\pi} \sum_{\mu \in \Omega} \int_\mathbb{R} \mathrm{tr}\big(M(iy)^{-1} M'(iy) I(\mu, iy, f)\big) \, dy = \frac{1}{4\pi} \int_\mathbb{R} h(r) \Big( -\frac{\varphi'}{\varphi}\big(\tfrac12 + ir\big) \Big) dr, \qquad \frac14 \sum_{\mu^2 = 1} \mathrm{tr}\big(M(0) I(\mu, 0, f)\big) = -\frac14 h(0).$$

Lean: not stated yet

*Proof.* We begin with the Eisenstein terms. A character $\mu \in \Omega$ is trivial on $\mathbb{R}_{> 0}$. If $I(\mu, s, f) \ne 0$, then $\mathcal{H}(\mu)$ has a nonzero vector invariant under $K_p$ for every $p$, so $\mu_p$ is unramified for every $p$. Then $\mu$ is trivial on $\mathbb{Q}^\times$, on $\mathbb{R}_{> 0}$ and on $\hat{\mathbb{Z}}^\times$, and these generate $\mathbb{A}^\times$. So only $\mu = 1$ contributes. Since $f$ is invariant on both sides under $PSO(2) \times K_f$, the operator $I(1, s, f)$ is zero on the orthogonal complement of the space of $PSO(2) \times K_f$-invariant vectors and maps into this space. A function in $\mathcal{H}(1)$ invariant under $PSO(2) \times K_f$ is constant on $K$, because $PO(2) = PSO(2) \cup m(-1) PSO(2)$ and $m(-1) \in B(\mathbb{R})$. So the space is spanned by the unit vector $\phi^\circ$, and $I(1, s, f)$ is the scalar $\mathrm{tr} \, I(1, s, f)$ times the orthogonal projection onto $\mathbb{C} \phi^\circ$.

To compute the trace we use Lemma 3.5.1. The function $f_B$ is a product. At a prime $p$, $m(a) n(u) \in PGL_2(\mathbb{Z}_p)$ if and only if $a \in \mathbb{Z}_p^\times$ and $u \in \mathbb{Z}_p$, so $f_{p, B} = \mathbf{1}_{\mathbb{Z}_p^\times}$. At $\infty$, $f_{\infty, B}(a) = 0$ for $a < 0$, since $m(a) n(u)$ then lies in the other component. For $a = e^r > 0$, $f_\infty$ is invariant under conjugation by $PO(2)$, so $f_{\infty, B}(a) = a^{1/2} \int_\mathbb{R} f_\infty(m(a) n(u)) \, du$. The image of $m(a) n(u)$ in $PSL_2(\mathbb{R})$ has the entries $a^{1/2}$, $a^{1/2} u$, $0$ and $a^{-1/2}$, so by Lemma 1.7.3 the value of $u(\cdot, i)$ at it is $\sinh^2(r/2) + a u^2/4$. The substitution $w = a u^2/4$ gives
$$f_{\infty, B}(e^r) = 2 \int_0^\infty k\big(\sinh^2(r/2) + w\big) w^{-1/2} \, dw = 2 Q\big(\sinh^2(r/2)\big) = g(r).$$
So $f_B$ is the Abel transform of Section 1.7, and by Lemma 3.5.1
$$\mathrm{tr} \, I(1, iy, f) = \int_0^\infty a^{iy} g(\log a) \, \frac{da}{a} \prod_p \int_{\mathbb{Z}_p^\times} d^\times a = \int_\mathbb{R} g(r) e^{iry} \, dr = h(y).$$
By Example 3.1.8, $M(s) \phi^\circ = m(s) \phi^\circ$ with $m(s) = \xi(2s)/\xi(2s + 1) = \varphi(s + \frac12)$. Hence $\mathrm{tr}(M(iy)^{-1} M'(iy) I(1, iy, f)) = h(y) \frac{\varphi'}{\varphi}(\frac12 + iy)$, which gives the third formula, and $\mathrm{tr}(M(0) I(1, 0, f)) = \varphi(\frac12) h(0) = -h(0)$ by Lemma 3.7.2, which gives the fourth.

The residual term is $\sum_\chi \int f(x) \chi(\det x) \, dx$ over the characters $\chi$ of $\mathbb{Q}^\times \backslash \mathbb{A}^\times$ with $\chi^2 = 1$. The factor at $p$ is $\int_{K_p} \chi_p(\det k) \, dk$, which is $0$ unless $\chi_p$ is trivial on $\mathbb{Z}_p^\times$. As above, a character of $\mathbb{Q}^\times \backslash \mathbb{A}^\times$ that is unramified at every prime and has $\chi^2 = 1$ is trivial on $\mathbb{R}_{> 0}$ and hence is trivial. So the residual term is $\int_{G_1} f_\infty(x) \, dx = \int_\mathbb{H} k(u(z, i)) \, d\mu(z)$. Theorem 1.7.7, applied to the constant function $1$, which satisfies $\Delta 1 = 0 = (\frac14 + t^2) \cdot 1$ for $t = i/2$, shows that this is $h(i/2)$.

For the cuspidal term, $\sum_\pi \mathrm{tr} \, \pi(f) = \mathrm{tr} \, R_{\mathrm{cusp}}(f)$, which is finite by Theorem 2.1.6. Since $f$ is invariant on both sides under $PSO(2) \times K_f$, the operator $R_{\mathrm{cusp}}(f)$ vanishes on the orthogonal complement of the subspace $V$ of vectors invariant under $PSO(2) \times K_f$ and maps into $V$, so its trace is the trace of its restriction to $V$. By parts 1 and 2 of Lemma 3.7.1, the right $K_f$-invariant functions in $L^2(X_G)$ are the functions in $L^2(\Gamma \backslash G_1)$, and $V$ is identified with a subspace of $L^2(\Gamma \backslash \mathbb{H})$. For $x = (g, k_f) \in G_1 \times K_f$ the adelic constant term is
$$\int_{\mathbb{Q} \backslash \mathbb{A}} \phi(n(u) x) \, du = \int_0^1 \int_{\hat{\mathbb{Z}}} \phi\big(n(u_\infty) g, n(u_f) k_f\big) \, du_f \, du_\infty = \int_0^1 \phi(n(t) g, 1) \, dt,$$
since $\mathbb{A} = \mathbb{Q} + (\mathbb{R} \times \hat{\mathbb{Z}})$ with $\mathbb{Q} \cap (\mathbb{R} \times \hat{\mathbb{Z}}) = \mathbb{Z}$. The adelic constant term is left invariant under $B(\mathbb{Q})$, because conjugation by $B(\mathbb{Q})$ preserves the measure on $N(\mathbb{Q}) \backslash N(\mathbb{A})$ by the product formula. By part 4 of Lemma 3.7.1, it vanishes on $G(\mathbb{A})$ as soon as it vanishes on $G_1 \times K_f$. So $V = L^2_{\mathrm{cusp}}(\Gamma \backslash \mathbb{H})$.

On $V$ the operator $R(f)$ is given by the kernel $\sum_{\gamma \in \Gamma} k(u(z, \gamma w))$, as in Lemma 1.7.4. It is self-adjoint, because $k$ is real and $f_\infty(x^{-1}) = f_\infty(x)$. The operators $R(f)$ for different $k$ commute, because the convolution of two bi-$PSO(2)$-invariant functions on $G_1$ is commutative: both are invariant under the transpose, and transposition reverses the order of convolution. Each of them is compact by Theorem 2.1.6. If $k \ge 0$ has small support and $\int f_\infty = 1$, then $R(f) \psi$ is close to $\psi$ for each $\psi \in V$, so no nonzero vector of $V$ is killed by all the $R(f)$. The spectral theorem for a commuting family of compact self-adjoint operators gives an orthonormal basis of $V$ of common eigenvectors $\psi_j$, with $R(f) \psi_j = c_j(f) \psi_j$. The argument of Proposition 1.8.4 then shows that $\psi_j$ is smooth, that $\Delta \psi_j = \lambda_j \psi_j$ for some $\lambda_j$, and, by Theorem 1.7.7, that $c_j(f) = h(t_j)$. So $\mathrm{tr}(R(f)|_V) = \sum_j h(t_j)$, and the sum converges absolutely because $R_{\mathrm{cusp}}(f)$ is of trace class and self-adjoint. Any other orthonormal basis of $\Delta$-eigenfunctions gives the same sum, since $R(f)$ acts by $h(t)$ on each eigenspace of $\Delta$ in $V$.

Finally, $\lambda_j > 0$. The adelic function of $\psi_j$ is a cusp form, and so are its derivatives under the Lie algebra of $G_1$. By Volume 5, Theorem 2.3.10, they decay rapidly in the cusp. So Green's formula on the part of $\mathcal{D}$ below the height $Y$, with the boundary terms on the vertical sides cancelling and the term at the height $Y$ tending to $0$, gives $\lambda_j = \lambda_j \langle \psi_j, \psi_j \rangle = \int_{\mathcal{D}} |\nabla \psi_j|^2 \, dx \, dy \ge 0$. Equality would make $\psi_j$ constant, and a constant cusp form is $0$. $\square$

The functions $\psi_j$ are the Maass cusp forms of level $1$ of Volume 4, Definition 2.6.7, both the even ones with $\psi(-\bar z) = \psi(z)$ and the odd ones with $\psi(-\bar z) = -\psi(z)$; compare Volume 5, Example 2.2.7. Example 3.2.8 is the same decomposition for the even functions.

### The geometric side

We first compute the orbital integrals of the elliptic elements of $G_1$. For $0 < \theta < \pi$ let
$$\kappa_\theta = \begin{pmatrix} \cos\theta & -\sin\theta \\ \sin\theta & \cos\theta \end{pmatrix} \in PSO(2), \qquad E(\theta) = \int_\mathbb{H} k\big(u(z, \kappa_\theta z)\big) \, d\mu(z).$$
In the disc model centered at $i$, $\kappa_\theta$ is the rotation by the angle $2\theta$ about the center.

**Lemma 3.7.4 (elliptic orbital integrals).** For $0 < \theta < \pi$,
$$E(\theta) = \frac{\pi}{\sin\theta} \int_0^\infty \frac{k(w) \, dw}{\sqrt{w + \sin^2\theta}} = \int_0^\infty \frac{g(r) \cosh(r/2)}{\cosh r - \cos 2\theta} \, dr = \frac{1}{4 \sin\theta} \int_\mathbb{R} h(t) \, \frac{\cosh((\pi - 2\theta) t)}{\cosh(\pi t)} \, dt.$$
In particular $E(\theta) = E(\pi - \theta)$.

Lean: not stated yet

*Proof.* Use geodesic polar coordinates $(\rho, \alpha)$ about $i$, in which $d\mu = \sinh\rho \, d\rho \, d\alpha$. If $z$ has distance $\rho$ from $i$, the hyperbolic law of cosines gives $\cosh d(z, \kappa_\theta z) = \cosh^2\rho - \sinh^2\rho \cos 2\theta$. With $\cosh d = 1 + 2u$, this is $u(z, \kappa_\theta z) = \sinh^2\rho \, \sin^2\theta$. So
$$E(\theta) = 2\pi \int_0^\infty k(\sin^2\theta \sinh^2\rho) \sinh\rho \, d\rho.$$
Put $c = \sin^2\theta$ and $w = c \sinh^2\rho$. Then $dw = 2c \sinh\rho \cosh\rho \, d\rho$ and $\cosh\rho = \sqrt{w + c}/\sin\theta$, which gives the first formula. For the second, insert the inversion formula $k(w) = -\frac1\pi \int_w^\infty Q'(v) (v - w)^{-1/2} \, dv$ of Proposition 1.7.8 and exchange the integrals. The inner integral is
$$\int_0^v \frac{dw}{\sqrt{(v - w)(w + c)}} = 2 \arctan\sqrt{v/c},$$
as one checks by differentiating in $v$ after the substitution $w = v x$. So $E(\theta) = -\frac{2}{\sin\theta} \int_0^\infty Q'(v) \arctan\sqrt{v/c} \, dv$. Integration by parts, with no boundary terms since $\arctan 0 = 0$ and $Q$ has compact support, gives
$$E(\theta) = \int_0^\infty \frac{Q(v)}{\sqrt v \, (v + \sin^2\theta)} \, dv.$$
Now substitute $v = \sinh^2(r/2)$, so that $Q(v) = g(r)/2$, $v^{-1/2} dv = \cosh(r/2) \, dr$ and $v + \sin^2\theta = \frac12(\cosh r - \cos 2\theta)$. This is the second formula.

For the third, we use the Fourier transform
$$\int_\mathbb{R} e^{ixt} \frac{\cosh(at)}{\cosh(\pi t)} \, dt = \frac{2 \cos(a/2) \cosh(x/2)}{\cosh x + \cos a}, \qquad |a| < \pi,$$
which is Exercise 3. Take $a = \pi - 2\theta$, so that $\cos a = -\cos 2\theta$ and $\cos(a/2) = \sin\theta$. By Fourier inversion, $\int_\mathbb{R} e^{-irt} \cosh(r/2) (\cosh r - \cos 2\theta)^{-1} \, dr = \pi \cosh((\pi - 2\theta) t)/(\sin\theta \cosh(\pi t))$. Write the second formula as $\frac12 \int_\mathbb{R}$, insert $g(r) = \frac{1}{2\pi} \int h(t) e^{-irt} \, dt$, and exchange the integrals, which is allowed since $h$ is rapidly decreasing on $\mathbb{R}$ and the other factor is integrable in $r$. This gives the third formula. The symmetry is clear from it. $\square$

The case $\theta = \pi/2$ is the rotation by $\pi$, and $E(\pi/2) = \frac14 \int h(t) / \cosh(\pi t) \, dt$. The case $\theta = \pi/3$ is a rotation of order $3$, and $E(\pi/3) = \frac{1}{2\sqrt3} \int h(t) \cosh(\pi t/3)/\cosh(\pi t) \, dt$. For $g(r) = e^{-r^2}$, which again has no compact support, a direct numerical integration of the three expressions gives $E(\pi/2) \approx 0.41892$ and $E(\pi/3) \approx 0.54247$ in each case.

**Proposition 3.7.5 (the unipotent constant over the rational numbers).** For the function $f$ above,
$$I_0(f) = (\gamma_E + \log 2) \, g(0) + \int_0^\infty k(w) \, w^{-1/2} \log w \, dw = \frac{h(0)}{4} - g(0) \log 2 - \frac{1}{2\pi} \int_\mathbb{R} h(t) \, \psi(1 + it) \, dt,$$
where $\gamma_E$ is Euler's constant and $\psi = \Gamma'/\Gamma$.

Lean: not stated yet

*Proof.* The function $\varphi$ of Theorem 3.4.6 is $\varphi(u) = \int_K f(k^{-1} n(u) k) \, dk$. Since $f_\infty$ is invariant under conjugation by $PO(2)$, $\varphi = \varphi_\infty \otimes \bigotimes_p \mathbf{1}_{\mathbb{Z}_p}$ with $\varphi_\infty(u) = f_\infty(n(u)) = k(u^2/4)$, by Lemma 1.7.3. Over $\mathbb{Q}$ the measure on $\mathbb{Q}^\times \backslash \mathbb{A}^1$ of Section 3.1 is Tate's measure, and the local zeta integral at $p$ is $(1 - p^{-s})^{-1}$. So $Z(\varphi, s) = \zeta(s) Z_\infty(s)$ with
$$Z_\infty(s) = \int_\mathbb{R} k(u^2/4) |u|^{s - 1} \, du = 2^s \int_0^\infty k(w) w^{s/2 - 1} \, dw,$$
by the substitution $w = u^2/4$. In particular $Z_\infty(1) = 2 \int_0^\infty k(w) w^{-1/2} \, dw = 2Q(0) = g(0) = \hat\varphi(0)$. Since $\zeta(s) = (s - 1)^{-1} + \gamma_E + O(s - 1)$,
$$I_0(f) = \lim_{s \to 1} \Big( \zeta(s) Z_\infty(s) - \frac{g(0)}{s - 1} \Big) = \gamma_E \, g(0) + Z_\infty'(1),$$
and $Z_\infty'(1) = g(0) \log 2 + \int_0^\infty k(w) w^{-1/2} \log w \, dw$. This is the first formula.

For the second we express $Z_\infty'(1)$ through $Q$. Let $\tilde Q(z) = \int_0^\infty Q(v) v^{z - 1} \, dv$ for $\mathrm{Re}(z) > 0$. Exchanging the integrals and using the beta integral $\int_0^w (w - v)^{-1/2} v^{z - 1} \, dv = B(z, \frac12) w^{z - 1/2}$ gives
$$Z_\infty(1 + 2z) = 2^{1 + 2z} \int_0^\infty k(w) w^{z - 1/2} \, dw = \frac{2^{1 + 2z} \, \Gamma(z + \frac12)}{\sqrt\pi \, \Gamma(z)} \, \tilde Q(z).$$
Since $Q$ is smooth on $[0, \infty)$ with compact support, $\tilde Q(z) = Q(0)/z + c_0 + O(z)$ near $z = 0$, with $c_0$ the constant term. With $1/\Gamma(z) = z + \gamma_E z^2 + O(z^3)$, $\Gamma(z + \frac12)/\sqrt\pi = 1 + \psi(\frac12) z + O(z^2)$ and $\psi(\frac12) = -\gamma_E - 2 \log 2$, the coefficient of $z$ in $Z_\infty(1 + 2z)$ is $2c_0 + 2Q(0)(2 \log 2 + \psi(\frac12) + \gamma_E) = 2 c_0$. So $Z_\infty'(1) = c_0$.

Next we compute $c_0$ from $g$. For $V > 0$,
$$c_0 = \int_0^V \big(Q(v) - Q(0)\big) \frac{dv}{v} + \int_V^\infty Q(v) \frac{dv}{v} + Q(0) \log V.$$
The substitution $v = \sinh^2(r/2)$ gives $dv/v = \coth(r/2) \, dr$. With $V = \sinh^2(R/2)$ and $R$ larger than the support of $g$,
$$c_0 = \frac12 \int_0^R \big(g(r) - g(0)\big) \coth(r/2) \, dr + g(0) \log\sinh(R/2).$$
Write $\coth(r/2) = 1 + 2/(e^r - 1)$. Since $\frac12 \int_0^R g(r) \, dr = h(0)/4$ and $g(0)(\log\sinh(R/2) - R/2) = -g(0) \log 2 + O(e^{-R})$, letting $R \to \infty$ gives
$$c_0 = \frac{h(0)}{4} - g(0) \log 2 + \int_0^\infty \frac{g(r) - g(0)}{e^r - 1} \, dr.$$
Gauss's formula $\psi(1 + s) = -\gamma_E + \int_0^\infty (1 - e^{-sr})(e^r - 1)^{-1} \, dr$ for $\mathrm{Re}(s) > -1$ follows from $\psi(1 + s) = -\gamma_E + \sum_{n \ge 1} (\frac1n - \frac{1}{n + s})$ by expanding $(e^r - 1)^{-1} = \sum_{n \ge 1} e^{-nr}$. Apply it with $s = it$, multiply by $h(t)/2\pi$ and integrate. Since $\frac{1}{2\pi} \int h(t) e^{-itr} \, dt = g(r)$, and the double integral converges absolutely because $|1 - e^{-itr}| \le |t| r$,
$$\frac{1}{2\pi} \int_\mathbb{R} h(t) \psi(1 + it) \, dt = -\gamma_E \, g(0) + \int_0^\infty \frac{g(0) - g(r)}{e^r - 1} \, dr.$$
So $I_0(f) = \gamma_E g(0) + c_0$ is the second formula. $\square$

As a check, take $k(w) = e^{-w}$, which has no compact support but for which every step is valid. Then $g(0) = 2\sqrt\pi$ and $\int_0^\infty e^{-w} w^{-1/2} \log w \, dw = \Gamma'(\frac12) = -\sqrt\pi(\gamma_E + 2 \log 2)$, so the first formula gives $I_0(f) = \sqrt\pi \, \gamma_E = 1.0230881\ldots$, and a numerical integration of the second formula, with $h(t) = 4\sqrt\pi \, e^{1/2} K_{it}(\frac12)$, gives the same value. The first formula is the one of Exercise 7: $I_0(f)$ is a weighted integral over the unipotent elements with the weight $\log|u|$.

**Proposition 3.7.6 (the geometric side over the rational numbers).** For the function $f$ above, $J_\alpha(f) = 0$ for every $\alpha \in \mathbb{Q}^\times$ with $\alpha \ne 1$, and the geometric side of Theorem 3.6.1 is
$$\frac{1}{12} \int_\mathbb{R} r h(r) \tanh(\pi r) \, dr + \frac18 \int_\mathbb{R} \frac{h(r)}{\cosh(\pi r)} \, dr + \frac{1}{3\sqrt3} \int_\mathbb{R} h(r) \frac{\cosh(\pi r/3)}{\cosh(\pi r)} \, dr + \sum_{\{\gamma\}} \frac{\ell(\gamma_0) \, g(\ell(\gamma))}{2 \sinh(\ell(\gamma)/2)} + I_0(f).$$
Here $\{\gamma\}$ runs over the conjugacy classes of hyperbolic elements of $\Gamma$, $\ell(\gamma)$ is defined by $|\mathrm{tr}\, \gamma| = 2\cosh(\ell(\gamma)/2)$, and $\gamma_0$ is the primitive element of $\Gamma$ with $\gamma = \gamma_0^m$ for some $m \ge 1$. The sum has finitely many nonzero terms.

Lean: not stated yet

*Proof.* Let $x \in G(\mathbb{A})$ and $\gamma \in G(\mathbb{Q})$ with $f(x^{-1} \gamma x) \ne 0$. At each prime $p$ the element $\gamma$ is conjugate in $PGL_2(\mathbb{Q}_p)$ to an element of $PGL_2(\mathbb{Z}_p)$, and at $\infty$ it is conjugate to an element of $G_1$. For $\gamma = m(\alpha)$ this means that $\alpha \in \mathbb{Z}_p^\times$ for every $p$, since an element of $GL_2(\mathbb{Z}_p)$ times a scalar has eigenvalues whose ratio is a unit, and that $\alpha > 0$. So $\alpha = 1$, and $J_\alpha(f) = 0$ for $\alpha \ne 1$, since the integrand of Definition 3.4.2 vanishes.

The identity term is $\mathrm{vol}(X_G) f(1) = \frac\pi3 k(0) = \frac{1}{12} \int r h(r) \tanh(\pi r) \, dr$, by Lemma 3.7.1 and Proposition 1.7.8. The unipotent constant is $I_0(f)$, which Proposition 3.7.5 computes.

It remains to compute the sum of the terms $J_o(f) = \int_{X_G} K_o(x, x) \, dx$ over the regular elliptic classes $o$ of $G(\mathbb{Q})$; these are the classes of elements that are not in any conjugate of $B(\mathbb{Q})$. By Lemma 3.7.1 we may take $x = (g, k_f) \in G_1 \times K_f$. Then $x^{-1} \gamma x \in G_1 \times K_f$ forces $\gamma \in G_1 \times K_f$, hence $\gamma \in \Gamma$, and $f(x^{-1} \gamma x) = f_\infty(g^{-1} \gamma g) = k(u(z, \gamma z))$ with $z = g \cdot i$. An element of $\Gamma$ with trace $t$ has characteristic polynomial $X^2 - tX + 1$, which has a rational root only if $t^2 - 4$ is a square. For an integer $t$ this happens only if $t = \pm 2$. So the elements of $\Gamma$ in the regular elliptic classes of $G(\mathbb{Q})$ are the elliptic elements of $\Gamma$, with $|t| < 2$, and the hyperbolic elements of $\Gamma$, with $|t| > 2$. By Lemma 3.7.1, part 2, the sum of the $J_o(f)$ is
$$\int_{\Gamma \backslash \mathbb{H}} \sum_{\gamma \in \Gamma, \, |\mathrm{tr}\,\gamma| \ne 2} k\big(u(z, \gamma z)\big) \, d\mu(z) = \sum_{\{\gamma\}} \int_{\Gamma_\gamma \backslash \mathbb{H}} k\big(u(z, \gamma z)\big) \, d\mu(z),$$
where $\{\gamma\}$ runs over the $\Gamma$-conjugacy classes with $|\mathrm{tr}\, \gamma| \ne 2$ and $\Gamma_\gamma$ is the centralizer of $\gamma$ in $\Gamma$. Only finitely many classes contribute, by Lemma 3.7.9 below and the compact support of $g$, and each term converges absolutely, as we now show. So the unfolding is valid.

An elliptic element of $\Gamma$ has a unique fixed point in $\mathbb{H}$, and some $\Gamma$-translate of this point lies in $\mathcal{D}$. By Volume 4, Theorem 1.1.4, part 3, every elliptic element of $\Gamma$ is conjugate to $S$, $ST$, $(ST)^2$, $TS$ or $(TS)^2$, and $TS = T (ST) T^{-1}$. The elements $ST$ and $(ST)^2$ are not conjugate: if $\eta ST \eta^{-1} = (ST)^2$, then $\eta$ fixes $\rho$, the unique fixed point of both, so $\eta$ lies in the abelian group generated by $ST$, and $\eta ST \eta^{-1} = ST$. So there are three elliptic classes, with centralizers of orders $2$, $3$ and $3$; the centralizer of an elliptic element is the stabilizer of its fixed point. For such a $\gamma$, conjugate in $G_1$ to $\kappa_\theta$,
$$\int_{\Gamma_\gamma \backslash \mathbb{H}} k\big(u(z, \gamma z)\big) \, d\mu(z) = \frac{1}{|\Gamma_\gamma|} E(\theta).$$
The element $S$ is $\kappa_{\pi/2}$. The elements $ST$ and $(ST)^2$ have trace $\pm 1$, so they are conjugate in $G_1$ to $\kappa_\theta$ with $2 \cos\theta = \pm 1$, that is, with $\theta \in \{\pi/3, 2\pi/3\}$. By Lemma 3.7.4 the three classes give $\frac12 E(\frac\pi2) + \frac23 E(\frac\pi3)$, which are the second and third terms.

A hyperbolic element $\gamma$ of $\Gamma$ is conjugate in $G_1$ to $a(e^{\ell})$ with $\ell = \ell(\gamma)$, and its centralizer in $G_1$ is a one-parameter group isomorphic to $\mathbb{R}$. So $\Gamma_\gamma$ is a discrete subgroup of $\mathbb{R}$ that contains $\gamma$, hence infinite cyclic, generated by a primitive $\gamma_0$. The proof of Lemma 1.8.2 applies and gives $\mathrm{vol}(\Gamma_\gamma \backslash G_\gamma) = \ell(\gamma_0)$, and Lemma 1.8.3 gives the orbital integral $g(\ell)/(2 \sinh(\ell/2))$. Their product is the term of the hyperbolic class. $\square$

### Selberg's trace formula for the modular surface

**Theorem 3.7.7 (Selberg).** Let $k \in C_c^\infty([0, \infty))$ be real, with transforms $g$ and $h$, and let $\psi_j$, $\lambda_j = \frac14 + t_j^2$ be as in Proposition 3.7.3. Then
$$\sum_{j \ge 1} h(t_j) + h\big(\tfrac{i}{2}\big) + \frac{1}{4\pi} \int_\mathbb{R} h(r) \Big( -\frac{\varphi'}{\varphi}\big(\tfrac12 + ir\big) \Big) dr - \frac14 h(0)$$
equals
$$\frac{1}{12} \int_\mathbb{R} r h(r) \tanh(\pi r) \, dr + \frac18 \int_\mathbb{R} \frac{h(r) \, dr}{\cosh(\pi r)} + \frac{1}{3\sqrt3} \int_\mathbb{R} \frac{h(r) \cosh(\pi r/3)}{\cosh(\pi r)} \, dr + \sum_{\{\gamma\}} \frac{\ell(\gamma_0) \, g(\ell(\gamma))}{2 \sinh(\ell(\gamma)/2)} + \frac{h(0)}{4} - g(0) \log 2 - \frac{1}{2\pi} \int_\mathbb{R} h(r) \psi(1 + ir) \, dr.$$
All sums and integrals converge absolutely.

Lean: not stated yet

*Proof.* Apply Theorem 3.6.1 to $f = f_\infty \otimes \mathbf{1}_{K_f}$, and insert Proposition 3.7.3, Proposition 3.7.6 and Proposition 3.7.5. For complex $k$, apply the result to the real and imaginary parts. $\square$

The proof uses everything that Theorem 3.6.1 uses, including the results that we cited. For this special $f$ some of them are easier. The continuation of the Eisenstein series that occurs is Proposition 3.1.9, which we proved from the Epstein zeta function, and the space $\mathcal{H}(1)^{PSO(2) \times K_f}$ is one dimensional.

**Remark 3.7.8 (comparison with the classical form).** Move the term $-\frac14 h(0)$ to the right side. The two terms $\frac14 h(0)$ then add up to $\frac14 h(0)(1 - \varphi(\frac12)) = \frac12 h(0)$, and the formula becomes the trace formula of Selberg for $PSL_2(\mathbb{Z})$ in the form of Iwaniec, *Spectral methods of automorphic forms*, Theorem 10.2. There the parabolic contribution is written $\frac14 h(0)(1 - \varphi(\frac12)) - g(0) \log 2 - \frac{1}{2\pi} \int h(r) \psi(1 + ir) \, dr$, for a group with one cusp of width $1$, and the elliptic contribution of an element of order $m$ fixing a point, with rotation angle $2\theta$, is written $(2m \sin\theta)^{-1} \int h(r) e^{-2\theta r} (1 + e^{-2\pi r})^{-1} \, dr$; Exercise 4 shows that this agrees with Lemma 3.7.4. In the adelic proof the two halves of $\frac12 h(0)$ have different origins. One comes from the unipotent constant $I_0(f)$, and the other from the operator $M(0)$. In the classical proof both come from the Maass-Selberg relation, as in Remark 3.5.7. The non-invariant terms of Theorem 3.6.1 do not vanish here. The weighted orbital integrals vanish because $\mathbb{Z}^\times = \{\pm 1\}$ and $f_\infty$ is supported on $G_1$, but $I_0(f)$ and the term with $M^{-1} M'$ remain. They are the parabolic terms of Selberg.

### Counting closed geodesics

The hyperbolic sum of Theorem 3.7.7 is finite because $g$ has compact support. For other test functions we need to count the classes. Chapter 1 counted them with the discs of Lemma 1.8.7, which uses a compact quotient. For $\Gamma = PSL_2(\mathbb{Z})$ we can count them with binary quadratic forms instead.

**Lemma 3.7.9 (counting hyperbolic classes).** For a hyperbolic $\gamma \in \Gamma$, lift $\gamma$ to $\begin{pmatrix} a & b \\ c & d \end{pmatrix} \in SL_2(\mathbb{Z})$ with trace $t = a + d > 2$, and put
$$Q_\gamma(x, y) = c x^2 + (d - a) x y - b y^2.$$
1. $Q_\gamma$ is a binary quadratic form of discriminant $t^2 - 4$, and $Q_{\eta \gamma \eta^{-1}} = Q_\gamma \circ \eta^{-1}$ for $\eta \in SL_2(\mathbb{Z})$. The element $\gamma$ is determined by $t$ and $Q_\gamma$.
2. The number of conjugacy classes of $\Gamma$ of hyperbolic elements with trace $t$ is at most $2(t/2 + 1)^2$.
3. The number of conjugacy classes of hyperbolic elements with $\ell(\gamma) \le L$ is $O(e^{3L/2})$, and the smallest value of $\ell(\gamma)$ is $\ell_1 = 2 \log\frac{3 + \sqrt5}{2}$.

Lean: not stated yet

*Proof.* For a column vector $v = (x, y)$, $Q_\gamma(v) = \det(v, \gamma v)$, as one checks by expanding. So $Q_{\eta\gamma\eta^{-1}}(v) = \det(\eta \eta^{-1} v, \eta \gamma \eta^{-1} v) = Q_\gamma(\eta^{-1} v)$. The discriminant is $(d - a)^2 + 4bc = (a + d)^2 - 4(ad - bc) = t^2 - 4$. The form gives $c$, $b$ and $d - a$, and $t$ gives $a + d$. This proves part 1. So the classes with trace $t$ inject into the classes of forms of discriminant $D = t^2 - 4$ under $SL_2(\mathbb{Z})$.

For part 2, Lagrange's reduction gives in each class a form $(A, B, C)$ with $|B| \le |A| \le |C|$: replace $(x, y)$ by $(x + ny, y)$ to get $|B| \le |A|$, and by $(-y, x)$ if $|C| < |A|$; the integer $|A|$ decreases at each exchange, so the process stops. Since $D$ is not a square, $A C \ne 0$. If $AC > 0$, then $D = B^2 - 4AC \le A^2 - 4A^2 < 0$. So $AC < 0$, and $D = B^2 + 4|A||C| \ge 4A^2$, that is, $|A| \le \sqrt D/2 < t/2$. The pair $(A, B)$ determines $C$. The number of pairs with $1 \le |A| \le M$ and $|B| \le |A|$ is $2 \sum_{a = 1}^M (2a + 1) = 2(M^2 + 2M) \le 2(M + 1)^2$.

For part 3, $\ell(\gamma) \le L$ means $t \le 2\cosh(L/2)$, and part 2 gives at most $\sum_{3 \le t \le 2\cosh(L/2)} 2(t/2 + 1)^2 = O(e^{3L/2})$ classes. The smallest trace is $3$, and $2\cosh(\ell_1/2) = 3$ gives $e^{\ell_1/2} = (3 + \sqrt5)/2$. The element $\begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix}$ has trace $3$. $\square$

The bound of part 3 is far from the truth. The map of part 1 is a bijection onto the classes of forms of discriminant $t^2 - 4$ (Exercise 5), and the number of these forms is governed by class numbers of real quadratic fields. Sarnak, *Class numbers of indefinite binary quadratic forms*, Journal of Number Theory 15 (1982), used this to turn the prime geodesic theorem for $\Gamma$, which says that the number of primitive hyperbolic classes with $\ell(\gamma_0) \le L$ is asymptotic to $e^L/L$, into an asymptotic formula for the sums of the class numbers $h(d)$ over the discriminants $d$ whose fundamental unit $\varepsilon_d$ satisfies $\varepsilon_d \le x$, a problem of Gauss.

**Theorem 3.7.10 (the trace formula for a larger class).** Let $\varepsilon > 0$, and let $h$ be an even holomorphic function on the strip $|\mathrm{Im}\, t| \le \frac12 + \varepsilon$ with $|h(t)| \le C (1 + |t|)^{-2 - \varepsilon}$ there. Let $g(r) = \frac{1}{2\pi} \int h(t) e^{-irt} \, dt$. Then the formula of Theorem 3.7.7 holds for $h$ and $g$, and all its terms converge absolutely.

Lean: not stated yet

*Sketch of proof.* The proof is that of Theorem 1.8.6, with three changes. First, the hyperbolic sum needs a bound of the form $O(e^{(1 + \delta) L})$ for every $\delta > 0$ for the number of classes with $\ell(\gamma) \le L$, since $g(r) = O(e^{-(1/2 + \varepsilon)|r|})$. Lemma 3.7.9 gives only $O(e^{3L/2})$. The required bound follows from Dirichlet's class number formula, which gives $h(d) \log\varepsilon_d = \sqrt d \, L(1, \chi_d)$ for the number $h(d)$ of classes of primitive forms of discriminant $d$, with $\varepsilon_d$ the fundamental solution of Pell's equation. With the elementary bound $L(1, \chi_d) = O(\log d)$, and since a form of discriminant $t^2 - 4$ is $m$ times a primitive form of discriminant $(t^2 - 4)/m^2$, this bounds the number of classes with trace $t$ by $O(t \log^2 t)$, and the number with $\ell(\gamma) \le L$ by $O(L^2 e^L)$. Second, the number of $j$ with $\lambda_j \le T$ must be $O(T)$, which follows from Theorem 3.7.7 applied to the functions $g = \phi_\varepsilon * \phi_\varepsilon$ of the proof of Proposition 1.8.4, now with the extra terms on both sides bounded by Lemma 3.7.2 and Proposition 3.7.5. Third, the terms with $-\varphi'/\varphi$ and $\psi$ converge because both functions are $O(\log(2 + |r|))$. The approximation of $h$ by Selberg transforms of compactly supported functions then works as in Theorem 1.8.6. Selberg's paper of 1956, Iwaniec, Theorem 10.2, and Hejhal, *The Selberg trace formula for PSL(2, R)*, Volume 2, Lecture Notes in Mathematics 1001, give the details. $\square$

### Weyl's law

**Theorem 3.7.11 (Weyl's law for the modular surface).** Let $N(T) = \#\{j \ge 1 : \lambda_j \le T\}$, the number of Maass cusp forms in an orthonormal basis as in Proposition 3.7.3 with eigenvalue at most $T$. Then
$$\sum_{j \ge 1} e^{-\tau\lambda_j} = \frac{1}{12\tau} + O\Big(\tau^{-1/2} \log\frac1\tau\Big) \quad (\tau \to 0), \qquad N(T) \sim \frac{T}{12} \quad (T \to \infty).$$
In particular there are infinitely many linearly independent Maass cusp forms for $PSL_2(\mathbb{Z})$.

Lean: not stated yet

*Proof.* Take $h(t) = e^{-\tau(1/4 + t^2)}$ with $0 < \tau \le \frac12$. It satisfies the conditions of Theorem 3.7.10, and $g(r) = e^{-\tau/4} e^{-r^2/4\tau}/\sqrt{4\pi\tau}$, as in Example 1.8.8. We estimate each term of Theorem 3.7.10 other than $\sum_j h(t_j) = \sum_j e^{-\tau\lambda_j}$. The residual term is $h(i/2) = 1$, and $\frac14 h(0) = O(1)$. The identity term is $\frac\pi3 k(0) = \frac{1}{12\tau} + O(1)$, by Example 1.7.9. The two elliptic terms are $O(1)$, since $|h(r)| \le 1$ and $1/\cosh(\pi r)$ and $\cosh(\pi r/3)/\cosh(\pi r)$ are integrable. By Lemma 3.7.2, $|\varphi'/\varphi(\frac12 + ir)| \le C \log(2 + |r|)$, and $|\psi(1 + ir)| \le C \log(2 + |r|)$ by Stirling's formula. Since
$$\int_\mathbb{R} e^{-\tau r^2} \log(2 + |r|) \, dr = O\Big(\tau^{-1/2} \log\frac1\tau\Big),$$
the continuous term and the last term of $I_0$ are $O(\tau^{-1/2} \log\frac1\tau)$, and $g(0) \log 2 = O(\tau^{-1/2})$. The hyperbolic sum is estimated as in Theorem 1.8.9: for $\ell \ge \ell_1$ and $\tau \le 1$ we have $\ell^2/4\tau \ge \ell_1^2/8\tau + \ell^2/8$, so the sum is at most
$$\frac{e^{-\ell_1^2/8\tau}}{\sqrt{4\pi\tau}} \sum_{\{\gamma\}} \frac{\ell(\gamma) \, e^{-\ell(\gamma)^2/8}}{2\sinh(\ell(\gamma)/2)},$$
and the last sum converges by Lemma 3.7.9. This tends to $0$ as $\tau \to 0$. Together these give the first claim. The measure $\nu = \sum_j \delta_{\lambda_j}$ is a positive measure on $[0, \infty)$, since $\lambda_j > 0$ by Proposition 3.7.3. Theorem 1.6.7 with $a = 1$ and $C = \frac{1}{12}$ gives the second claim. $\square$

The constant $\frac{1}{12}$ is $\mathrm{area}(\Gamma \backslash \mathbb{H})/4\pi$, as in Theorem 1.8.9. For a compact surface the error term in the heat trace is $O(1)$. Here it is larger, and Exercise 9 shows that it is of exact order $\tau^{-1/2} \log\frac1\tau$: the continuous spectrum and the unipotent constant both contribute to it.

**Remark 3.7.12 (the existence of Maass cusp forms).** No Maass cusp form for $PSL_2(\mathbb{Z})$ is known in closed form. Theorem 3.7.11 was the first proof that there are any, and it shows that there are as many as the area predicts. For a general cofinite group $\Gamma'$, the trace formula only gives that the number of eigenvalues of the cusp forms with $\lambda \le T$, plus the winding number $\frac{1}{4\pi} \int_{-\sqrt T}^{\sqrt T} -\frac{\varphi'}{\varphi}(\frac12 + ir) \, dr$ of the scattering determinant, is asymptotic to $\mathrm{area}(\Gamma' \backslash \mathbb{H}) T/4\pi$. For congruence groups the winding number is $O(\sqrt T \log T)$, by Lemma 3.7.2 and its analogues, and so the cusp forms satisfy Weyl's law. Phillips and Sarnak, *On cusp forms for co-finite subgroups of PSL(2, R)*, Inventiones Mathematicae 80 (1985), gave evidence that for a generic deformation of a cofinite group most cusp forms disappear, and the winding number then carries the main term. For $PSL_2(\mathbb{Z})$ Selberg obtained the second term: $N(T) = \frac{T}{12} - \frac{2}{\pi} \sqrt T \log\sqrt T + O(\sqrt T)$; see Hejhal's Lecture Notes in Mathematics 1001 and Iwaniec, Chapter 11. Numerical computations by Hejhal and later by Then and others give the smallest eigenvalue $\lambda_1 = \frac14 + t_1^2$ with $t_1 \approx 9.5337$, attained by an odd form.
