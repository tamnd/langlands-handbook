---
title: The trace formula and its simple form
nodes: []
sources: [JL70]
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## The trace formula and its simple form

We can now state the trace formula of Arthur for $PGL_2$. It is the equality of the geometric expansion of Theorem 3.4.7 and the spectral expansion of Theorem 3.5.6 at $T = 0$. After stating it we discuss the two new features: the terms on both sides that are not invariant under conjugation of $f$, and the normalization of the intertwining operators, which expresses the logarithmic derivative $M(s)^{-1} M'(s)$ through $L$-functions and local terms. Then we prove that for the test functions of Chapter 2, those with vanishing hyperbolic orbital integrals at two places, all the new terms vanish. This gives the simple trace formula of Theorem 2.3.8, which Chapter 2 only sketched, and so it completes the proof of the global Jacquet-Langlands correspondence of Chapter 2 for $K$-finite test functions.

### The trace formula

**Theorem 3.6.1 (the trace formula of Arthur for $PGL_2$).** Let $f \in C_c^\infty(G(\mathbb{A}))$ be $K$-finite on both sides. Then
$$\mathrm{vol}(X_G) f(1) + \sum_{\{\gamma\} \ \mathrm{ell}} \mathrm{vol}(G_\gamma(F) \backslash G_\gamma(\mathbb{A})) \, O_\gamma(f) + \frac12 \sum_{\alpha \in F^\times, \, \alpha \ne 1} J_\alpha(f) + I_0(f)$$
equals
$$\sum_\pi \mathrm{tr} \, \pi(f) + \sum_{\chi^2 = 1} \chi(f) - \frac{1}{4\pi} \sum_{\mu \in \Omega} \int_\mathbb{R} \mathrm{tr}\big(M(iy)^{-1} M'(iy) I(\mu, iy, f)\big) \, dy + \frac14 \sum_{\mu^2 = 1} \mathrm{tr}\big(M(0) I(\mu, 0, f)\big).$$
Here the elliptic sum runs over the regular elliptic conjugacy classes of $G(F)$ and has finitely many nonzero terms; $J_\alpha(f)$ is the weighted orbital integral of Definition 3.4.2, with only finitely many nonzero terms; $I_0(f)$ is the constant of Theorem 3.4.6; $\pi$ runs over the cuspidal automorphic representations of $G(\mathbb{A})$; $\chi$ runs over the characters of $F^\times \backslash \mathbb{A}^\times$ of order at most $2$, and $\chi(f) = \int f(g) \chi(\det g) \, dg$; and $\mu$ runs over the set $\Omega$ of Section 3.1. All sums and integrals converge absolutely.

Lean: not stated yet

*Proof.* Both sides are equal to $J(f) = J^0(f)$: the first by Theorem 3.4.7, the second by Theorem 3.5.6. $\square$

The proof uses four results that we cited: the continuation and functional equations of Eisenstein series (Theorem 3.1.7), the completeness part of the spectral decomposition (Theorem 3.2.6), the rapid decay of truncated Eisenstein series (Proposition 3.3.6), and the equality of $\int k^T$ and $\int \Lambda_2^T K$ with the convergence of the spectral expansion (Theorem 3.5.2). Everything else was proved here. Each side has four kinds of terms, and it is useful to see them in pairs. The identity term and the cuspidal terms are the analogues of the terms of Chapter 1 for a compact quotient. The elliptic terms are the remaining terms of the compact case. The weighted orbital integrals $J_\alpha(f)$ and the constant $I_0(f)$ come from the cusp, like the terms $-\frac{1}{4\pi} \int \mathrm{tr}(M^{-1} M' I)$ and $\frac14 \mathrm{tr}(M(0) I)$ on the other side. The residual terms $\chi(f)$ have no geometric partner: they are part of the discrete spectrum, but they are not cuspidal.

**Remark 3.6.2 (invariance and generality).** The linear form $J(f)$ is not invariant: in general $J(f^y) \ne J(f)$, where $f^y(x) = f(y x y^{-1})$. The terms $f(1)$, $O_\gamma(f)$, $\mathrm{tr} \, \pi(f)$ and $\chi(f)$ are invariant. The weighted orbital integral $J_\alpha(f)$ is not, because the weight $v$ depends on $K$ through $H$: the substitution $x \mapsto x y$ replaces $v(x)$ by $v(x y^{-1})$. The unipotent term $I_0(f)$ is not invariant either, because $\varphi$ is an average over $K$. On the spectral side, $M(s)^{-1} M'(s)$ is not an intertwining operator. Differentiating $M(s) I(\mu, s, y) = I(\mu^{-1}, -s, y) M(s)$ in $s$ brings in the derivative of $I(\mu, s, y)$ in $s$, which is multiplication by a function of $H(k y)$, and so depends on $K$. Arthur's notes, (10.6) and (14.7), give the formula $J(f^y) = \sum_Q J^{M_Q}(f_{Q, y})$ for the variance of $J$ in general. For $PGL_2$ it says that $J(f^y) - J(f)$ is a linear form on the function $a \mapsto f_{B, y}(a)$, the constant term of $f$ weighted by a function of $H(k y)$. Arthur's invariant trace formula replaces the non-invariant terms on both sides by invariant distributions, at the price of a more complicated definition (Arthur's notes, Sections 22 and 23). Two other limitations of our proof are not essential. We assumed that $f$ is $K$-finite on both sides, so that $I(\mu, s, f)$ has finite rank; Arthur's proof works for all $f \in C_c^\infty(G(\mathbb{A}))$, with $I(\mu, s, f)$ of trace class. And we worked with the group $PGL_2$; for $GL_2$ one fixes a central character, or one integrates over $G(F) \backslash G(\mathbb{A})^1$ as in Arthur's notes.

### Normalized intertwining operators

To evaluate the new spectral terms one needs to know $M(s)$ at the ramified places. The standard way is to normalize the local operators by scalar factors.

**Proposition 3.6.3 (normalization).** For each place $v$ and each unitary character $\mu_v$ of $F_v^\times$, there are operators $R_v(\mu_v, s)$ on the local induced space, meromorphic in $s$, with the following properties.
1. If $\mu \in \Omega$ and $\phi = \bigotimes_v \phi_v \in \mathcal{H}(\mu)$, then
$$M(s) \phi = m(\mu, s) \bigotimes_v R_v(\mu_v, s) \phi_v, \qquad m(\mu, s) = \frac{L(2s, \mu^2)}{L(1 + 2s, \mu^2) \, \varepsilon(2s, \mu^2)},$$
where $L(s, \mu^2)$ is the completed Hecke $L$-function, with its archimedean factors, and $\varepsilon(s, \mu^2)$ is its global epsilon factor.
2. $R_v(\mu_v, s) \phi_v^\circ = \phi_v^\circ$ if $\mu_v$ is unramified, $v$ is finite and $\phi_v^\circ$ is the spherical vector.
3. $R_v(\mu_v^{-1}, -s) R_v(\mu_v, s) = 1$, and $R_v(\mu_v, iy)$ is unitary and holomorphic for $y \in \mathbb{R}$.
4. If $\mu^2 = 1$, then $m(\mu, 0) = -1$, and $M(0)$ acts on $\mathcal{H}(\mu)$ as a scalar $\epsilon_\mu \in \{1, -1\}$.

Lean: not stated yet

Parts 1 to 3 are Theorem 21.4 of Arthur's notes and the discussion after it, for $G = PGL_2$; see also Langlands, *Euler products*, and Shahidi, *Eisenstein series and automorphic L-functions*, Chapter 4. The factor $m(\mu, s)$ is the product of the local factors $L(2s, \mu_v^2)/(L(1 + 2s, \mu_v^2) \varepsilon(2s, \mu_v^2, \psi_v))$, and Proposition 3.1.6 shows that at the unramified places this is the value of $M_v(s)$ on the spherical vector. For part 4, the functional equation $L(s, \mu^2) = \varepsilon(s, \mu^2) L(1 - s, \mu^{-2})$ gives $m(\mu, s) = L(1 - 2s, \mu^{2}) / L(1 + 2s, \mu^2)$ when $\mu^2 = 1$. Then $L(s, \mu^2)$ is the completed Dedekind zeta function, with a simple pole at $s = 1$, so $m(\mu, s) \to -1$ as $s \to 0$. The second claim of part 4 can be seen without normalization. By Theorem 3.1.7, $M(0)^2 = 1$, and $M(0)$ commutes with $I(\mu, 0)$. The representation $I(\mu, 0)$ is irreducible: each local factor $I(\mu_v, 0)$ is an irreducible unitary principal series of $PGL_2(F_v)$, because the reducible principal series of $PGL_2(F_v)$ are those induced from $\mu_v |\cdot|^{s}$ with $\mu_v^2 |\cdot|^{2s} = |\cdot|^{\pm 1}$, at a real place also the series with $\mu_v^2 |\cdot|^{2s} = \mathrm{sgn}^{p+1} |\cdot|^p$ for a nonzero integer $p$, and at a complex place the series with $\mu_v^2 |\cdot|^{2s}(z) = z^p \bar z^q$ for integers $p$ and $q$ with $pq > 0$. For a unitary $\mu_v$ and $s = 0$ none of these conditions holds. By the lemma of Schur, $M(0)$ is a scalar, and its square is $1$. Over $\mathbb{Q}$ with $\mu = 1$ we computed $\epsilon_1 = -1$ in Section 3.5.

By part 1, for $\phi$ in a $K$-type and $s$ on the unitary axis,
$$M(s)^{-1} M'(s) = \frac{m'(\mu, s)}{m(\mu, s)} + \sum_{v \in S} R_v(\mu_v, s)^{-1} R_v'(\mu_v, s),$$
where $S$ is a finite set of places, depending on the $K$-type, outside of which $R_v(\mu_v, s)$ is the identity on the relevant vectors. The first term is
$$\frac{m'(\mu, s)}{m(\mu, s)} = 2 \frac{L'}{L}(2s, \mu^2) - 2 \frac{L'}{L}(1 + 2s, \mu^2) - 2 \frac{\varepsilon'}{\varepsilon}(2s, \mu^2),$$
and the last term is a constant, the logarithm of the conductor of $\mu^2$ times the discriminant of $F$, up to sign. So the global part of $-\frac{1}{4\pi} \int \mathrm{tr}(M^{-1} M' I)$ is an integral of logarithmic derivatives of Hecke $L$-functions on the line $\mathrm{Re}(s) = 1$, against $\mathrm{tr} \, I(\mu, iy, f)$. This is the shape in which the term appears in all applications.

### Test functions with vanishing hyperbolic orbital integrals

We now return to the test functions of Chapter 2. For a place $v$ and $f_v \in C_c^\infty(G(F_v))$, define the local functions $f_{v, B}(a) = |a|_v^{1/2} \int_{K_v} \int_{N(F_v)} f_v(k^{-1} m(a) n k) \, dn \, dk$ and $\varphi_v(u) = \int_{K_v} f_v(k^{-1} n(u) k) \, dk$, as in Section 3.4.

**Lemma 3.6.4 (the local consequences).** Let $f_v \in C_c^\infty(G(F_v))$ be $K_v$-finite and have vanishing hyperbolic orbital integrals, in the sense of Definition 2.3.1. Then:
1. $f_{v, B}(a) = 0$ for all $a \in F_v^\times$, including $a = 1$.
2. $\mathrm{tr} \, I_v(\mu_v, s, f_v) = 0$ for every character $\mu_v$ of $F_v^\times$ and every $s \in \mathbb{C}$.
3. $\hat \varphi_v(0) = 0$, and the local zeta integral $Z_v(\varphi_v, s) = \int_{F_v^\times} \varphi_v(a) |a|_v^s \, d^\times a$ vanishes at $s = 1$.

Lean: not stated yet

*Proof.* For $a \ne 1$ the computation of part 2 of Proposition 3.4.5, done at the place $v$, gives $O_{m(a)}(f_v) = |1 - a^{-1}|_v^{-1} |a|_v^{-1/2} f_{v, B}(a)$. So $f_{v, B}(a) = 0$ for $a \ne 1$, and by continuity also for $a = 1$. Part 2 is the local form of Lemma 3.5.1, $\mathrm{tr} \, I_v(\mu_v, s, f_v) = \int_{F_v^\times} \mu_v(a) |a|_v^s f_{v, B}(a) \, d^\times a$, with the same proof. For part 3, $\hat \varphi_v(0) = \int_{F_v} \varphi_v(u) \, du = f_{v, B}(1) = 0$. The zeta integral converges for $\mathrm{Re}(s) > 0$, and at $s = 1$ it equals $c_v \int_{F_v} \varphi_v(u) \, du = 0$, where $c_v$ is the constant with $d^\times a = c_v \, da / |a|_v$. $\square$

Part 2 is Exercise 6 of Chapter 2. The vanishing of $f_{v, B}(1)$ is the reason why the unipotent term disappears. In the sketch of Theorem 2.3.8 this was phrased as the vanishing of the unipotent orbital integral, which is $\hat \varphi_v(0)$ up to a constant.

**Lemma 3.6.5 (the new terms vanish).** Let $f = \bigotimes_v f_v$ be $K$-finite, and suppose that $f_{v_1}$ and $f_{v_2}$ have vanishing hyperbolic orbital integrals for two distinct places $v_1$ and $v_2$. Then:
1. $J_\alpha(f) = 0$ for every $\alpha \in F^\times$ with $\alpha \ne 1$.
2. $I_0(f) = 0$.
3. $\mathrm{tr}(M(iy)^{-1} M'(iy) I(\mu, iy, f)) = 0$ for all $\mu$ and $y$, and $\mathrm{tr}(M(0) I(\mu, 0, f)) = 0$ for $\mu^2 = 1$.
4. $\sum_{\alpha \in F^\times} f_B(\alpha) = 0$, so $J^T(f) = J(f)$ for all $T$.

Lean: not stated yet

*Proof.* For part 1 use the splitting formula of Proposition 3.4.5, part 4. Each term $J_\alpha(f_v) \prod_{w \ne v} O_\alpha(f_w)$ contains the factor $O_\alpha(f_{v_1})$ or $O_\alpha(f_{v_2})$, because $v$ can not be both $v_1$ and $v_2$, and these factors vanish. For part 2 we have $\varphi = \bigotimes_v \varphi_v$, and $\varphi_v$ is the characteristic function of $\mathcal{O}_v$ for almost all $v$. Let $S$ be a finite set of places, containing $v_1$, $v_2$ and the infinite places, outside of which this holds and $F_v$ is unramified over $\mathbb{Q}_p$. Then
$$Z(\varphi, s) = \kappa^{-1} \zeta_F^S(s) \prod_{v \in S} Z_v(\varphi_v, s),$$
where $\zeta_F^S$ is the partial Dedekind zeta function, with a simple pole at $s = 1$. The local factors are holomorphic near $s = 1$, and the factors at $v_1$ and $v_2$ vanish at $s = 1$ by Lemma 3.6.4. So $Z(\varphi, s)$ has a zero at $s = 1$. Also $\hat \varphi(0) = \prod_v \hat \varphi_v(0) = 0$. Hence $I_0(f) = Z(\varphi, 1) = 0$. For part 3, $\mathrm{tr} \, I(\mu, s, f) = \prod_v \mathrm{tr} \, I_v(\mu_v, s, f_v)$, and this vanishes by part 2 of Lemma 3.6.4. By Proposition 3.6.3, $\mathrm{tr}(M(0) I(\mu, 0, f)) = \epsilon_\mu \mathrm{tr} \, I(\mu, 0, f) = 0$. In the formula for $M^{-1} M'$ after Proposition 3.6.3, the scalar term gives $\frac{m'}{m}(\mu, iy) \, \mathrm{tr} \, I(\mu, iy, f) = 0$. The term at a place $v$ gives
$$\mathrm{tr}\big(R_v^{-1} R_v'(\mu_v, iy) I_v(\mu_v, iy, f_v)\big) \prod_{w \ne v} \mathrm{tr} \, I_w(\mu_w, iy, f_w),$$
and the product contains the factor at $v_1$ or at $v_2$, which vanishes. Part 4 follows from Proposition 3.5.5, since the left side there is $0$, or directly, since $f_B = \prod_v f_{v, B}$. $\square$

The two places are needed in parts 1, 2 and 3 for the same reason: each new term is a sum of products in which one local factor is replaced by a derivative or a weighted integral. With a single place $v_1$, the term in which the place $v_1$ carries the derivative survives. In part 2 this is visible directly: with one place, $Z(\varphi, s)$ has a simple zero at $s = 1$ cancelling the simple pole of $\zeta_F^S$, and $I_0(f)$ is the product of the residue of $\kappa^{-1} \zeta_F^S$, the derivative $Z_{v_1}'(\varphi_{v_1}, 1)$ and the values of the other local factors. This is in general not zero.

**Theorem 3.6.6 (the simple trace formula).** Let $f = \bigotimes_v f_v$ be $K$-finite on both sides, and suppose that $f_{v_1}$ and $f_{v_2}$ have vanishing hyperbolic orbital integrals for two distinct places $v_1$ and $v_2$. Then
$$\mathrm{vol}(X_G) f(1) + \sum_{\{\gamma\} \ \mathrm{ell}} \mathrm{vol}(G_\gamma(F) \backslash G_\gamma(\mathbb{A})) \, O_\gamma(f) = \sum_\pi \mathrm{tr} \, \pi(f) + \sum_{\chi^2 = 1} \chi(f).$$
This is Theorem 2.3.8 for $K$-finite $f$.

Lean: not stated yet

*Proof.* Insert Lemma 3.6.5 in Theorem 3.6.1. $\square$

In the comparison of Section 2.5 the test functions are bi-invariant under open compact subgroups at the finite places. At the infinite places one may take them $K_v$-finite: the argument there uses the linear independence of characters, and a character of an admissible representation is determined by its values on $K_v$-finite functions. We have not checked every step of Section 2.5 against this restriction. With this proviso the proof of the global Jacquet-Langlands correspondence in Chapter 2 is now complete, given the results on Eisenstein series that we cited. For general $f$ the theorem follows from Arthur's version of Theorem 3.6.1 for all $f \in C_c^\infty(G(\mathbb{A}))$.

**Remark 3.6.7 (the comparison of the sketch of Chapter 2).** The sketch of Theorem 2.3.8 described the weight of the weighted orbital integrals through the Iwasawa decomposition. With the notation of this chapter the weight is $v(x) = -H(x) - H(w x)$ of Definition 3.4.2, which is invariant under $T(\mathbb{A})$ on the left, as it must be for the integral over $T(\mathbb{A}) \backslash G(\mathbb{A})$ to make sense. The structure of the argument is the one described there: the splitting formula for $J_\alpha$, the vanishing of traces on induced representations for the continuous terms, and the vanishing of the unipotent constant term for the unipotent term. The one difference is that $I_0(f)$ vanishes through the double zero of $Z(\varphi, s)$ at $s = 1$, so it also needs two places.
