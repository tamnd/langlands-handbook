---
title: The spectral side
nodes: []
sources: [JL70]
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## The spectral side

This section computes $J^T(f)$ from the spectral decomposition of Section 3.2. The cuspidal part gives $\sum_\pi \mathrm{tr} \, \pi(f)$, as in Chapter 2. The residual part gives $\sum_\chi \chi(f)$, corrected by a term that decays like $e^{-T}$. The continuous part is computed with the relation of Maass and Selberg in the form of Corollary 3.3.8. It gives a term linear in $T$, a term with the logarithmic derivative of $M(s)$, and a term that oscillates in $T$. We show that the linear terms of the two sides agree, by Fourier inversion on $F^\times \backslash \mathbb{A}^\times$. Since both sides are then linear in $T$ up to the oscillating term, this term is a constant, and a limit as $T \to \infty$ computes it. Throughout, $f \in C_c^\infty(G(\mathbb{A}))$ is $K$-finite on both sides, and $T \ge T_f$. The restriction to $K$-finite functions is removed in Arthur's work; see Remark 3.6.2.

### Traces of induced representations

For $\mu \in \Omega$ and $s \in \mathbb{C}$ let $I(\mu, s, f) = \int_{G(\mathbb{A})} f(g) I(\mu, s, g) \, dg$. Since $f$ is $K$-finite on both sides, this operator has finite rank on $\mathcal{H}(\mu)$.

**Lemma 3.5.1 (the trace of an induced representation).** For $\mu \in \Omega$ and $s \in \mathbb{C}$,
$$\mathrm{tr} \, I(\mu, s, f) = \int_{\mathbb{A}^\times} \mu(a) |a|^s f_B(a) \, d^\times a,$$
with $f_B$ as in Proposition 3.4.5. In particular $\mathrm{tr} \, I(\mu, iy, f)$ is a rapidly decreasing function of $y \in \mathbb{R}$.

Lean: not stated yet

*Proof.* For $\phi \in \mathcal{H}(\mu)$ and $k_1 \in K$,
$$(I(\mu, s, f) \phi)_s(k_1) = \int_{G(\mathbb{A})} f(y) \phi_s(k_1 y) \, dy = \int_{G(\mathbb{A})} f(k_1^{-1} y) \phi_s(y) \, dy.$$
Write $y = n \, m(a) \, k_2$, with $dy = |a|^{-1} dn \, d^\times a \, dk_2$ and $\phi_s(y) = \mu(a) |a|^{s + 1/2} \phi(k_2)$. So $I(\mu, s, f)$ acts on the restrictions to $K$ by the integral operator with the kernel
$$k(k_1, k_2) = \int_{\mathbb{A}^\times} \int_{N(\mathbb{A})} f(k_1^{-1} n \, m(a) \, k_2) \, \mu(a) |a|^{s - 1/2} \, dn \, d^\times a.$$
The kernel is smooth, and the operator has finite rank, so its trace is $\int_K k(k, k) \, dk$. Write $n \, m(a) = m(a) n'$, with $n = m(a) n' m(a)^{-1}$ and $dn = |a| \, dn'$. Then
$$\mathrm{tr} \, I(\mu, s, f) = \int_K \int_{\mathbb{A}^\times} \int_{N(\mathbb{A})} f(k^{-1} m(a) n' k) \, \mu(a) |a|^{s + 1/2} \, dn' \, d^\times a \, dk,$$
which is the formula. The function $f_B$ is smooth with compact support on $\mathbb{A}^\times$, so its Mellin transform decays rapidly on vertical lines. $\square$

The lemma is the global form of Theorem 1.7.7 and of the character formula for induced representations: the character of $I(\mu, s)$ is supported on the split elements, and $f_B$ is the orbital integral of $f$ there, by Proposition 3.4.5.

### The truncated kernel

The analytic input on the spectral side is the following theorem of Arthur.

**Theorem 3.5.2 (Arthur).** Let $T \ge T_f$, possibly after enlarging $T_f$ in a way that depends only on the support of $f$. Then
$$J^T(f) = \int_{X_G} \Lambda_2^T K(x, x) \, dx,$$
where $\Lambda_2^T K(x, y)$ is the truncation $\Lambda^T$ applied to $K(x, y)$ as a function of $y$. Also, the expansion of Proposition 3.2.9 may be integrated term by term:
$$J^T(f) = \sum_\pi \mathrm{tr} \, \pi(f) + \int_{X_G} \Lambda_2^T K_{\mathrm{res}}(x, x) \, dx + \frac{1}{4\pi} \sum_{\mu \in \Omega} \int_\mathbb{R} \sum_\psi \langle \Lambda^T E(I(\mu, iy, f)\psi, iy), \Lambda^T E(\psi, iy) \rangle \, dy,$$
with $\psi$ running through an orthonormal basis of $\mathcal{H}(\mu)$, and the sum and integral converge absolutely.

Lean: not stated yet

This is Theorem 14.1(c) and Theorem 15.1 of Arthur's notes, which refer to Arthur, *On a family of distributions obtained from Eisenstein series II*, American Journal of Mathematics 104 (1982). The proof that $\int k^T$ equals $\int \Lambda_2^T K$ is a variant of the proof of Theorem 3.3.5: both sides are built from the kernel and its constant term, and their difference is controlled by the same lattice point arguments. For $GL_2$, Arthur's notes contain a direct argument for the key estimate (Section 14). The second statement uses the fact that $\Lambda^T$ is self adjoint, so that $\int E(x, \phi, iy) \overline{\Lambda^T E(x, \psi, iy)} \, dx$ equals the inner product of the two truncated Eisenstein series, as in the first step of the proof of Theorem 3.3.7. The cuspidal kernel is unchanged by $\Lambda_2^T$, since cusp forms have constant term $0$, and its integral is $\sum_\pi \mathrm{tr} \, \pi(f)$ by Theorem 2.1.6 and the proof of Theorem 2.3.6.

**Proposition 3.5.3 (the expansion in $T$).** For $T \ge T_f$,
$$J^T(f) = \sum_\pi \mathrm{tr} \, \pi(f) + \sum_{\chi^2 = 1} \chi(f) \Big( 1 - \frac{e^{-T}}{\mathrm{vol}(X_G)} \Big) + \frac{1}{4\pi} \sum_{\mu \in \Omega} \int_\mathbb{R} \Big( 2T \, \mathrm{tr} \, I(\mu, iy, f) - \mathrm{tr}\big(M(iy)^{-1} M'(iy) I(\mu, iy, f)\big) \Big) dy + \mathrm{Osc}(T),$$
where
$$\mathrm{Osc}(T) = \frac{1}{4\pi} \sum_{\mu \in \Omega} \int_\mathbb{R} \frac{a_\mu(y) e^{2iyT} - b_\mu(y) e^{-2iyT}}{2iy} \, dy,$$
with $a_\mu(y) = \mathrm{tr}(M(-iy) I(\mu, iy, f))$ and $b_\mu(y) = \mathrm{tr}(M(iy) I(\mu, iy, f))$. Here $\mathrm{tr}(A)$ means $\sum_\psi \langle A \psi, \psi \rangle$, over an orthonormal basis of $\mathcal{H}(\mu)$, so $a_\mu = b_\mu = 0$ unless $\mu^2 = 1$. All the integrals converge absolutely.

Lean: not stated yet

*Proof.* The residual kernel is $K_{\mathrm{res}}(x, y) = \mathrm{vol}(X_G)^{-1} \sum_\chi \chi(f) \chi(\det x) \chi(\det y)$. By part 5 of Proposition 3.3.3, truncation in $y$ replaces $\chi(\det y)$ by $F^G(y, T) \chi(\det y)$. On the diagonal $\chi(\det x)^2 = 1$, so the integral of $\Lambda_2^T K_{\mathrm{res}}(x, x)$ is $\mathrm{vol}(X_G)^{-1} \sum_\chi \chi(f) \int F^G(x, T) \, dx$, and $\int F^G(x, T) \, dx = \mathrm{vol}(X_G) - e^{-T}$ by Example 3.3.9.

For the continuous part, apply Corollary 3.3.8 to $\phi = I(\mu, iy, f) \psi$ and sum over $\psi$. Since $I(\mu, iy, f)$ has finite rank, $\sum_\psi \langle A I(\mu, iy, f) \psi, \psi \rangle = \mathrm{tr}(A I(\mu, iy, f))$ for each bounded operator $A$. This gives the integrand
$$2T \, \mathrm{tr} \, I(\mu, iy, f) - \mathrm{tr}\big(M(iy)^{-1} M'(iy) I(\mu, iy, f)\big) + \frac{a_\mu(y) e^{2iyT} - b_\mu(y) e^{-2iyT}}{2iy}$$
for $y \ne 0$. The full integrand is integrable, by Theorem 3.5.2. The first term is integrable, by Lemma 3.5.1. The third term is integrable too. Near $y = 0$ its numerator vanishes at $y = 0$ and is smooth, so the quotient is bounded. For $|y| \ge 1$ it is bounded by $(|a_\mu(y)| + |b_\mu(y)|)/|y|$, and $|a_\mu(y)|, |b_\mu(y)| \le \|I(\mu, iy, f)\|_1$, the trace norm, because $M(\pm iy)$ is unitary; the trace norm decays rapidly in $y$ for the same reason as in Lemma 3.5.1. So the second term is integrable as well, and the integral may be split. $\square$

The term with $M(iy)^{-1} M'(iy)$ is the new spectral term of Arthur's formula. For unramified data it is a logarithmic derivative of $L(2s, \mu^2)/L(2s + 1, \mu^2)$, plus local terms at the places of $S$; see Proposition 3.6.3. Its integrability can also be seen directly from the bounds for logarithmic derivatives of Hecke $L$-functions on the line $\mathrm{Re}(s) = 1$.

### The oscillating term

**Lemma 3.5.4 (the limit of the oscillating term).** We have
$$\mathrm{Osc}(T) = -\frac{1}{4\pi} \sum_{\mu^2 = 1} \lim_{\epsilon \to 0} \int_{|y| > \epsilon} \frac{b_\mu(y) e^{-2iyT}}{iy} \, dy, \qquad \lim_{T \to \infty} \mathrm{Osc}(T) = \frac{1}{4} \sum_{\mu^2 = 1} \mathrm{tr}\big(M(0) I(\mu, 0, f)\big).$$

Lean: not stated yet

*Proof.* Let $\mu^2 = 1$. By Proposition 3.1.5, $M(-iy) I(\mu, -iy, f) = I(\mu, iy, f) M(-iy)$, since $\mu^{-1} = \mu$. Take traces and use $\mathrm{tr}(AB) = \mathrm{tr}(BA)$ for $B$ of finite rank. This gives $b_\mu(-y) = \mathrm{tr}(M(-iy) I(\mu, -iy, f)) = \mathrm{tr}(I(\mu, iy, f) M(-iy)) = a_\mu(y)$. Now split the integral in $\mathrm{Osc}(T)$ over $|y| > \epsilon$ into its two terms. In the term with $a_\mu$ replace $y$ by $-y$. It becomes the term with $b_\mu$, so the two halves are equal, and the first formula follows as $\epsilon \to 0$.

For the limit, let $b = b_\mu$. It is smooth, by Theorem 3.1.7, and $b(y)/y$ is integrable on $|y| \ge 1$. Write
$$\int_{|y| > \epsilon} \frac{b(y) e^{-2iyT}}{iy} \, dy = \int_{|y| \ge 1} \frac{b(y) e^{-2iyT}}{iy} \, dy + \int_{\epsilon < |y| < 1} \frac{(b(y) - b(0)) e^{-2iyT}}{iy} \, dy + b(0) \int_{\epsilon < |y| < 1} \frac{e^{-2iyT}}{iy} \, dy.$$
The first two integrals have integrable integrands, uniformly in $\epsilon$, and tend to $0$ as $T \to \infty$ by the lemma of Riemann and Lebesgue. In the third integral the cosine part is odd and cancels, and the sine part gives $-2 b(0) \int_\epsilon^1 \frac{\sin(2yT)}{y} \, dy$, which tends to $-2 b(0) \int_0^{2T} \frac{\sin u}{u} \, du$ as $\epsilon \to 0$, and then to $-\pi b(0)$ as $T \to \infty$. So $\mathrm{Osc}(T) \to -\frac{1}{4\pi} \sum_\mu (-\pi b_\mu(0)) = \frac14 \sum_\mu b_\mu(0)$. $\square$

### The linear terms

**Proposition 3.5.5 (the coefficient of $T$).** We have
$$\frac{1}{2\pi} \sum_{\mu \in \Omega} \int_\mathbb{R} \mathrm{tr} \, I(\mu, iy, f) \, dy = \sum_{\alpha \in F^\times} f_B(\alpha).$$
So the coefficient of $T$ in Proposition 3.5.3 equals the coefficient of $T$ in Theorem 3.4.7.

Lean: not stated yet

*Proof.* Let $\Phi(a) = \sum_{\alpha \in F^\times} f_B(\alpha a)$, a smooth function on $F^\times \backslash \mathbb{A}^\times$ with compact support. By Lemma 3.5.1 and unfolding,
$$\mathrm{tr} \, I(\mu, iy, f) = \int_{F^\times \backslash \mathbb{A}^\times} \Phi(a) \mu(a) |a|^{iy} \, d^\times a.$$
These are the Fourier coefficients of $\Phi$ with respect to the characters $\mu |\cdot|^{iy}$ of $F^\times \backslash \mathbb{A}^\times \cong (F^\times \backslash \mathbb{A}^1) \times \mathbb{R}_{>0}$. On the compact factor, of volume $1$, Fourier inversion is $h(1) = \sum_\mu \int h \mu$. On $\mathbb{R}_{>0}$ with the measure $dt/t$, Fourier inversion is $g(1) = \frac{1}{2\pi} \int_\mathbb{R} \int_0^\infty g(t) t^{iy} \frac{dt}{t} \, dy$, as one sees with $t = e^u$. Since $\Phi$ is smooth, the series and the integral converge absolutely, and they give $\Phi(1)$. $\square$

### The spectral side

**Theorem 3.5.6 (the spectral expansion).** Let $f \in C_c^\infty(G(\mathbb{A}))$ be $K$-finite on both sides. Then $\mathrm{Osc}(T) - e^{-T} \mathrm{vol}(X_G)^{-1} \sum_\chi \chi(f)$ does not depend on $T \ge T_f$, and
$$J(f) = \sum_\pi \mathrm{tr} \, \pi(f) + \sum_{\chi^2 = 1} \chi(f) - \frac{1}{4\pi} \sum_{\mu \in \Omega} \int_\mathbb{R} \mathrm{tr}\big(M(iy)^{-1} M'(iy) I(\mu, iy, f)\big) \, dy + \frac14 \sum_{\mu^2 = 1} \mathrm{tr}\big(M(0) I(\mu, 0, f)\big).$$

Lean: not stated yet

*Proof.* By Theorem 3.4.7 and Proposition 3.5.5, the difference of $J^T(f)$ and its expression in Proposition 3.5.3 without the term $\mathrm{Osc}(T) - e^{-T} \mathrm{vol}(X_G)^{-1} \sum_\chi \chi(f)$ is a constant $c$, independent of $T \ge T_f$: the terms in $T$ cancel. So $\mathrm{Osc}(T) - e^{-T} \mathrm{vol}(X_G)^{-1} \sum_\chi \chi(f) = c$ for all $T \ge T_f$. As $T \to \infty$ the left side tends to $\frac14 \sum_\mu \mathrm{tr}(M(0) I(\mu, 0, f))$, by Lemma 3.5.4. So $c$ is this number. Then $J^T(f)$ equals the right side of the theorem plus $T \sum_\alpha f_B(\alpha)$, for $T \ge T_f$. Since $J(f)$ is the value at $T = 0$ of the polynomial $J^T(f)$, the theorem follows. $\square$

The proof has a curious feature. We never estimate $\mathrm{Osc}(T)$ for finite $T$. We only know its limit, and the geometric side tells us that it is constant. Arthur's general argument has the same structure: the spectral side is shown to be asymptotic to a polynomial in $T$ (Arthur's notes, Theorem 15.1 and the discussion after Proposition 15.3), and the theorem that $J^T$ is a polynomial (Theorem 9.1) turns the asymptotic statement into an identity. For $GL_2$ one can also compute $\mathrm{Osc}(T)$ exactly, as in [JL70, Chapter 16] and Gelbart and Jacquet, Section 6, and the residual term $e^{-T}$ then cancels against a part of the oscillating integral.

A second feature is the value $M(0)$. Since $M(0)^2 = 1$ by Theorem 3.1.7, the operator $M(0)$ on $\mathcal{H}(\mu)$ with $\mu^2 = 1$ is a unitary involution, and it commutes with $I(\mu, 0)$. So $\frac14 \mathrm{tr}(M(0) I(\mu, 0, f))$ is $\frac14$ of the difference of the traces of $I(\mu, 0, f)$ on the two eigenspaces of $M(0)$. If $I(\mu, 0)$ is irreducible, $M(0)$ is a scalar $\pm 1$ by the lemma of Schur, and the term is $\pm \frac14 \mathrm{tr} \, I(\mu, 0, f)$. Over $\mathbb{Q}$ and for $\mu = 1$ we have $M(0) \phi^\circ = -\phi^\circ$. Indeed $\xi$ has simple poles at $0$ and $1$ with residues $-1$ and $1$, so $\xi(2s)/\xi(2s + 1) \to -1$ as $s \to 0$. In the notation of Example 3.1.8, the scattering function satisfies $\varphi(\frac12) = -1$.

**Remark 3.5.7 (the classical computation).** Selberg's own proof for $PSL_2(\mathbb{Z}) \backslash \mathbb{H}$, in his paper of 1956 and in Chapter 10 of Iwaniec's book, follows a different order. One subtracts from the automorphic kernel the part of its spectral expansion that comes from the Eisenstein series, and integrates the difference over the fundamental domain cut at a height $Y$. The parabolic conjugacy classes then give a term $g(0) \log Y$ plus a constant, and the integral of the Eisenstein part over the cut domain is computed by the relation of Maass and Selberg, which gives a term $\frac{1}{4\pi} \int h(r) \, 2 \log Y \, dr$, the logarithmic derivative of the scattering function, and an oscillating term. The terms in $\log Y$ cancel, and the oscillating term tends to $\frac14 h(0) \varphi(\frac12)$ by the same argument of Dirichlet as in Lemma 3.5.4. Arthur's truncation does the subtraction on the geometric side, class by class, and with $\log Y = T$ the two computations match term by term. The advantage of Arthur's form is that it does not need the spectral expansion of the kernel to define the truncated integral, and that it generalizes to groups of higher rank, where the fundamental domain has many cusps of different kinds.
