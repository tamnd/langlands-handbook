---
title: Point-pair invariants and the Selberg transform
nodes: []
sources: []
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## Point-pair invariants and the Selberg transform

From now on $G = PSL_2(\mathbb{R})$, $K = PSO(2)$ is the image of the rotations, and $\mathbb{H} = \{z = x + iy : y > 0\}$ is the upper half plane. The group $G$ acts on $\mathbb{H}$ by Möbius transformations, the action is transitive, and $K$ is the stabilizer of $i$. So $g \mapsto g \cdot i$ identifies $G / K$ with $\mathbb{H}$. A function on $\Gamma \backslash \mathbb{H}$ is a function on $\Gamma \backslash G$ that is invariant under right translation by $K$. This section computes the trace formula for the test functions $f$ on $G$ that are invariant under $K$ on both sides. For these $f$ the operator $R(f)$ acts on functions on $\Gamma \backslash \mathbb{H}$, and its eigenvalues are given by an integral transform of $f$, the Selberg transform. Our normalizations are those of Iwaniec, *Spectral methods of automorphic forms*, Chapter 1.

### Measures

The hyperbolic measure $d\mu(z) = y^{-2} \, dx \, dy$ on $\mathbb{H}$ is invariant under $G$, and the hyperbolic Laplacian
$$\Delta = -y^2 \Big( \frac{\partial^2}{\partial x^2} + \frac{\partial^2}{\partial y^2} \Big)$$
commutes with the action of $G$. With this sign $\Delta$ is a positive operator. We write its eigenvalues as $\lambda = s(1 - s) = \tfrac14 + t^2$, with $s = \tfrac12 + it$. For example $\Delta y^s = s(1 - s) y^s$. The hyperbolic distance $d(z, w)$ satisfies
$$\cosh d(z, w) = 1 + 2 u(z, w), \qquad u(z, w) = \frac{|z - w|^2}{4 \, \mathrm{Im}\, z \, \mathrm{Im}\, w},$$
so $u(z, w) = \sinh^2(d(z, w)/2)$, and $u(gz, gw) = u(z, w)$ for $g \in G$. Let $dk$ be the Haar measure of total mass $1$ on $K$. For $x \in \mathbb{R}$ and $y > 0$ let
$$n(x) = \begin{pmatrix} 1 & x \\ 0 & 1 \end{pmatrix}, \qquad a(y) = \begin{pmatrix} y^{1/2} & 0 \\ 0 & y^{-1/2} \end{pmatrix},$$
so that $n(x) a(y) \cdot i = x + iy$. Each $g \in G$ is $n(x) a(y) k$ for unique $x$, $y$ and $k \in K$, by the Iwasawa decomposition.

**Lemma 1.7.1 (the Haar measure of G).** The formula
$$\int_G f(g) \, dg = \int_{\mathbb{H}} \int_K f(n(x) a(y) k) \, dk \, \frac{dx \, dy}{y^2}$$
defines a Haar measure on $G$, and $G$ is unimodular. For a uniform lattice $\Gamma$ in $G$ the volume of $\Gamma \backslash G$ for this measure is the hyperbolic area of a fundamental domain of $\Gamma$ in $\mathbb{H}$.

Lean: not stated yet

*Proof.* For $f \in C_c(G)$ and $z \in \mathbb{H}$ let $F(z) = \int_K f(g_z k) \, dk$, where $g_z$ is any element with $g_z \cdot i = z$. Two choices differ by right multiplication by an element of $K$, so $F$ is well defined by the invariance of $dk$, and the formula says $\int_G f \, dg = \int_{\mathbb{H}} F \, d\mu$. Let $h \in G$ and $f_h(g) = f(hg)$. The element $h g_z$ maps $i$ to $h z$, so the function $F$ of $f_h$ is $z \mapsto F(hz)$. By the invariance of $\mu$, $\int f_h \, dg = \int F(hz) \, d\mu(z) = \int f \, dg$. So the measure is left invariant. It is a positive Radon measure that is not zero, so it is a Haar measure. The group $G$ is unimodular because the modular function is a continuous homomorphism to $\mathbb{R}_{>0}$, and $G$ is equal to its commutator subgroup. For the last statement, a fundamental domain $F_\Gamma$ in $\mathbb{H}$ gives a fundamental domain $\{n(x) a(y) k : x + iy \in F_\Gamma, k \in K\}$ in $G$, of volume $\mu(F_\Gamma)$. $\square$

We use this measure on $G$ for the rest of the chapter. Then $\mathrm{vol}(\Gamma \backslash G) = \mathrm{area}(\Gamma \backslash \mathbb{H})$.

### Point-pair invariants

**Definition 1.7.2 (point-pair invariant).** A *point-pair invariant* is a function on $\mathbb{H} \times \mathbb{H}$ of the form $k(u(z, w))$, where $k : [0, \infty) \to \mathbb{C}$. We say that $k$ is in $C_c^\infty([0, \infty))$ if $k$ is the restriction to $[0, \infty)$ of a smooth function on $\mathbb{R}$ with compact support.

**Lemma 1.7.3.** For $g = \pm \begin{pmatrix} a & b \\ c & d \end{pmatrix} \in G$,
$$u(g \cdot i, i) = \frac{a^2 + b^2 + c^2 + d^2 - 2}{4}.$$
If $k \in C_c^\infty([0, \infty))$, then $f(g) = k(u(g \cdot i, i))$ is a function in $C_c^\infty(G)$ that is invariant under $K$ on the left and on the right.

Lean: not stated yet

*Proof.* We have $g \cdot i = (ai + b)/(ci + d)$, with imaginary part $(c^2 + d^2)^{-1}$, and
$$g \cdot i - i = \frac{(b + c) + i(a - d)}{ci + d}, \qquad |g \cdot i - i|^2 = \frac{(b + c)^2 + (a - d)^2}{c^2 + d^2}.$$
So $4 u(g \cdot i, i) = (b + c)^2 + (a - d)^2 = a^2 + b^2 + c^2 + d^2 - 2(ad - bc)$, and $ad - bc = 1$. The right side is a polynomial in the entries, so $f$ is smooth. The set $\{g : a^2 + b^2 + c^2 + d^2 \le C\}$ is compact, so $f$ has compact support. For $k_1, k_2 \in K$, $u(k_1 g k_2 \cdot i, i) = u(k_1 g \cdot i, k_1 \cdot i) = u(g \cdot i, i)$. $\square$

Let $\Gamma \subset G$ be a uniform lattice, and identify $L^2(\Gamma \backslash \mathbb{H})$, for the measure $\mu$, with the subspace $L^2(\Gamma \backslash G)^K$ of right $K$-invariant functions.

**Lemma 1.7.4.** Let $k \in C_c^\infty([0, \infty))$ and let $f$ be as in Lemma 1.7.3. Then $R(f)$ maps $L^2(\Gamma \backslash G)$ into $L^2(\Gamma \backslash G)^K$ and kills the orthogonal complement of $L^2(\Gamma \backslash G)^K$. On $L^2(\Gamma \backslash \mathbb{H})$ it is the integral operator
$$R(f) \psi(z) = \int_{\mathbb{H}} k(u(z, w)) \psi(w) \, d\mu(w) = \int_{\Gamma \backslash \mathbb{H}} \sum_{\gamma \in \Gamma} k(u(z, \gamma w)) \, \psi(w) \, d\mu(w).$$

Lean: not stated yet

*Proof.* Let $e_K$ be the orthogonal projection onto $L^2(\Gamma \backslash G)^K$, given by $e_K \varphi(x) = \int_K \varphi(x k) \, dk$. The invariance of $f$ on both sides gives $R(f) = R(k_1) R(f) R(k_2)$ for $k_1, k_2 \in K$, and averaging over $k_1$ and $k_2$ gives $R(f) = e_K R(f) e_K$. This proves the first two statements. For $\psi$ on $\mathbb{H}$ and $\varphi(y) = \psi(y \cdot i)$,
$$R(f) \varphi(x) = \int_G f(x^{-1} y) \varphi(y) \, dy = \int_G k(u(x^{-1} y \cdot i, i)) \, \psi(y \cdot i) \, dy.$$
By the invariance of $u$, $u(x^{-1} y \cdot i, i) = u(y \cdot i, x \cdot i)$. The integrand is right $K$-invariant in $y$, so by Lemma 1.7.1 the integral is $\int_{\mathbb{H}} k(u(w, z)) \psi(w) \, d\mu(w)$ with $z = x \cdot i$. The second form follows by folding the integral over $\mathbb{H}$ along a fundamental domain of $\Gamma$, as in Proposition 1.2.2. $\square$

So the kernel of $R(f)$ on $\Gamma \backslash \mathbb{H}$ is $K(z, w) = \sum_{\gamma} k(u(z, \gamma w))$, and the sum has finitely many nonzero terms for $z$ and $w$ in a compact set.

### The Selberg transform

**Definition 1.7.5 (the Selberg transform).** Let $k \in C_c^\infty([0, \infty))$. Put
$$Q(v) = \int_v^\infty \frac{k(u)}{\sqrt{u - v}} \, du \quad (v \ge 0), \qquad g(r) = 2 Q\big(\sinh^2(r/2)\big), \qquad h(t) = \int_{\mathbb{R}} g(r) e^{irt} \, dr.$$
The function $h$ is the *Selberg transform* of $k$.

The substitution $u = v + s$ gives $Q(v) = \int_0^\infty k(v + s) s^{-1/2} \, ds$, so $Q$ is in $C_c^\infty([0, \infty))$ and $Q' (v) = \int_0^\infty k'(v + s) s^{-1/2} \, ds$. The function $g$ is even, smooth, and compactly supported. Hence $h$ is even, and by the theorem of Paley and Wiener it extends to an entire function of $t$ that decreases faster than each power of $|t|$ in each horizontal strip $|\mathrm{Im}\, t| \le c$.

The point of the transform is that a point-pair invariant acts on every eigenfunction of $\Delta$ by a scalar, and the scalar depends only on the eigenvalue. The proof uses functions that are radial about a point.

**Lemma 1.7.6 (radial eigenfunctions).** Let $\lambda \in \mathbb{C}$ and $z_0 \in \mathbb{H}$. Up to a constant factor, there is exactly one smooth function $\omega$ on $\mathbb{H}$ with $\Delta \omega = \lambda \omega$ that depends only on $d(z, z_0)$. It satisfies $\omega(z_0) \ne 0$ if it is not zero.

Lean: not stated yet

*Proof.* In geodesic polar coordinates $(r, \theta)$ about $z_0$ the hyperbolic metric is $dr^2 + \sinh^2 r \, d\theta^2$, and
$$\Delta = -\Big( \frac{\partial^2}{\partial r^2} + \coth r \, \frac{\partial}{\partial r} + \frac{1}{\sinh^2 r} \frac{\partial^2}{\partial \theta^2} \Big).$$
A radial function $\omega = F(r)$ is an eigenfunction if and only if $F'' + \coth r \, F' + \lambda F = 0$ for $r > 0$. This equation has a regular singular point at $r = 0$, where $\coth r = 1/r + O(r)$, and both roots of its indicial equation are $0$. By the method of Frobenius, there is a solution $F_1$ that is analytic and even at $0$ with $F_1(0) = 1$, and every other solution is $c_1 F_1 + c_2 F_2$ with $F_2 = F_1 \log r + (\text{analytic})$. A smooth radial function is bounded near $z_0$, so $c_2 = 0$. Conversely $F_1(r)$ is an analytic function of $r^2$, hence of $\cosh r$, so $F_1(d(z, z_0))$ is smooth on $\mathbb{H}$. $\square$

**Theorem 1.7.7 (Selberg).** Let $k \in C_c^\infty([0, \infty))$ with Selberg transform $h$. Let $\psi$ be a smooth function on $\mathbb{H}$ with $\Delta \psi = \lambda \psi$, and write $\lambda = \tfrac14 + t^2$ with $t \in \mathbb{C}$. Then
$$\int_{\mathbb{H}} k(u(z, w)) \psi(w) \, d\mu(w) = h(t) \, \psi(z) \qquad \text{for all } z \in \mathbb{H}.$$

Lean: not stated yet

No growth condition on $\psi$ is needed, because $k$ has compact support. The two choices of $t$ give the same value, since $h$ is even.

*Proof.* Fix $z$. Choose $g \in G$ with $g \cdot i = z$. The function $\psi \circ g$ is also an eigenfunction with eigenvalue $\lambda$, and $u(z, gw) = u(i, w)$, so after the substitution $w \mapsto gw$ we may assume $z = i$. Let $\psi^\natural(w) = \int_K \psi(\kappa \cdot w) \, d\kappa$ be the radial average of $\psi$ about $i$. It is smooth, it is radial about $i$, it satisfies $\Delta \psi^\natural = \lambda \psi^\natural$ because $\Delta$ commutes with each rotation $\kappa$, and $\psi^\natural(i) = \psi(i)$. The function $w \mapsto k(u(i, w))$ is radial about $i$ and $\mu$ is invariant under $K$, so
$$\int_{\mathbb{H}} k(u(i, w)) \psi(w) \, d\mu(w) = \int_{\mathbb{H}} k(u(i, w)) \psi^\natural(w) \, d\mu(w).$$
By Lemma 1.7.6, $\psi^\natural = \psi(i) \, \omega_\lambda$, where $\omega_\lambda$ is the radial eigenfunction about $i$ with $\omega_\lambda(i) = 1$. So the integral is $\Lambda(\lambda) \psi(i)$, where $\Lambda(\lambda) = \int k(u(i, w)) \omega_\lambda(w) \, d\mu(w)$ depends only on $k$ and $\lambda$.

It remains to compute $\Lambda(\lambda)$. Apply what we have proved to the eigenfunction $\psi(w) = (\mathrm{Im}\, w)^s$ with $s = \tfrac12 + it$, for which $\psi(i) = 1$. Then
$$\Lambda(\lambda) = \int_0^\infty \int_{\mathbb{R}} k\Big( \frac{x^2 + (y - 1)^2}{4y} \Big) dx \; y^{s - 2} \, dy.$$
For fixed $y$ put $v = (y - 1)^2 / 4y$ and $u = v + x^2 / 4y$. Then $dx = \sqrt{y} \, (u - v)^{-1/2} \, du$ on each half line $x > 0$ and $x < 0$, so the inner integral is $2 \sqrt{y} \, Q(v)$. Now put $y = e^r$. Then $v = \sinh^2(r/2)$, $dy = e^r \, dr$, and
$$\Lambda(\lambda) = \int_{\mathbb{R}} 2 Q\big(\sinh^2(r/2)\big) e^{r/2} e^{(s - 2) r} e^r \, dr = \int_{\mathbb{R}} g(r) e^{(s - 1/2) r} \, dr = \int_{\mathbb{R}} g(r) e^{irt} \, dr = h(t).$$
All integrals converge absolutely, since $k$ has compact support. $\square$

The function $\omega_\lambda$ in the proof is the *spherical function* of $G$ with eigenvalue $\lambda$, and the theorem says that $h(t)$ is the spherical transform of $f$. The Selberg transform is the spherical transform computed in three explicit steps: an Abel transform $k \mapsto Q$, a change of variable $Q \mapsto g$, and a Fourier transform $g \mapsto h$. Each step can be inverted.

**Proposition 1.7.8 (inversion).** Let $k \in C_c^\infty([0, \infty))$ with transforms $Q$, $g$, $h$. Then
$$k(u) = -\frac{1}{\pi} \int_u^\infty \frac{Q'(v)}{\sqrt{v - u}} \, dv, \qquad g(r) = \frac{1}{2\pi} \int_{\mathbb{R}} h(t) e^{-irt} \, dt,$$
and
$$k(0) = \frac{1}{4\pi} \int_{\mathbb{R}} t \, h(t) \tanh(\pi t) \, dt.$$
Conversely, every even function $g \in C_c^\infty(\mathbb{R})$ arises from a unique $k \in C_c^\infty([0, \infty))$ in this way.

Lean: not stated yet

*Proof.* The formula for $g$ is Fourier inversion. For the first formula, insert $Q'(v) = \int_v^\infty k'(x) (x - v)^{-1/2} \, dx$ and change the order of integration:
$$\int_u^\infty \frac{Q'(v)}{\sqrt{v - u}} \, dv = \int_u^\infty k'(x) \int_u^x \frac{dv}{\sqrt{(x - v)(v - u)}} \, dx = \pi \int_u^\infty k'(x) \, dx = -\pi k(u).$$
The inner integral is $\pi$ for every $x > u$, by the substitution $v = u + (x - u) \sin^2 \theta$.

For $k(0)$, use the first formula at $u = 0$ and the substitution $v = \sinh^2(r/2)$, with $dv = \tfrac12 \sinh r \, dr$ and $Q'(v) = g'(r) / \sinh r$. This gives
$$k(0) = -\frac{1}{\pi} \int_0^\infty \frac{g'(r)}{\sinh r} \cdot \frac{\sinh r}{2 \sinh(r/2)} \, dr = -\frac{1}{2\pi} \int_0^\infty \frac{g'(r)}{\sinh(r/2)} \, dr.$$
Since $h$ is even, differentiation of the formula for $g$ gives $g'(r) = -\frac{1}{2\pi} \int_{\mathbb{R}} t \, h(t) \sin(rt) \, dt$. Insert this, and change the order of integration. This is valid because $h$ decreases rapidly and $|\sin(rt) / \sinh(r/2)| \le \min(2|t|, 1/\sinh(r/2))$ is integrable over $r > 0$ with a bound of order $1 + \log(1 + |t|)$. With the classical integral
$$\int_0^\infty \frac{\sin(rt)}{\sinh(r/2)} \, dr = \pi \tanh(\pi t),$$
we get $k(0) = \frac{1}{4\pi^2} \int t \, h(t) \, \pi \tanh(\pi t) \, dt$, which is the claim.

For the converse, let $g \in C_c^\infty(\mathbb{R})$ be even. Then $g(r) = G_0(r^2)$ with $G_0$ smooth, by a theorem of Whitney. The function $v \mapsto r^2 = 4 \, \mathrm{arsinh}(\sqrt{v})^2$ is analytic on a neighbourhood of $[0, \infty)$, because $\mathrm{arsinh}(x)^2$ is an even analytic function of $x$. So $Q(v) = \tfrac12 G_0(4 \, \mathrm{arsinh}(\sqrt v)^2)$ is in $C_c^\infty([0, \infty))$, and the first formula defines $k \in C_c^\infty([0, \infty))$. The computation above, read backwards, shows that this $k$ has the transform $Q$. Uniqueness follows from the first formula. $\square$

The formula for $k(0)$ is the Plancherel formula of $G$ for bi-$K$-invariant functions. The function $f(g) = k(u(g \cdot i, i))$ has $f(1) = k(0)$, and the measure $\frac{1}{4\pi} t \tanh(\pi t) \, dt$ is the Plancherel measure of the spherical principal series. In the trace formula, $k(0)$ times the area is the term of the identity.

**Example 1.7.9 (the heat kernel).** Let $\tau > 0$ and $h(t) = e^{-\tau(1/4 + t^2)}$. Then
$$g(r) = \frac{1}{2\pi} \int_{\mathbb{R}} e^{-\tau/4} e^{-\tau t^2} e^{-irt} \, dt = \frac{e^{-\tau/4}}{\sqrt{4\pi\tau}} \, e^{-r^2/4\tau}.$$
This $g$ does not have compact support, but the inversion formula still defines a function $k_\tau$, which decreases rapidly, and $k_\tau(u(z, w))$ is the heat kernel of $\mathbb{H}$: the kernel of $e^{-\tau \Delta}$. By Proposition 1.7.8,
$$k_\tau(0) = \frac{1}{4\pi} \int_{\mathbb{R}} t \, e^{-\tau(1/4 + t^2)} \tanh(\pi t) \, dt = \frac{1}{4\pi\tau} \big( 1 + O(\tau) \big), \qquad \tau \to 0.$$
For the asymptotics, write $\tanh(\pi t) = 1 - 2/(e^{2\pi t} + 1)$ for $t > 0$. The term $1$ gives $\frac{1}{2\pi} \int_0^\infty t e^{-\tau t^2} \, dt = \frac{1}{4\pi\tau}$, and the other term is bounded by $\frac{1}{\pi} \int_0^\infty 2t e^{-2\pi t} \, dt$, a constant. The leading term $1/4\pi\tau$ is the same as for the Euclidean plane in Example 1.6.6, with $n = 2$. Locally the hyperbolic plane looks like the Euclidean plane, and the leading term sees only this.
