---
title: Local base change
nodes: []
sources: [AC89, BH06, HT01, Hen00]
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## Local base change

In this section $F$ is a nonarchimedean local field of characteristic $0$ and $E/F$ is a cyclic extension of prime degree $\ell$, with $\mathrm{Gal}(E/F) = \langle \sigma \rangle$, or the split algebra $E = F^\ell$ with the cyclic shift. We write $G = GL_2$, $B$ for the upper triangular Borel subgroup, $T$ for the diagonal torus and $N$ for the upper triangular unipotent subgroup. Let $\omega = \omega_{E/F}$ be a character of $F^\times$ of order $\ell$ with kernel $N_{E/F}(E^\times)$, as in Proposition 6.1.8. The characters of $F^\times$ trivial on $N_{E/F}(E^\times)$ are the powers $\omega^i$, $0 \le i < \ell$.

The comparison of Theorem 6.3.10 is a sum of identities between a twisted trace $\mathrm{tr} \, \Pi(\phi) I_\sigma$ on $G(\mathbb{A}_E)$ and a trace $\mathrm{tr} \, \pi(f)$ on $G(\mathbb{A}_F)$. Local base change is the local form of these identities. We define it by a character identity, we compute it for the principal series, and we describe it on the Galois side, where it is restriction from $W_F$ to $W_E$.

### Twisted traces

Let $(\Pi, V)$ be an irreducible admissible representation of $G(E)$. Put $\Pi^\sigma = \Pi \circ \sigma$, so that $\Pi^\sigma(g) = \Pi(\sigma(g))$. We say that $\Pi$ is *$\sigma$-stable* if $\Pi^\sigma \cong \Pi$.

**Definition 6.4.1 (intertwining operators).** Let $\Pi$ be $\sigma$-stable. An *intertwining operator* for $\Pi$ and $\sigma$ is a linear isomorphism $I_\sigma : V \to V$ with
$$I_\sigma \, \Pi(g) = \Pi(\sigma(g)) \, I_\sigma \quad \text{for all } g \in G(E).$$
For $\phi \in C_c^\infty(G(E))$ the *twisted trace* of $\Pi$ at $\phi$ is $\mathrm{tr} \, \Pi(\phi) I_\sigma$, where $\Pi(\phi) = \int_{G(E)} \phi(g) \Pi(g) \, dg$.

The operator $\Pi(\phi)$ has finite rank, since $\phi$ is bi-invariant under an open compact subgroup $U$ and $\Pi(\phi)$ maps $V$ into the finite dimensional space $V^U$. So the twisted trace is defined. The relation of Definition 6.4.1 is the local form of the relation $R(g) I_\sigma = I_\sigma R(\sigma^{-1}(g))$ of Section 6.3. By Schur's lemma, $I_\sigma$ is unique up to a scalar. The operator $I_\sigma^\ell$ commutes with $\Pi$, so it is a scalar, and we can scale $I_\sigma$ so that $I_\sigma^\ell = 1$. This leaves the choice of an $\ell$-th root of unity, and the twisted trace changes by this root of unity. We remove the choice with Whittaker models.

Fix a nontrivial character $\psi$ of $F$ and put $\psi_E = \psi \circ \mathrm{Tr}_{E/F}$. Then $\psi_E \circ \sigma = \psi_E$. Recall that every irreducible admissible representation of $G(E)$ of infinite dimension has a unique Whittaker model $\mathcal{W}(\Pi, \psi_E)$, the space of functions $W_v(g) = \lambda(\Pi(g) v)$ for a nonzero functional $\lambda$ with $\lambda(\Pi(n) v) = \psi_E(n) \lambda(v)$, where we identify $N(E)$ with $E$.

**Lemma 6.4.2 (the Whittaker normalization).** Let $\Pi$ be a $\sigma$-stable irreducible admissible representation of $G(E)$ of infinite dimension. Then $W \mapsto W \circ \sigma^{-1}$ maps $\mathcal{W}(\Pi, \psi_E)$ onto itself. The operator $I_\sigma W = W \circ \sigma^{-1}$ on $\mathcal{W}(\Pi, \psi_E)$ is an intertwining operator for $\Pi$ and $\sigma$, and $I_\sigma^\ell = 1$.

Lean: not stated yet

*Proof.* Let $\lambda$ be the Whittaker functional of $\Pi$. Consider the representation $\Pi^{\sigma^{-1}} = \Pi \circ \sigma^{-1}$ on $V$. For $n \in N(E)$ we have $\lambda(\Pi(\sigma^{-1}(n)) v) = \psi_E(\sigma^{-1}(n)) \lambda(v) = \psi_E(n) \lambda(v)$, so $\lambda$ is a Whittaker functional for $\Pi^{\sigma^{-1}}$ with respect to $\psi_E$. Its Whittaker functions are $g \mapsto \lambda(\Pi(\sigma^{-1}(g)) v) = W_v(\sigma^{-1}(g))$. So $\{W \circ \sigma^{-1}\} = \mathcal{W}(\Pi^{\sigma^{-1}}, \psi_E)$. Since $\Pi^{\sigma^{-1}} \cong \Pi$, the uniqueness of the Whittaker model gives $\mathcal{W}(\Pi^{\sigma^{-1}}, \psi_E) = \mathcal{W}(\Pi, \psi_E)$. Let $\rho$ denote right translation. Then $(\rho(g) W) \circ \sigma^{-1}(x) = W(\sigma^{-1}(x) g) = (W \circ \sigma^{-1})(x \sigma(g))$, that is, $I_\sigma \rho(g) = \rho(\sigma(g)) I_\sigma$. Finally $I_\sigma^\ell W = W \circ \sigma^{-\ell} = W$. $\square$

The infinite dimensional irreducible representations of $G(E)$ are the generic ones, and the others are the characters $\chi \circ \det$. A character $\chi \circ \det$ is $\sigma$-stable if and only if $\chi \circ \sigma = \chi$, and then it acts on a line, where we take $I_\sigma = 1$.

From now on, for a $\sigma$-stable irreducible $\Pi$, $I_\sigma$ denotes the operator of Lemma 6.4.2 if $\Pi$ is infinite dimensional and the identity if $\Pi$ is one-dimensional. The operator of Lemma 6.4.2 does not depend on $\psi$: another nontrivial character of $F$ is $\psi_a(x) = \psi(ax)$ with $a \in F^\times$, and $\mathcal{W}(\Pi, \psi_{a, E})$ is the image of $\mathcal{W}(\Pi, \psi_E)$ under $W \mapsto W(\mathrm{diag}(a, 1) \, \cdot)$, which commutes with $W \mapsto W \circ \sigma^{-1}$ because $\mathrm{diag}(a, 1) \in G(F)$ is fixed by $\sigma$. At a split place, $E = F^\ell$ and $\Pi = \pi_0 \otimes \cdots \otimes \pi_0$, the operator is the cyclic shift of Lemma 6.3.4.

**Remark 6.4.3 (twisted characters).** Clozel proved that the twisted trace is given by a locally integrable function (*Characters of non-connected, reductive p-adic groups*, Canadian Journal of Mathematics 39, 1987): there is a function $\Theta^\sigma_\Pi$ on $G(E)$, locally constant on the set of $\sigma$-regular elements, with $\Theta^\sigma_\Pi(x^{-1} \delta \sigma(x)) = \Theta^\sigma_\Pi(\delta)$ and
$$\mathrm{tr} \, \Pi(\phi) I_\sigma = \int_{G(E)} \phi(g) \Theta^\sigma_\Pi(g) \, dg.$$
For $GL_2$ Langlands proved this directly. The twisted Weyl integration formula [AC89, Chapter 1] writes the integral as a sum over the tori $T$ of $G(F)$ of integrals of $|D(N\delta)|_F \, \Theta^\sigma_\Pi(\delta) \, TO_\delta(\phi)$, where $\delta$ runs over the $\sigma$-conjugacy classes with norm in $T$. With the ordinary Weyl integration formula of Proposition 2.4.3 on $G(F)$, it shows that the identity of Definition 6.4.4 below is equivalent to the character identity $\Theta^\sigma_\Pi(\delta) = \Theta_\pi(\mathcal{N}\delta)$ for every $\delta$ whose norm is regular semisimple. This is the form in which Langlands states the definition. We use the trace form, since this is what the trace formula gives, and we do not need the twisted characters below.

### The definition

**Definition 6.4.4 (local base change).** Let $\pi$ be an irreducible admissible representation of $G(F)$, and let $\Pi$ be a $\sigma$-stable irreducible admissible representation of $G(E)$, with $I_\sigma$ normalized as above. Fix Haar measures on $G(E)$ and $G(F)$. We say that $\Pi$ is a *base change lift* of $\pi$, and we write $\Pi = \mathrm{BC}(\pi)$, if
$$\mathrm{tr} \, \Pi(\phi) I_\sigma = \mathrm{tr} \, \pi(f)$$
for all matching functions $\phi \in C_c^\infty(G(E))$ and $f \in C_c^\infty(G(F))$ in the sense of Definition 6.2.2.

The condition does not depend on the measures. If the measure on $G(E)$ is multiplied by $c$, then $TO_\delta(\phi)$ and $\mathrm{tr} \, \Pi(\phi) I_\sigma$ are both multiplied by $c$, and the matching $f$ is replaced by $cf$; the same holds on $G(F)$.

Two formal properties follow at once from the definition.

**Lemma 6.4.5 (twists and central characters).** Let $\Pi = \mathrm{BC}(\pi)$, and let $\chi$ be a character of $F^\times$.
1. $\Pi \otimes (\chi \circ N_{E/F} \circ \det) = \mathrm{BC}(\pi \otimes (\chi \circ \det))$.
2. If $\mathrm{tr} \, \pi(f) \ne 0$ for some transfer $f$, then the central characters satisfy $\omega_\Pi = \omega_\pi \circ N_{E/F}$.

Lean: not stated yet

*Proof.* For $\delta \in G(E)$ we have $\det(N\delta) = \det(\delta \sigma(\delta) \cdots \sigma^{\ell-1}(\delta)) = N_{E/F}(\det \delta)$, and for $x \in G(E)$, $\det(x^{-1} \delta \sigma(x)) = \det \delta \cdot \sigma(\det x) / \det x$, where $N_{E/F}(\sigma(y)/y) = 1$. Put $\eta = \chi \circ N_{E/F} \circ \det$ on $G(E)$ and $\eta_F = \chi \circ \det$ on $G(F)$. Then $\eta$ is constant on each $\sigma$-conjugacy class, with the value $\eta_F(\gamma)$ on the classes with norm $\gamma$. So if $\phi$ and $f$ match, then $\phi \eta$ and $f \eta_F$ match. The operator $I_\sigma$ of $\Pi$ is also an intertwining operator for $\Pi \otimes \eta$, since $\eta \circ \sigma = \eta$, and it is the Whittaker normalized one: the Whittaker model of $\Pi \otimes \eta$ is $\{W \eta\}$ and $(W \eta) \circ \sigma^{-1} = (W \circ \sigma^{-1}) \eta$. Now $\mathrm{tr} \, (\Pi \otimes \eta)(\phi) I_\sigma = \mathrm{tr} \, \Pi(\phi \eta) I_\sigma = \mathrm{tr} \, \pi(f \eta_F) = \mathrm{tr} \, (\pi \otimes \eta_F)(f)$ for each matching pair $(\phi, f)$, and every matching pair for $\Pi \otimes \eta$ is of the form $(\phi\eta, f\eta_F)$. This is part 1.

For part 2, let $z \in E^\times$, viewed as a central element of $G(E)$, and put $\phi_z(g) = \phi(z^{-1} g)$ and $f_z(g) = f(N_{E/F}(z)^{-1} g)$. Then $TO_\delta(\phi_z) = TO_{z^{-1}\delta}(\phi)$ and $N(z^{-1}\delta) = N_{E/F}(z)^{-1} N\delta$, so $O_\gamma(f_z) = O_{N(z)^{-1}\gamma}(f)$ is the matching orbital integral, and $\gamma$ is a norm if and only if $N(z)^{-1}\gamma$ is a norm. Hence $\phi_z$ and $f_z$ match when $\phi$ and $f$ match. Since $\Pi(\phi_z) = \omega_\Pi(z) \Pi(\phi)$ and $\pi(f_z) = \omega_\pi(N(z)) \pi(f)$, the identity for $(\phi_z, f_z)$ gives $\omega_\Pi(z) \, \mathrm{tr} \, \pi(f) = \omega_\pi(N(z)) \, \mathrm{tr} \, \pi(f)$. $\square$

**Lemma 6.4.6 (the split case).** Let $E = F^\ell$, and let $\pi$ be an irreducible admissible representation of $G(F)$. Then $\pi \otimes \cdots \otimes \pi$ is a base change lift of $\pi$.

Lean: not stated yet

*Proof.* By Lemma 6.2.3 the function $\phi_1 \otimes \cdots \otimes \phi_\ell$ matches $\phi_1 * \cdots * \phi_\ell$. By the local part of Lemma 6.3.4, $\mathrm{tr} \, (\pi \otimes \cdots \otimes \pi)(\phi_1 \otimes \cdots \otimes \phi_\ell) I_\sigma = \mathrm{tr} \, \pi(\phi_1 * \cdots * \phi_\ell)$; that computation used only the cyclic shift, which is the operator of Lemma 6.4.2 for $\Pi = \pi \otimes \cdots \otimes \pi$ (and the identity if $\pi$ is a character). If $\phi$ is a finite sum of such tensors and $f$ matches $\phi$, then $f - \sum \phi_1 * \cdots * \phi_\ell$ has vanishing regular semisimple orbital integrals, so its trace in every irreducible representation is $0$, by the Weyl integration formula and the local integrability of characters. Every $\phi \in C_c^\infty(G(F)^\ell)$ is a finite sum of tensors. $\square$

### The principal series

For characters $\mu_1, \mu_2$ of $F^\times$ let $I(\mu_1, \mu_2)$ be the normalized induced representation of $G(F)$ on the functions $h$ with $h(b g) = \mu_1(a) \mu_2(d) |a/d|_F^{1/2} h(g)$ for $b = \left(\begin{smallmatrix} a & * \\ 0 & d \end{smallmatrix}\right)$. It is irreducible unless $\mu_1 \mu_2^{-1} = |\cdot|_F^{\pm 1}$. Define $I(\theta_1, \theta_2)$ on $G(E)$ in the same way, for characters $\theta_i$ of $E^\times$ and with $|\cdot|_E$. We first record the classical formula for the trace, which in the case of $PGL_2$ is the computation in the proof of Lemma 2.3.3. Write $\gamma = \mathrm{diag}(a, b)$ and $D(\gamma) = (1 - b/a)(1 - a/b)$, and fix Haar measures $dt$ on $T(F)$, $dn$ on $N(F) \cong F$ and $dk$ on $K_F = GL_2(\mathcal{O}_F)$, such that $dg = dt \, dn \, dk$ for $g = tnk$. Orbital integrals at $\gamma \in T(F)$ are taken with the quotient measure on $T(F) \backslash G(F)$.

**Lemma 6.4.7 (the trace of a principal series).** For $f \in C_c^\infty(G(F))$,
$$\mathrm{tr} \, I(\mu_1, \mu_2)(f) = \int_{T(F)} \mu_1(a) \mu_2(b) \, |D(\gamma)|_F^{1/2} \, O_\gamma(f) \, d\gamma, \qquad \gamma = \mathrm{diag}(a, b).$$

Lean: not stated yet

*Proof.* Restriction to $K_F$ identifies the space of $I(\mu)$ with functions on $K_F$, by the Iwasawa decomposition. For $h$ in the space, $(I(\mu)(f) h)(x) = \int f(g) h(xg) \, dg = \int f(x^{-1} y) h(y) \, dy$. Write $y = t n k$, so that $h(y) = \mu(t) \delta^{1/2}(t) h(k)$, where $\mu(t) = \mu_1(a)\mu_2(b)$ and $\delta(t) = |a/b|_F$. So $I(\mu)(f)$ is the integral operator on $K_F$ with the kernel $\int_{T(F)} \int_{N(F)} f(x^{-1} t n k) \mu(t) \delta^{1/2}(t) \, dn \, dt$. Its trace is the integral of the kernel on the diagonal:
$$\mathrm{tr} \, I(\mu)(f) = \int_{T(F)} \mu(t) \delta^{1/2}(t) \int_{K_F} \int_{N(F)} f(k^{-1} t n k) \, dn \, dk \, dt.$$
For regular $t = \mathrm{diag}(a, b)$, the computation in the proof of Lemma 2.3.3 gives $\int_{K_F} \int_{N(F)} f(k^{-1} t n k) \, dn \, dk = |1 - b/a|_F \, O_t(f)$. Finally $\delta^{1/2}(t) |1 - b/a|_F = |a/b|_F^{1/2} |1 - b/a|_F = |D(t)|_F^{1/2}$, since $|D(t)|_F = |1 - b/a|_F^2 \, |b/a|_F^{-1}$. The singular set $a = b$ has measure $0$. $\square$

Now we compute the twisted analogue. Let $\theta_1, \theta_2$ be characters of $E^\times$ with $\theta_i \circ \sigma = \theta_i$. By Hilbert 90 the kernel of $N_{E/F}$ on $E^\times$ is $\{\sigma(y)/y\}$, so $\theta_i$ is trivial on it and factors through $N_{E/F}(E^\times)$, which has index $\ell$ in $F^\times$. So $\theta_i = \mu_i \circ N_{E/F}$ for a character $\mu_i$ of $F^\times$, and $\mu_i$ is unique up to multiplication by a power of $\omega$. The representation $\Pi = I(\theta_1, \theta_2)$ is $\sigma$-stable: the operator
$$(I_\sigma h)(g) = h(\sigma^{-1}(g))$$
preserves the space of $\Pi$, since $\theta_i$ and $|\cdot|_E$ are $\sigma$-invariant, and it satisfies $I_\sigma \Pi(g) = \Pi(\sigma(g)) I_\sigma$ and $I_\sigma^\ell = 1$.

We need a remark on measures. Let $T(E)^1$ be the kernel of the norm $N : T(E) \to T(F)$, $N(t) = t \sigma(t) \cdots \sigma^{\ell-1}(t)$. By Hilbert 90 the map $s \mapsto s^{-1}\sigma(s)$ induces an isomorphism $T(F) \backslash T(E) \to T(E)^1$. Fix Haar measures $dt_E$ on $T(E)$ and $dt_F$ on $T(F)$. Transport the quotient measure $dt_E/dt_F$ to $T(E)^1$, and call it $du$. Restrict $dt_F$ to the open subgroup $N(T(E))$ of $T(F)$.

**Lemma 6.4.8 (measures and the norm).** For $h \in C_c(T(E))$,
$$\int_{T(E)} h(t) \, dt_E = \int_{N(T(E))} \int_{T(E)^1} h(t_\gamma u) \, du \, dt_F(\gamma),$$
where $t_\gamma \in T(E)$ is any element with $N(t_\gamma) = \gamma$.

Lean: not stated yet

*Proof.* Since $T = GL_1 \times GL_1$, it suffices to treat $E^\times$ and $F^\times$. Both sides are Haar measures on $E^\times$: the right side integrates over the closed subgroup $E^1 = \ker N$ and then over the quotient $E^\times / E^1 \cong N(E^\times)$. So it suffices to compare them on $\mathcal{O}_E^\times$. Let $e$ be the ramification index of $E/F$. By local class field theory, $\mathcal{O}_F^\times / N(\mathcal{O}_E^\times)$ is isomorphic to the inertia subgroup of $\mathrm{Gal}(E/F)$, so it has order $e$. The fibre of $N$ over a point of $N(\mathcal{O}_E^\times)$ is a coset of $E^1 \subset \mathcal{O}_E^\times$. So the right side for $h = 1_{\mathcal{O}_E^\times}$ is $\mathrm{vol}(E^1) \, \mathrm{vol}_F(\mathcal{O}_F^\times)/e$. Now $\mathrm{vol}(E^1)$ is the volume of $F^\times \backslash E^\times$. The subgroup $F^\times \mathcal{O}_E^\times$ has index $e$ in $E^\times$, since $v_E(F^\times) = e \mathbb{Z}$, and the quotient measure gives $F^\times \backslash F^\times \mathcal{O}_E^\times = \mathcal{O}_F^\times \backslash \mathcal{O}_E^\times$ the volume $\mathrm{vol}_E(\mathcal{O}_E^\times)/\mathrm{vol}_F(\mathcal{O}_F^\times)$. So $\mathrm{vol}(E^1) = e \, \mathrm{vol}_E(\mathcal{O}_E^\times)/\mathrm{vol}_F(\mathcal{O}_F^\times)$, and the right side is $\mathrm{vol}_E(\mathcal{O}_E^\times)$. $\square$

**Proposition 6.4.9 (base change for the principal series).** Let $\mu_1, \mu_2$ be characters of $F^\times$ and $\theta_i = \mu_i \circ N_{E/F}$. Let $\phi \in C_c^\infty(G(E))$ and $f \in C_c^\infty(G(F))$ match. With $I_\sigma h = h \circ \sigma^{-1}$ on $I(\theta_1, \theta_2)$,
$$\mathrm{tr} \, I(\theta_1, \theta_2)(\phi) I_\sigma = \mathrm{tr} \, I(\mu_1, \mu_2)(f).$$
In particular the right side does not change if $\mu_1$ and $\mu_2$ are replaced by $\mu_1 \omega^i$ and $\mu_2 \omega^j$.

Lean: not stated yet

*Proof.* Choose Haar measures $dt_E$, $dn$, $dk$ on $T(E)$, $N(E)$, $K_E$ with $dg = dt_E \, dn \, dk$ for $g = tnk$, and use $dt_F$ on $T(F)$, as in Lemma 6.4.7 and Lemma 6.4.8. Write $\Pi = I(\theta_1, \theta_2)$, $\theta(t) = \theta_1(a)\theta_2(b)$ for $t = \mathrm{diag}(a, b)$, and $\delta_E(t) = |a/b|_E$.

First, the twisted trace. For $h$ in the space of $\Pi$,
$$(\Pi(\phi) I_\sigma h)(x) = \int_{G(E)} \phi(g) h(\sigma^{-1}(x) \sigma^{-1}(g)) \, dg = \int_{G(E)} \phi(x^{-1} \sigma(y)) h(y) \, dy,$$
with $y = \sigma^{-1}(x) \sigma^{-1}(g)$; here $\sigma$ preserves the Haar measure, since it has finite order. As in Lemma 6.4.7, the trace is
$$\int_{T(E)} \theta(t) \delta_E^{1/2}(t) \int_{K_E} \int_{N(E)} \phi(k^{-1} \sigma(t) \sigma(n) \sigma(k)) \, dn \, dk \, dt_E = \int_{T(E)} \theta(t) \, \Phi(t) \, dt_E,$$
where we replaced $t$ and $n$ by $\sigma^{-1}(t)$ and $\sigma^{-1}(n)$, used $\theta \circ \sigma = \theta$ and $\delta_E \circ \sigma = \delta_E$, and put $\Phi(t) = \delta_E^{1/2}(t) \int_{K_E} \int_{N(E)} \phi(k^{-1} t n \sigma(k)) \, dn \, dk$.

Second, the twisted orbital integral at $t \in T(E)$ with regular norm $\gamma = Nt = \mathrm{diag}(a', b')$. Put $x = b'/a' \ne 1$. By Proposition 6.1.7 the twisted centralizer of $t$ is $T(F)$. Write $g = s n k$ with $s \in T(E)$, so that $T(F) \backslash G(E)$ is $T(F) \backslash T(E) \times N(E) \times K_E$ with the measure $(dt_E/dt_F) \, dn \, dk$. Then
$$g^{-1} t \sigma(g) = k^{-1} n^{-1} t' \sigma(n) \sigma(k), \qquad t' = t \, s^{-1}\sigma(s),$$
since $T(E)$ is commutative. For $n = \left(\begin{smallmatrix} 1 & u \\ 0 & 1 \end{smallmatrix}\right)$ and $t' = \mathrm{diag}(a, b)$, a direct computation gives $n^{-1} t' \sigma(n) = t' \left(\begin{smallmatrix} 1 & L(u) \\ 0 & 1 \end{smallmatrix}\right)$ with $L(u) = \sigma(u) - c u$ and $c = b/a$. The map $L$ is $F$-linear on $E$. Over an algebraic closure of $F$, $E$ becomes $\bar F^\ell$, $\sigma$ becomes a cyclic shift and $c$ becomes the diagonal matrix of the conjugates $c_1, \ldots, c_\ell$ of $c$. Then $L = -C(1 - C^{-1}P)$ with $P$ the shift and $C = \mathrm{diag}(c_i)$, and $C^{-1}P$ is a weighted cyclic shift whose $\ell$-th power is the scalar $N_{E/F}(c)^{-1}$. Its eigenvalues are the $\ell$-th roots of $N_{E/F}(c)^{-1}$, so $\det(1 - C^{-1}P) = 1 - N_{E/F}(c)^{-1}$ and $|\det_F L|_F = |N_{E/F}(c) - 1|_F$. Here $N_{E/F}(c) = x$. So $L$ is a bijection when $x \ne 1$, and $\int_{N(E)} \phi(k^{-1} t' L(n) \sigma(k)) \, dn = |1 - x|_F^{-1} \int_{N(E)} \phi(k^{-1} t' n \sigma(k)) \, dn$. Since $\delta_E(t') = |a/b|_E = |x|_F^{-1}$ for every $t'$ in the $\sigma$-conjugacy class of $t$ in $T(E)$, we get
$$TO_t(\phi) = |1 - x|_F^{-1} |x|_F^{1/2} \int_{T(F) \backslash T(E)} \Phi(t \, s^{-1}\sigma(s)) \, \frac{dt_E}{dt_F}(s) = |D(\gamma)|_F^{-1/2} \int_{T(E)^1} \Phi(t u) \, du.$$

Third, we combine. The character $\theta = \mu \circ N$ is constant on the fibres of $N$. By Lemma 6.4.8,
$$\mathrm{tr} \, \Pi(\phi) I_\sigma = \int_{N(T(E))} \mu(\gamma) \int_{T(E)^1} \Phi(t_\gamma u) \, du \, dt_F(\gamma) = \int_{N(T(E))} \mu(\gamma) |D(\gamma)|_F^{1/2} \, TO_{t_\gamma}(\phi) \, dt_F(\gamma).$$
The elements $\gamma \in N(T(E))$ with $a' \ne b'$ are exactly the regular elements of $T(F)$ that are norms from $G(E)$: by Proposition 6.1.8, a split regular $\gamma$ is a norm if and only if its eigenvalues are norms from $E^\times$. For these $\gamma$, $O_\gamma(f) = TO_{t_\gamma}(\phi)$, and for the other regular $\gamma \in T(F)$, $O_\gamma(f) = 0$. So the last integral is $\int_{T(F)} \mu(\gamma) |D(\gamma)|_F^{1/2} O_\gamma(f) \, dt_F(\gamma)$, which is $\mathrm{tr} \, I(\mu_1, \mu_2)(f)$ by Lemma 6.4.7. The last assertion holds because $\omega^i(a')\omega^j(b') = 1$ on $N(T(E))$. $\square$

The operator $h \mapsto h \circ \sigma^{-1}$ is the Whittaker normalized one when $I(\theta_1, \theta_2)$ is irreducible. Indeed the Whittaker functional is given by the Jacquet integral $\lambda(h) = \int_{N(E)} h(w n) \psi_E(n)^{-1} \, dn$, with $w = \left(\begin{smallmatrix} 0 & 1 \\ -1 & 0 \end{smallmatrix}\right)$, defined by analytic continuation in general. Since $w \in G(F)$ and $\psi_E \circ \sigma = \psi_E$, the substitution $n \mapsto \sigma(n)$ gives $\lambda(h \circ \sigma^{-1}) = \lambda(h)$. Then the Whittaker function of $I_\sigma h$ is $g \mapsto \lambda(\Pi(g) I_\sigma h) = \lambda(I_\sigma \Pi(\sigma^{-1}(g)) h) = W_h(\sigma^{-1}(g))$.

The representation $I(\theta_1, \theta_2)$ is reducible when $\theta_1 \theta_2^{-1} = |\cdot|_E^{\pm 1}$, that is, when $\mu_1 \mu_2^{-1} = |\cdot|_F^{\pm 1} \omega^i$ for some $i$. If $i \ne 0$, then $I(\mu_1, \mu_2)$ is irreducible, but its lift is not. We exclude this case below; Langlands treats it by working with the full induced representations.

**Corollary 6.4.10 (unramified base change).** Let $E/F$ be unramified, and let $\pi = I(\mu_1, \mu_2)$ be an irreducible unramified principal series with Satake parameters $\{t_1, t_2\} = \{\mu_1(\varpi), \mu_2(\varpi)\}$. Suppose that $t_1 t_2^{-1} \ne q^{\pm 1} \zeta$ for every $\ell$-th root of unity $\zeta$. Then $\Pi = I(\mu_1 \circ N_{E/F}, \mu_2 \circ N_{E/F})$ is irreducible and unramified, $\Pi = \mathrm{BC}(\pi)$, and the Satake parameters of $\Pi$ are $\{t_1^\ell, t_2^\ell\}$.

Lean: not stated yet

*Proof.* Since $E/F$ is unramified, $\varpi$ is a uniformizer of $E$, $N_{E/F}(\varpi) = \varpi^\ell$, and $\mu_i \circ N_{E/F}$ is unramified with value $t_i^\ell$ at $\varpi$. The representation $\Pi$ is irreducible because $t_1^\ell t_2^{-\ell} \ne q^{\pm \ell}$, and $q^\ell$ is the order of the residue field of $E$. Its operator $I_\sigma$ is Whittaker normalized, by the remark after Proposition 6.4.9. So Proposition 6.4.9 is the identity of Definition 6.4.4. $\square$

**Example 6.4.11 (the spherical functions).** In the situation of Corollary 6.4.10, let $\phi \in \mathcal{H}_E$. The operator $\Pi(\phi)$ is $0$ on the vectors orthogonal to $\Pi^{K_E}$, and it acts on the line $\Pi^{K_E}$ by $\mathcal{S}\phi(t_1^\ell, t_2^\ell)$. The operator $I_\sigma$ fixes the spherical vector $h^\circ$ with $h^\circ(1) = 1$, since $h^\circ \circ \sigma^{-1}$ is spherical with the same value at $1$. So $\mathrm{tr} \, \Pi(\phi) I_\sigma = \mathcal{S}\phi(t_1^\ell, t_2^\ell) = \mathcal{S}(b\phi)(t_1, t_2) = \mathrm{tr} \, \pi(b\phi)$, by Definition 6.2.5. This is the identity of Definition 6.4.4 for the pair $(\phi, b\phi)$, which matches by Theorem 6.2.6. For $\phi = 1_{K_E}$ both sides are $1$, which is the spectral shadow of Theorem 6.2.9.

### The local theorem

Proposition 6.4.9 settles the principal series. For the other representations, Langlands proved the following.

**Theorem 6.4.12 (local base change for $GL_2$, Langlands).** Let $\pi$ be an irreducible admissible representation of $G(F)$, and suppose that $\pi$ is not an irreducible principal series $I(\mu_1, \mu_2)$ with $\mu_1 \mu_2^{-1} = |\cdot|_F^{\pm 1} \omega^i$, $1 \le i < \ell$.
1. There is a base change lift $\Pi = \mathrm{BC}(\pi)$, and it is unique up to isomorphism.
2. $\mathrm{BC}(I(\mu_1, \mu_2)) = I(\mu_1 \circ N_{E/F}, \mu_2 \circ N_{E/F})$, $\mathrm{BC}(\chi \circ \det) = \chi \circ N_{E/F} \circ \det$ and $\mathrm{BC}(\mathrm{St} \otimes \chi) = \mathrm{St}_E \otimes (\chi \circ N_{E/F} \circ \det)$, where $\mathrm{St}$ and $\mathrm{St}_E$ are the Steinberg representations.
3. If $\pi$ is supercuspidal, then $\mathrm{BC}(\pi)$ is supercuspidal, except when $\ell = 2$ and $\pi \cong \pi \otimes \omega$. In that case $\pi$ is attached to a character $\theta$ of $E^\times$ with $\theta \ne \theta^\sigma$, and $\mathrm{BC}(\pi) = I(\theta, \theta^\sigma)$.

Lean: not stated yet

The theorem for $GL_n$ and tempered $\pi$ is in [AC89, Chapter 1]. We indicate the structure of the proof. The case of the irreducible principal series is Proposition 6.4.9; the condition on $\mu_1 \mu_2^{-1}$ ensures that $I(\theta_1, \theta_2)$ is irreducible. For the characters, one shows that $\int_{G(E)} \phi(g) \chi(N_{E/F} \det g) \, dg = \int_{G(F)} f(g) \chi(\det g) \, dg$ for matching functions, by the twisted Weyl integration formula of Remark 6.4.3. Then the identity for $\mathrm{St} \otimes \chi$ follows by subtraction, since in the Grothendieck group $I(\chi|\cdot|^{1/2}, \chi|\cdot|^{-1/2}) = \mathrm{St} \otimes \chi + \chi \circ \det$, and the operator $h \mapsto h \circ \sigma^{-1}$ restricts to the Whittaker normalized operator on the Steinberg constituent and acts trivially on the one-dimensional constituent. The supercuspidal case is the hard one, and Langlands proved it by a global argument: one realizes $\pi$ as a local component of a cuspidal automorphic representation and uses the comparison of the trace formulas of Section 6.3 to produce $\Pi$. We describe this in Section 6.5. Uniqueness uses the linear independence of twisted characters.

**Example 6.4.13 (the dihedral case).** Let $\ell = 2$ and let $\theta$ be a character of $E^\times$ with $\theta \ne \theta^\sigma$. By Volume 6, Proposition 3.3.6, $\rho = \mathrm{Ind}_{E/F} \theta$ is an irreducible representation of $W_F$ of dimension $2$, and it corresponds by Volume 6, Theorem 3.3.1 to a supercuspidal representation $\pi(\theta)$ of $G(F)$ with $\pi(\theta) \otimes \omega \cong \pi(\theta)$, since $\rho \otimes \omega \cong \rho$. The lift $I(\theta, \theta^\sigma)$ is irreducible: $\theta/\theta^\sigma$ is trivial on $F^\times$, while $|\cdot|_E^{\pm 1}$ is not. It is $\sigma$-stable, since $I(\theta, \theta^\sigma)^\sigma = I(\theta^\sigma, \theta) \cong I(\theta, \theta^\sigma)$. Here $\sigma$ does not preserve the Borel character, and the intertwining operator involves the standard intertwining operator from $I(\theta^\sigma, \theta)$ to $I(\theta, \theta^\sigma)$. A supercuspidal representation lifts to a principal series. On the Galois side this is the decomposition $\rho|_{W_E} = \theta \oplus \theta^\sigma$.

### Galois parameters

We now describe base change on the Galois side. Let $W_E \subset W_F$ be the Weil groups, so that $W_F / W_E \cong \mathrm{Gal}(E/F)$, and fix $s \in W_F$ that maps to $\sigma$. We identify characters of $W_F$ with characters of $F^\times$ by local class field theory. By Volume 3, Theorem 2.4.2, part 1, the restriction to $W_E$ of the character attached to $\mu$ is the character attached to $\mu \circ N_{E/F}$. The characters of $W_F$ trivial on $W_E$ are the $\omega^i$, and $\mathrm{Ind}_{W_E}^{W_F} \mathbf{1} = \bigoplus_{i=0}^{\ell-1} \omega^i$. For a representation $\tau$ of $W_E$ put $\tau^s(w) = \tau(s w s^{-1})$; its class does not depend on the choice of $s$, and we say that $\tau$ is $\sigma$-stable if $\tau^s \cong \tau$. A character $\theta$ of $E^\times$ is $\sigma$-stable as a character of $W_E$ if and only if $\theta \circ \sigma = \theta$, by Volume 3, Theorem 2.4.2, part 3.

**Lemma 6.4.14 (restriction of irreducible representations).** Let $\rho$ be an irreducible representation of $W_F$ of dimension $2$.
1. If $\ell$ is odd, then $\rho|_{W_E}$ is irreducible.
2. If $\ell = 2$, then $\rho|_{W_E}$ is reducible if and only if $\rho \cong \mathrm{Ind}_{W_E}^{W_F} \theta$ for a character $\theta$ of $W_E$ with $\theta \ne \theta^s$, and then $\rho|_{W_E} = \theta \oplus \theta^s$. This holds if and only if $\rho \otimes \omega \cong \rho$.

Lean: not stated yet

*Proof.* Suppose that $\rho|_{W_E}$ is reducible. It is semisimple, since $W_E$ is normal of finite index and $\rho$ is semisimple, so $\rho|_{W_E} = \theta_1 \oplus \theta_2$ for characters $\theta_i$. The element $s$ permutes the isotypic components of $\rho|_{W_E}$, so $\{\theta_1^s, \theta_2^s\} = \{\theta_1, \theta_2\}$, and the orbit of $\theta_1$ under $\langle s \rangle$ has size $1$ or $\ell$.

Suppose that the orbit has size $1$, so $\theta_1$ and $\theta_2$ are $\sigma$-stable. If $\theta_1 \ne \theta_2$, then the two isotypic lines are stable under $W_F$, and $\rho$ is reducible. If $\theta_1 = \theta_2 = \theta$, write $\theta$ as the restriction of a character $\mu$ of $W_F$, which is possible since $\theta$ is $\sigma$-stable, as shown before Proposition 6.4.9. Then $\rho \otimes \mu^{-1}$ is trivial on $W_E$, so it factors through the abelian group $W_F/W_E$ and is reducible. Both cases contradict the irreducibility of $\rho$. So the orbit has size $\ell \le 2$. Hence $\ell = 2$ and $\theta_2 = \theta_1^s \ne \theta_1$. By Frobenius reciprocity, $\mathrm{Hom}_{W_F}(\rho, \mathrm{Ind} \, \theta_1) = \mathrm{Hom}_{W_E}(\rho|_{W_E}, \theta_1) \ne 0$, and since both have dimension $2$ and $\rho$ is irreducible, $\rho \cong \mathrm{Ind} \, \theta_1$. Conversely, by Mackey's formula $(\mathrm{Ind} \, \theta)|_{W_E} = \theta \oplus \theta^s$.

For the last assertion: $\mathrm{Ind}(\theta) \otimes \omega = \mathrm{Ind}(\theta \cdot \omega|_{W_E}) = \mathrm{Ind}(\theta)$, as $\omega$ is trivial on $W_E$. Conversely, if $\rho \otimes \omega \cong \rho$, then $\mathrm{Hom}_{W_E}(\rho|_{W_E}, \rho|_{W_E}) = \mathrm{Hom}_{W_F}(\rho, \rho \otimes \mathrm{Ind} \, \mathbf{1}) = \mathrm{Hom}(\rho, \rho) \oplus \mathrm{Hom}(\rho, \rho \otimes \omega)$ has dimension $2$, and $\rho|_{W_E}$ is reducible. $\square$

We work with Frobenius semisimple Weil-Deligne representations $(\rho, N)$ of dimension $2$, as in Volume 6, Proposition 3.3.2. Restriction to $W_E$ keeps $N$.

**Proposition 6.4.15 (fibres and image of restriction).** Let $\rho$ and $\rho'$ be Frobenius semisimple Weil-Deligne representations of $W_F$ of dimension $2$.
1. If $\rho$ is irreducible or $\rho = \mathrm{Sp}(2) \otimes \mu$, then $\rho'|_{W_E} \cong \rho|_{W_E}$ if and only if $\rho' \cong \rho \otimes \omega^i$ for some $i$.
2. If $\rho = \mu_1 \oplus \mu_2$ with $N = 0$, then $\rho'|_{W_E} \cong \rho|_{W_E}$ if and only if $\rho' \cong \mu_1 \omega^i \oplus \mu_2 \omega^j$ for some $i, j$.
3. A Frobenius semisimple Weil-Deligne representation $\tau$ of $W_E$ of dimension $2$ is the restriction of a representation of $W_F$ if and only if $\tau$ is $\sigma$-stable.

Lean: not stated yet

*Proof.* Part 1 for irreducible $\rho$. Then $\rho|_{W_E}$ has $N = 0$, so $\rho'$ has $N = 0$ and is semisimple. By Frobenius reciprocity,
$$\mathrm{Hom}_{W_F}\big(\rho, \textstyle\bigoplus_i \rho' \otimes \omega^i\big) = \mathrm{Hom}_{W_F}(\rho, \rho' \otimes \mathrm{Ind} \, \mathbf{1}) = \mathrm{Hom}_{W_E}(\rho|_{W_E}, \rho'|_{W_E}) \ne 0.$$
So there is a nonzero map $\rho \to \rho' \otimes \omega^i$ for some $i$. It is injective, as $\rho$ is irreducible, and so it is an isomorphism. The converse is clear. If $\rho = \mathrm{Sp}(2) \otimes \mu$, then $\rho'|_{W_E}$ has $N \ne 0$, so $\rho' = \mathrm{Sp}(2) \otimes \mu'$ by Volume 6, Proposition 3.3.2, and $\mu'|_{W_E} = \mu|_{W_E}$, since the kernel of $N$ carries the character $\mu |\cdot|^{1/2}$. So $\mu' = \mu \omega^i$.

Part 2. Here $\rho|_{W_E} = (\mu_1 \circ N) \oplus (\mu_2 \circ N)$ is a sum of $\sigma$-stable characters with $N = 0$. So $\rho'$ has $N = 0$. If $\rho'$ were irreducible, its restriction would be irreducible or, by Lemma 6.4.14, of the form $\theta \oplus \theta^s$ with $\theta \ne \theta^s$, and neither is a sum of $\sigma$-stable characters. So $\rho' = \mu_1' \oplus \mu_2'$ and $\{\mu_1' \circ N, \mu_2' \circ N\} = \{\mu_1 \circ N, \mu_2 \circ N\}$. After renumbering, $\mu_i' \circ N = \mu_i \circ N$, so $\mu_i' \mu_i^{-1}$ is trivial on $N(E^\times)$ and is a power of $\omega$.

Part 3. A restriction is $\sigma$-stable, as $\rho(s)$ intertwines $\tau$ and $\tau^s$. Conversely let $\tau$ be $\sigma$-stable. Suppose first that $\tau$ is irreducible. Choose $A \in GL_2(\mathbb{C})$ with $A \tau(w) A^{-1} = \tau(s w s^{-1})$ for $w \in W_E$. Then $A^\ell$ and $\tau(s^\ell)$ induce the same automorphism of $\tau$, since $s^\ell \in W_E$, so $\tau(s^\ell)^{-1} A^\ell$ commutes with $\tau$ and is a scalar $c$. Replace $A$ by $c^{-1/\ell} A$, so that $A^\ell = \tau(s^\ell)$. Then $\rho(w s^i) = \tau(w) A^i$ for $w \in W_E$ and $0 \le i < \ell$ defines a representation of $W_F$ with $\rho|_{W_E} = \tau$: the relations $A \tau(w) A^{-1} = \tau(s w s^{-1})$ and $A^\ell = \tau(s^\ell)$ are the defining relations of the extension. Next let $\tau = \theta_1 \oplus \theta_2$ with $N = 0$. Then $s$ permutes $\{\theta_1, \theta_2\}$. If both $\theta_i$ are $\sigma$-stable, then $\theta_i = \mu_i \circ N$ and $\tau = (\mu_1 \oplus \mu_2)|_{W_E}$. Otherwise $\ell = 2$ and $\theta_2 = \theta_1^s \ne \theta_1$, and $\tau = (\mathrm{Ind} \, \theta_1)|_{W_E}$ by Mackey's formula. Finally let $\tau = \mathrm{Sp}(2) \otimes \theta$. Then $\tau^s = \mathrm{Sp}(2) \otimes \theta^s$, so $\theta$ is $\sigma$-stable, $\theta = \mu \circ N$, and $\tau = (\mathrm{Sp}(2) \otimes \mu)|_{W_E}$. $\square$

Now let $\mathrm{rec}_F$ and $\mathrm{rec}_E$ be the local Langlands correspondences of Volume 6, Theorem 3.3.1, for $G(F)$ and $G(E)$.

**Theorem 6.4.16 (base change and the local Langlands correspondence).** For every $\pi$ as in Theorem 6.4.12,
$$\mathrm{rec}_E(\mathrm{BC}(\pi)) = \mathrm{rec}_F(\pi)|_{W_E}.$$

Lean: not stated yet

For the principal series, the characters, and the twists of the Steinberg representation, the theorem follows from part 2 of Theorem 6.4.12, Volume 6, Proposition 3.3.3, and the compatibility $\mu|_{W_E} = \mu \circ N_{E/F}$ of Volume 3, Theorem 2.4.2. For the dihedral representations of Example 6.4.13 it is the formula $(\mathrm{Ind} \, \theta)|_{W_E} = \theta \oplus \theta^s$. For the other supercuspidal representations it is a deeper statement, and we do not prove it. For $GL_n$ the compatibility of the local Langlands correspondence with cyclic base change is established in the work of Harris and Taylor [HT01] and of Henniart [Hen00], whose proofs use base change; for $GL_2$ one can also compare the explicit description of $\mathrm{rec}_2$ in [BH06] with the explicit form of local base change.

**Corollary 6.4.17 (fibres and image of local base change).** Let $\pi$ and $\pi'$ be as in Theorem 6.4.12.
1. If $\pi$ is supercuspidal or a twist of the Steinberg representation, then $\mathrm{BC}(\pi') \cong \mathrm{BC}(\pi)$ if and only if $\pi' \cong \pi \otimes (\omega^i \circ \det)$ for some $i$.
2. If $\pi = I(\mu_1, \mu_2)$, then $\mathrm{BC}(\pi') \cong \mathrm{BC}(\pi)$ if and only if $\pi' \cong I(\mu_1 \omega^i, \mu_2 \omega^j)$ for some $i, j$.
3. An irreducible admissible representation $\Pi$ of $G(E)$, not of the excluded form $I(\theta_1, \theta_2)$ with $\theta_1 \theta_2^{-1} = |\cdot|_E^{\pm 1}$, is a base change lift if and only if it is $\sigma$-stable.

Lean: not stated yet

*Proof.* By Theorem 6.4.16 and the injectivity of $\mathrm{rec}_E$, $\mathrm{BC}(\pi') \cong \mathrm{BC}(\pi)$ if and only if $\mathrm{rec}_F(\pi')|_{W_E} \cong \mathrm{rec}_F(\pi)|_{W_E}$. Parts 1 and 2 follow from Proposition 6.4.15, parts 1 and 2, since $\mathrm{rec}_F$ is compatible with twisting (Volume 6, Theorem 3.3.1) and the supercuspidal representations and twists of the Steinberg representation correspond to the irreducible parameters and to the $\mathrm{Sp}(2) \otimes \mu$. For part 3, $\mathrm{rec}_E(\Pi^\sigma) = \mathrm{rec}_E(\Pi)^s$, by the uniqueness of the correspondence, since $\Pi \mapsto \Pi^\sigma$ and $\tau \mapsto \tau^s$ preserve the $L$- and $\varepsilon$-factors of twists, by Volume 3, Theorem 2.4.2, part 3. So $\Pi$ is $\sigma$-stable if and only if $\mathrm{rec}_E(\Pi)$ is, and by Proposition 6.4.15, part 3, this holds if and only if $\mathrm{rec}_E(\Pi) = \rho|_{W_E}$ for some $\rho$. Then $\Pi = \mathrm{BC}(\mathrm{rec}_F^{-1}(\rho))$ by Theorem 6.4.16, provided $\mathrm{rec}_F^{-1}(\rho)$ is not excluded; if it is excluded, then $\rho = \mu_1 \oplus \mu_2$ with $\mu_1\mu_2^{-1} = |\cdot|^{\pm1}\omega^i$, and $\Pi$, whose parameter is then $(\mu_1 \circ N) \oplus (\mu_2 \circ N)$, is excluded too. $\square$

The fibres of part 1 have exactly $\ell$ elements, except in the dihedral case of Example 6.4.13, where $\pi \otimes \omega \cong \pi$ and the fibre has one element. Part 2 shows that the fibres of the principal series can have up to $\ell^2$ elements. This difference between the principal series and the discrete series is invisible globally: a cuspidal automorphic representation is not a principal series at every place, and the global fibres are governed by global twists, as Section 6.5 shows.

**Remark 6.4.18 (the archimedean case).** Let $F = \mathbb{R}$ and $E = \mathbb{C}$. The definitions above apply, with smooth compactly supported functions that are finite under the maximal compact subgroups, and Langlands treats this case in his book. On the Galois side, base change is restriction from $W_\mathbb{R}$ to $W_\mathbb{C} = \mathbb{C}^\times$. For example the discrete series of $GL_2(\mathbb{R})$ of weight $k \ge 2$ has the parameter $\mathrm{Ind}_{W_\mathbb{C}}^{W_\mathbb{R}}(z \mapsto (z/|z|)^{k-1})$, up to a twist by a power of $|\cdot|$, and its restriction to $\mathbb{C}^\times$ is the sum of the characters $z \mapsto (z/|z|)^{\pm (k-1)}$. So its base change is a principal series of $GL_2(\mathbb{C})$, as in the dihedral case of Example 6.4.13.
