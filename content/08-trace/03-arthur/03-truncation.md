---
title: Truncation and the modified kernel
nodes: []
sources: [JL70]
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## Truncation and the modified kernel

The kernel $K(x, x)$ is not integrable over $X_G$, because its constant term grows in the cusp. Arthur's idea is to subtract the constant term in the cusp, at a height $T$ chosen in advance. Applied to functions, this gives the truncation operator $\Lambda^T$, an orthogonal projection on $L^2(X_G)$ that kills the constant term high in the cusp. Applied to the kernel, class by class, it gives the modified kernel $k^T(x)$. In this section we prove that $k^T$ is integrable for $G = PGL_2$, with a direct argument based on the Poisson summation formula. Then we prove the relation of Maass and Selberg, which computes the inner product of two truncated Eisenstein series in closed form. This relation is the key to the spectral side.

Our parameter $T$ is a real number. In Arthur's notes $T$ is a point of the space $\mathfrak{a}_0$, and for $PGL_2$ our $T$ corresponds to the value $\alpha(T)$ of the simple root, in the same way as our $H(x)$ corresponds to $\alpha(H_B(x))$.

### The truncation operator

Let $\hat \tau$ be the characteristic function of the half line $(0, \infty)$.

**Lemma 3.3.1 (one cusp at a time).** Let $T \ge 0$ and $x \in G(\mathbb{A})$. There is at most one coset $B(F) \delta$ in $B(F) \backslash G(F)$ with $H(\delta x) > T$. So the function
$$F^G(x, T) = 1 - \sum_{\delta \in B(F) \backslash G(F)} \hat \tau(H(\delta x) - T)$$
takes only the values $0$ and $1$. It is the characteristic function of the set $\{H_{\max} \le T\}$, which is compact by Lemma 3.2.1.

Lean: not stated yet

*Proof.* If $H(\delta x) > T$ and $H(\delta' x) > T$, then $H(\delta x) + H(\delta' x) > 0$. By part 1 of Lemma 3.1.2, applied to $\delta' \delta^{-1}$ and the point $\delta x$, this forces $\delta' \delta^{-1} \in B(F)$. $\square$

**Definition 3.3.2 (the truncation operator).** Let $T \ge 0$. For a locally integrable function $\varphi$ on $X_G$ put
$$(\Lambda^T \varphi)(x) = \varphi(x) - \sum_{\delta \in B(F) \backslash G(F)} \varphi_B(\delta x) \, \hat \tau(H(\delta x) - T).$$

By Lemma 3.3.1 the sum has at most one nonzero term. If $H_{\max}(x) \le T$ then $\Lambda^T \varphi(x) = \varphi(x)$. If $H(x) > T$ then $\Lambda^T \varphi(x) = \varphi(x) - \varphi_B(x)$. Classically, for $F = \mathbb{Q}$ and functions on $\Gamma \backslash \mathbb{H}$, this is the operation of Selberg and Zagier that removes the constant term $\int_0^1 \varphi(x + iy) \, dx$ above the height $y = e^T$ in the standard fundamental domain.

**Proposition 3.3.3 (properties of truncation).** Let $T \ge 0$ and write $P^T = 1 - \Lambda^T$.
1. For $\varphi \in L^2(X_G)$, $\|P^T \varphi\|^2 = \int \hat \tau(H(x) - T) |\varphi_B(x)|^2 \, dx \le \|\varphi\|^2$, the integral over $N(\mathbb{A}) T(F) \backslash G(\mathbb{A})$.
2. $P^T$ is self adjoint on $L^2(X_G)$.
3. For each locally integrable $\varphi$, $(P^T \varphi)_B(x) = \varphi_B(x)$ and $(\Lambda^T \varphi)_B(x) = 0$ if $H(x) > T$. Also
$$(\Lambda^T \varphi)_B(x) = \varphi_B(x) \big(1 - \hat \tau(H(x) - T)\big) - \int_\mathbb{A} \varphi_B(w \, n(u) \, x) \, \hat \tau(H(w \, n(u) \, x) - T) \, du.$$
4. $\Lambda^T$ is an orthogonal projection on $L^2(X_G)$.
5. For $\chi$ with $\chi^2 = 1$, $\Lambda^T(\chi \circ \det) = F^G(\cdot, T) \, \chi \circ \det$.

Lean: not stated yet

*Proof.* For part 1, the sum defining $P^T \varphi(x)$ has at most one term, so $|P^T \varphi(x)|^2 = \sum_\delta |\varphi_B(\delta x)|^2 \hat \tau(H(\delta x) - T)$. Integrate over $X_G$ and unfold. This gives the integral over $B(F) \backslash G(\mathbb{A})$ of $|\varphi_B|^2 \hat \tau(H - T)$, and then over $N(\mathbb{A}) T(F) \backslash G(\mathbb{A})$ since $N(F) \backslash N(\mathbb{A})$ has volume $1$. By the Cauchy-Schwarz inequality on $N(F) \backslash N(\mathbb{A})$ this is at most $\int_{B(F) \backslash G(\mathbb{A})} \hat \tau(H(x) - T) |\varphi(x)|^2 dx$, and folding back gives $\int_{X_G} \sum_\delta \hat \tau(H(\delta x) - T) |\varphi(x)|^2 dx \le \|\varphi\|^2$, again by Lemma 3.3.1. For part 2 the same unfolding gives
$$\langle P^T \varphi, \psi \rangle = \int_{N(\mathbb{A}) T(F) \backslash G(\mathbb{A})} \hat \tau(H(x) - T) \varphi_B(x) \overline{\psi_B(x)} \, dx,$$
which is symmetric in $\varphi$ and $\psi$. For part 3, take $u \in F \backslash \mathbb{A}$ and split $B(F) \backslash G(F)$ as $\{1\} \cup \{w \, n(\xi) : \xi \in F\}$ by the Bruhat decomposition. The term $\delta = 1$ of $P^T \varphi(n(u) x)$ is $\varphi_B(x) \hat \tau(H(x) - T)$. The other terms are $\varphi_B(w \, n(\xi + u) x) \hat \tau(H(w \, n(\xi + u) x) - T)$, and their sum over $\xi$, integrated over $u \in F \backslash \mathbb{A}$, gives the integral over $\mathbb{A}$. This proves the formula. If $H(x) > T \ge 0$, then $H(w \, n(u) \, x) \le -H(x) < T$ by part 1 of Lemma 3.1.2, so the integral vanishes and $(P^T \varphi)_B(x) = \varphi_B(x)$. For part 4, part 3 gives $P^T P^T \varphi(x) = \sum_\delta (P^T \varphi)_B(\delta x) \hat \tau(H(\delta x) - T) = P^T \varphi(x)$, because $(P^T\varphi)_B(\delta x) = \varphi_B(\delta x)$ whenever $\hat \tau(H(\delta x) - T) \ne 0$. A bounded self adjoint idempotent is an orthogonal projection, and so is $1 - P^T$. Part 5 holds because $\chi \circ \det$ is invariant under $N(\mathbb{A})$ on the left, so it is its own constant term. $\square$

The truncation operator does not commute with $R(g)$. It depends on $K$ through the function $H$. This is the source of the lack of invariance of the trace formula of Arthur, discussed in Remark 3.6.2.

### The modified kernel

We now truncate the kernel. Since $K(x, y)$ is a function of two variables, it is better to truncate it class by class, in a way that keeps it a sum over $G(F)$. We sort the elements of $G(F)$ by their characteristic polynomials.

**Definition 3.3.4 (classes and the modified kernel).** Let $\mathcal{O}$ be the set of the following subsets of $G(F)$.
1. The unipotent class $o_{\mathrm{unip}}$: the elements $\gamma$ whose lift to $GL_2(F)$ has a single eigenvalue. It is $\{1\}$ together with the conjugacy class of $n(1)$.
2. For $\alpha \in F^\times$ with $\alpha \ne 1$, the hyperbolic class $o_\alpha = o_{\alpha^{-1}}$: the elements $\gamma$ whose lift has two distinct eigenvalues in $F$ with ratio $\alpha$ or $\alpha^{-1}$. It is the conjugacy class of $m(\alpha)$.
3. The elliptic classes: for each regular elliptic $\gamma$, the conjugacy class of $\gamma$.

For $o \in \mathcal{O}$ and $f \in C_c^\infty(G(\mathbb{A}))$ put $K_o(x, y) = \sum_{\gamma \in o} f(x^{-1} \gamma y)$ and
$$K_{B, o}(x, y) = \sum_{\gamma \in o \cap T(F)} \int_{N(\mathbb{A})} f(x^{-1} \gamma n y) \, dn.$$
For $T \ge 0$ the *modified kernel* is
$$k_o^T(x) = K_o(x, x) - \sum_{\delta \in B(F) \backslash G(F)} K_{B, o}(\delta x, \delta x) \, \hat \tau(H(\delta x) - T), \qquad k^T(x) = \sum_{o \in \mathcal{O}} k_o^T(x).$$

The set $o \cap T(F)$ is $\{1\}$ for $o_{\mathrm{unip}}$, $\{m(\alpha), m(\alpha^{-1})\}$ for $o_\alpha$, which is one element when $\alpha = -1$, and empty for an elliptic class. In particular $k_o^T(x) = K_o(x, x)$ for an elliptic class. The sum $K_B(x, y) = \sum_o K_{B, o}(x, y)$ is the kernel of the operator $\varphi \mapsto (R(f)\varphi)_B$ on functions on $N(\mathbb{A}) T(F) \backslash G(\mathbb{A})$, and $k^T(x)$ is the diagonal value of $K(x, y)$ minus the truncation of $K_B$ in the first variable. The function $K_{B, o}(\delta x, \delta x)$ does not depend on the representative $\delta$, because $K_{B, o}(b x, b x) = K_{B, o}(x, x)$ for $b \in B(F)$. Indeed, for $\gamma \in T(F)$ and $b \in B(F)$ we have $b^{-1} \gamma n b = \gamma n'$, where $n \mapsto n'$ is a bijection of $N(\mathbb{A})$ that preserves the measure, because the diagonal part of $b$ has absolute value $1$.

**Theorem 3.3.5 (integrability of the modified kernel).** Let $f \in C_c^\infty(G(\mathbb{A}))$ with support in the compact set $C$, and let $c_C$ be the constant of part 2 of Lemma 3.1.2. Put $T_f = \max(0, c_C / 2)$. For $T \ge T_f$,
$$\sum_{o \in \mathcal{O}} \int_{X_G} |k_o^T(x)| \, dx < \infty.$$
Only finitely many classes $o_\alpha$ have $k_{o_\alpha}^T \ne 0$, and for $H_{\max}(x) > T$ the elliptic terms vanish.

Lean: not stated yet

*Proof.* By Lemma 3.3.1 we have $1 = F^G(x, T) + \sum_\delta \hat \tau(H(\delta x) - T)$. The kernel $K_o(x, x)$ is invariant under $x \mapsto \delta x$ for $\delta \in G(F)$, since $o$ is stable under conjugation. So
$$k_o^T(x) = F^G(x, T) K_o(x, x) + \sum_\delta \hat \tau(H(\delta x) - T) \big(K_o(\delta x, \delta x) - K_{B, o}(\delta x, \delta x)\big).$$
The first term is harmless: $F^G(\cdot, T)$ has compact support, and $\sum_o |K_o(x, x)| \le \sum_{\gamma \in G(F)} |f(x^{-1} \gamma x)|$ is bounded on compact sets, as in Lemma 2.1.4. For the second term, unfold the sum over $\delta$. It remains to bound
$$\sum_o \int_{B(F) \backslash G(\mathbb{A})} \hat \tau(H(x) - T) \, \big| K_o(x, x) - K_{B, o}(x, x) \big| \, dx.$$

Step 1. Let $H(x) > T \ge T_f$. If $f(x^{-1} \gamma x) \ne 0$, then $\gamma x = x c$ with $c \in C$, so $H(\gamma x) \ge H(x) - c_C$. If in addition $\gamma \notin B(F)$, then part 1 of Lemma 3.1.2 gives $2 H(x) - c_C \le 0$, which contradicts $H(x) > c_C / 2$. So only $\gamma \in B(F)$ contribute to $K_o(x, x)$. For an elliptic class $o \cap B(F)$ is empty, and the integrand vanishes. For the other classes, $o \cap B(F)$ is the set of elements $m(\beta) n(\xi)$ with $\beta \in o \cap T(F)$, identified with an element of $F^\times$, and $\xi \in F$. So
$$K_o(x, x) - K_{B, o}(x, x) = \sum_{\beta} \Big( \sum_{\xi \in F} f(x^{-1} m(\beta) n(\xi) x) - \int_\mathbb{A} f(x^{-1} m(\beta) n(u) x) \, du \Big).$$

Step 2. Write $x = n(u_0) m(a) k$. A direct computation, with $n(-u_0) m(\beta) = m(\beta) n(-u_0/\beta)$ and $m(a)^{-1} n(v) m(a) = n(v/a)$, gives
$$x^{-1} m(\beta) n(\xi) x = k^{-1} m(\beta) \, n\big((\xi + c_\beta u_0)/a\big) \, k, \qquad c_\beta = 1 - \beta^{-1}.$$
Let $\Phi_{k, \beta}(v) = f(k^{-1} m(\beta) n(v) k)$. This is a Schwartz-Bruhat function on $\mathbb{A}$. The functions $\Phi_{k, \beta}$, for $k \in K$, are bounded by a fixed function: at the finite places $f$ is invariant under an open compact subgroup, so only finitely many functions occur, and at the infinite places they depend continuously on $k$. Apply the Poisson summation formula, Theorem 5.3.4 of Volume 3, to $\xi \mapsto \Phi_{k, \beta}((\xi + c_\beta u_0)/a)$. Its Fourier transform at $\eta$ is $|a| \psi(-c_\beta u_0 \eta) \hat \Phi_{k, \beta}(a \eta)$. The term $\eta = 0$ is exactly the integral over $\mathbb{A}$. So the bracket in Step 1 is bounded by $|a| \sum_{\eta \in F^\times} |\hat \Phi_{k, \beta}(a \eta)|$.

Step 3. Integrate this bound over $B(F) \backslash G(\mathbb{A})$ with the measure $|a|^{-1} du_0 \, d^\times a \, dk$, where $u_0 \in F \backslash \mathbb{A}$ and $a \in F^\times \backslash \mathbb{A}^\times$. The factor $|a|$ cancels $|a|^{-1}$, the integral over $u_0$ gives $1$, and the sum over $\eta \in F^\times$ unfolds the integral over $F^\times \backslash \mathbb{A}^\times$. We get
$$\int_K \int_{|a| > e^T} |\hat \Phi_{k, \beta}(a)| \, d^\times a \, dk \le e^{-2T} \int_K \int_{\mathbb{A}^\times} |\hat \Phi_{k, \beta}(a)| \, |a|^2 \, d^\times a \, dk.$$
The inner integral is a Tate zeta integral at $s = 2$ of a function bounded by a fixed Schwartz-Bruhat function, and it converges by Proposition 5.4.6 of Volume 3.

Step 4. Only finitely many $\beta$ occur. Indeed $\Phi_{k, \beta} \ne 0$ only if $m(\beta) n(v) \in K C K$ for some $v$. The image of the compact set $K C K \cap B(\mathbb{A})$ in $T(\mathbb{A}) \cong \mathbb{A}^\times$ is compact, and its intersection with the discrete subgroup $F^\times$ is finite. So the sum over $o$ in Step 1 is a finite sum of finite integrals, and the elliptic classes contribute only through the first term. This proves the theorem. $\square$

The proof gives more: for $T \ge T_f$ the contribution of the region $H(x) > T$ is $O(e^{-2T})$. In Arthur's general proof the same role is played by a combinatorial lemma on the functions $\hat \tau_P$ and $\tau_P$ and by an estimate of a sum over a lattice by its integral (Arthur's notes, Section 8 and Theorem 6.1). For $PGL_2$ there is only one proper parabolic subgroup up to conjugation, and the combinatorics reduce to Lemma 3.3.1.

For $T \ge T_f$ define
$$J_o^T(f) = \int_{X_G} k_o^T(x) \, dx, \qquad J^T(f) = \sum_{o \in \mathcal{O}} J_o^T(f) = \int_{X_G} k^T(x) \, dx.$$
Section 3.4 computes $J_o^T(f)$ for each $o$, and Section 3.5 computes $J^T(f)$ from the spectral side.

### Truncated Eisenstein series

We need two facts about $\Lambda^T$ applied to Eisenstein series. The first is analytic, and we cite it.

**Proposition 3.3.6 (Arthur).** Let $\mu \in \Omega$, $\phi \in \mathcal{H}(\mu)$ and $T \ge 0$. For $s$ not a pole of $E(x, \phi, s)$, the function $\Lambda^T E(\cdot, \phi, s)$ is rapidly decreasing on $X_G$: for each $N$ there is a constant $C$ with $|\Lambda^T E(x, \phi, s)| \le C e^{-N H_{\max}(x)}$. The constant is locally uniform in $s$, and $s \mapsto \Lambda^T E(\cdot, \phi, s)$ is a meromorphic function with values in $L^2(X_G)$.

Lean: not stated yet

See Arthur's notes, Proposition 13.2, which proves this for any function of uniform moderate growth, and Langlands, Lecture Notes in Mathematics 544. For $PGL_2$ the idea is simple. If $H(x) > T$, then $\Lambda^T E(x) = E(x) - E_B(x)$ is the sum of the nonconstant Fourier coefficients of $u \mapsto E(n(u) x)$ on $F \backslash \mathbb{A}$, and these decay rapidly in $|a|$ because $E$ is smooth: integration by parts in the archimedean variable gains a factor $|a|^{-1}$ at each step.

The second fact is the relation of Maass and Selberg. We prove it from Proposition 3.3.6 and Theorem 3.1.7.

**Theorem 3.3.7 (Maass, Selberg, Langlands).** Let $\mu \in \Omega$, $\phi, \psi \in \mathcal{H}(\mu)$ and $T \ge 0$. For $s, t$ not poles of the Eisenstein series, with $s \ne \pm \bar t$,
$$\langle \Lambda^T E(\phi, s), \Lambda^T E(\psi, t) \rangle = \frac{\langle \phi, \psi \rangle e^{(s + \bar t) T} - \langle M(s) \phi, M(t) \psi \rangle e^{-(s + \bar t) T}}{s + \bar t} + \frac{\langle M(s)\phi, \psi \rangle e^{(\bar t - s) T}}{\bar t - s} + \frac{\langle \phi, M(t) \psi \rangle e^{(s - \bar t) T}}{s - \bar t}.$$
Here $E(\phi, s) = E(\cdot, \phi, s)$, and the inner products on the right are those of Section 3.1 on functions on $N(\mathbb{A}) T(F) \backslash G(\mathbb{A})$. The last two terms vanish unless $\mu^2 = 1$.

Lean: not stated yet

*Proof.* Both sides are meromorphic in $s$ and in $\bar t$: the left side by Proposition 3.3.6, the right side by Theorem 3.1.7. So it is enough to prove the identity for $\mathrm{Re}(t) > \max(|\mathrm{Re}(s)|, 1/2)$.

First, $\langle \Lambda^T E(\phi, s), \Lambda^T E(\psi, t) \rangle = \langle \Lambda^T E(\phi, s), E(\psi, t) \rangle$. Indeed, the difference is $\langle \Lambda^T E(\phi, s), P^T E(\psi, t) \rangle$. Unfold the sum over $\delta$ in $P^T$, as in part 2 of Proposition 3.3.3. The result is the integral of $\hat \tau(H - T) (\Lambda^T E(\phi, s))_B \overline{E_B(\psi, t)}$, which vanishes by part 3 of Proposition 3.3.3. The unfolding is allowed because $\Lambda^T E(\phi, s)$ is rapidly decreasing and $E_B(\psi, t)$ has moderate growth.

Next, unfold $E(\psi, t) = \sum_\delta \psi_t(\delta x)$, which converges since $\mathrm{Re}(t) > 1/2$. The integral of $|\Lambda^T E(\phi, s)| \sum_\delta |\psi_t(\delta x)|$ is finite, by the bound after Proposition 3.1.4 and the rapid decay. So
$$\langle \Lambda^T E(\phi, s), E(\psi, t) \rangle = \int_{N(\mathbb{A}) T(F) \backslash G(\mathbb{A})} (\Lambda^T E(\phi, s))_B(x) \, \overline{\psi_t(x)} \, dx.$$
Insert the formula of part 3 of Proposition 3.3.3, with $E_B(\phi, s) = \phi_s + (M(s)\phi)_{-s}$. We need one basic integral. For $\phi_1, \phi_2 \in \mathcal{H}(\mu)$ and $\lambda, \nu \in \mathbb{C}$, in the coordinates $x = m(a) k$,
$$\int_{H(x) \le T} \phi_{1, \lambda}(x) \overline{\phi_{2, \nu}(x)} \, dx = \langle \phi_1, \phi_2 \rangle \int_0^{e^T} r^{\lambda + \bar \nu + 1} r^{-1} \frac{dr}{r} = \langle \phi_1, \phi_2 \rangle \frac{e^{(\lambda + \bar \nu) T}}{\lambda + \bar \nu}$$
if $\mathrm{Re}(\lambda + \bar \nu) > 0$, and the integral over $H(x) > T$ is $-\langle \phi_1, \phi_2 \rangle e^{(\lambda + \bar \nu) T} / (\lambda + \bar \nu)$ if $\mathrm{Re}(\lambda + \bar \nu) < 0$. The first part of $(\Lambda^T E)_B$ is $E_B(\phi, s)$ on $H(x) \le T$. With $\nu = t$ and $\lambda = s$ or $\lambda = -s$, and $\mathrm{Re}(t) > |\mathrm{Re}(s)|$, it gives
$$\langle \phi, \psi \rangle \frac{e^{(s + \bar t) T}}{s + \bar t} + \langle M(s) \phi, \psi \rangle \frac{e^{(\bar t - s) T}}{\bar t - s}.$$
The second part is minus the integral over $x \in N(\mathbb{A}) T(F) \backslash G(\mathbb{A})$ and $u \in \mathbb{A}$ of $E_B(w \, n(u) \, x) \hat \tau(H(w \, n(u) \, x) - T) \overline{\psi_t(x)}$. Since $\psi_t$ is invariant under $N(\mathbb{A})$ on the left, the two integrals combine to one integral over $x \in T(F) \backslash G(\mathbb{A})$ of $E_B(w x) \hat \tau(H(w x) - T) \overline{\psi_t(x)}$. Replace $x$ by $w x$, which is allowed since $w$ normalizes $T(F)$ and $w^2 = 1$ in $G$. Then split the integral again over $N(\mathbb{A})$. The integral of $\psi_t(w \, n \, x)$ over $n \in N(\mathbb{A})$ is $(M(t)\psi)_{-t}(x)$, so the second part is
$$- \int_{H(x) > T} \big(\phi_s + (M(s)\phi)_{-s}\big)(x) \, \overline{(M(t)\psi)_{-t}(x)} \, dx = \langle \phi, M(t) \psi \rangle \frac{e^{(s - \bar t) T}}{s - \bar t} - \langle M(s)\phi, M(t)\psi \rangle \frac{e^{-(s + \bar t) T}}{s + \bar t}.$$
Here $\mathrm{Re}(s - \bar t) < 0$ and $\mathrm{Re}(-s - \bar t) < 0$, so the basic integral over $H > T$ applies. The four terms give the formula. $\square$

**Corollary 3.3.8 (the diagonal).** Let $\phi, \psi \in \mathcal{H}(\mu)$ and $y \in \mathbb{R}$ with $y \ne 0$. Then
$$\langle \Lambda^T E(\phi, iy), \Lambda^T E(\psi, iy) \rangle = 2T \langle \phi, \psi \rangle - \langle M(iy)^{-1} M'(iy) \phi, \psi \rangle + \frac{\langle M(-iy) \phi, \psi \rangle e^{2iyT} - \langle M(iy) \phi, \psi \rangle e^{-2iyT}}{2iy}.$$

Lean: not stated yet

*Proof.* Take $s = iy$ and $\bar t = -iy + z$ in Theorem 3.3.7, and let $z \to 0$. The left side is continuous in $z$, since the Eisenstein series are holomorphic on the unitary axis. By part 3 of Theorem 3.1.7, $\langle M(s)\phi, M(t)\psi \rangle = \langle M(\bar t) M(s) \phi, \psi \rangle$, and $M(-iy + z) M(iy) = 1 + z M'(-iy) M(iy) + O(z^2)$. So the first fraction tends to $2T \langle \phi, \psi \rangle - \langle M'(-iy) M(iy) \phi, \psi \rangle$. Differentiating $M(-s) M(s) = 1$ gives $M'(-s) M(s) = M(-s) M'(s) = M(s)^{-1} M'(s)$. The other two fractions have the limits $\langle M(iy) \phi, \psi \rangle e^{-2iyT}/(-2iy)$ and $\langle \phi, M(iy)\psi \rangle e^{2iyT}/(2iy)$, and $\langle \phi, M(iy) \psi \rangle = \langle M(-iy) \phi, \psi \rangle$. $\square$

The three terms have different sizes in $T$. The first grows linearly. The second is independent of $T$ and contains the logarithmic derivative of $M$, which for unramified data is the logarithmic derivative of a quotient of $L$-functions. The third oscillates, and it is bounded for $|y| \ge 1$. These are the three terms that appear on the spectral side.

**Example 3.3.9 (the residue).** Let $\chi^2 = 1$. By part 5 of Proposition 3.3.3 and Lemma 3.3.1,
$$\|\Lambda^T (\chi \circ \det)\|^2 = \mathrm{vol}(X_G) - \int_{X_G} \sum_\delta \hat \tau(H(\delta x) - T) \, dx = \mathrm{vol}(X_G) - \int_{e^T}^\infty r^{-1} \frac{dr}{r} = \mathrm{vol}(X_G) - e^{-T}.$$
Now apply Theorem 3.3.7 to $\phi = \psi = \phi_\chi$ with real $s = \frac12 + a$ and $t = \frac12 + b$, and compare the coefficients of $1/(ab)$ as $a, b \to 0$. By part 4 of Theorem 3.1.7, $E(\phi_\chi, s) = c_\chi \chi \circ \det / a + O(1)$ and $M(s) \phi_\chi = c_\chi \phi_\chi / a + O(1)$. On the left the coefficient is $c_\chi^2 (\mathrm{vol}(X_G) - e^{-T})$, by Proposition 3.3.6. On the right the first fraction contributes $-c_\chi^2 e^{-T}$. The last two fractions give
$$\frac{c_\chi}{b - a} \Big( \frac{e^{(b - a) T}}{a} - \frac{e^{(a - b) T}}{b} \Big) = \frac{c_\chi}{ab} \cdot \frac{b e^{(b - a) T} - a e^{(a - b) T}}{b - a} = \frac{c_\chi}{ab} \big(1 + O(|a| + |b|)\big),$$
so they contribute $c_\chi$. Hence $c_\chi^2 \mathrm{vol}(X_G) = c_\chi$. Since the pole exists, $c_\chi \ne 0$, and
$$c_\chi = \frac{1}{\mathrm{vol}(X_G)}.$$
For $F = \mathbb{Q}$ this agrees with Example 3.1.8: the residue of $M(s)\phi^\circ$ at $s = 1/2$ is $3/\pi$, and $\mathrm{vol}(X_G) = \pi/3$ by Exercise 1 of Section 3.8. The constant term of $\Lambda^T 1$ also shows why the truncation is natural. For $F = \mathbb{Q}$ and $K_f$-invariant functions, $\Lambda^T 1$ is the characteristic function of the part of the standard fundamental domain below the height $e^T$, and its area is $\frac{\pi}{3} - e^{-T}$.
