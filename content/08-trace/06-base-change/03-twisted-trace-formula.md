---
title: The twisted trace formula
nodes: []
sources: [AC89, JL70]
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## The twisted trace formula

Now $F$ is a number field and $E/F$ is a cyclic extension of prime degree $\ell$ with $\mathrm{Gal}(E/F) = \langle \sigma \rangle$. For a place $v$ of $F$ we write $E_v = E \otimes_F F_v$. It is a field, cyclic of degree $\ell$ over $F_v$, if $v$ is inert or ramified, and it is $F_v^\ell$ if $v$ splits; in both cases $\sigma$ acts on $E_v$, and we are in the setting of Sections 6.1 and 6.2. The adeles of $E$ are $\mathbb{A}_E = \mathbb{A}_F \otimes_F E$, the restricted product of the $E_v$, and $G(\mathbb{A}_E)$ is the restricted product of the groups $G(E_v)$ with respect to the subgroups $K_{E_v} = GL_2(\mathcal{O}_{E_v})$. The automorphism $\sigma$ acts on $G(\mathbb{A}_E)$ and preserves $G(E)$.

The twisted trace formula computes the trace of the operator $R(\phi) I_\sigma$, where $I_\sigma$ is the action of $\sigma$ on automorphic forms on $G(\mathbb{A}_E)$. In this section we set up this operator, prove the simple twisted trace formula in a form parallel to Theorem 2.3.6, and compare it with the trace formula over $F$. The comparison of the regular elliptic terms is the main geometric step of base change, and we prove it in full.

### The center and the operator $I_\sigma$

Chapter 2 works on $PGL_2$, that is, with trivial central character. For base change this is too restrictive: by Section 6.5 the central character of the lift of $\pi$ is $\omega_\pi \circ N_{E/F}$, and the central characters on the two sides do not correspond one to one. We therefore work modulo a smaller central subgroup. Let $A^+$ be the image of $\mathbb{R}_{>0}$ in $\mathbb{A}_F^\times$ under $t \mapsto (t, \ldots, t)$ at the archimedean places and $1$ at the finite places, viewed as a group of scalar matrices in $Z(\mathbb{A}_F) \subset G(\mathbb{A}_F)$. Through $\mathbb{A}_F \subset \mathbb{A}_E$ the same group lies in $Z(\mathbb{A}_E)$, and $\sigma$ fixes it pointwise. We give $A^+ \cong \mathbb{R}_{>0}$ the measure $dt/t$.

The quotients $G(F) A^+ \backslash G(\mathbb{A}_F)$ and $G(E) A^+ \backslash G(\mathbb{A}_E)$ have finite volume, since $A^+$ meets $G(\mathbb{A})^1 = \{g : |\det g|_\mathbb{A} = 1\}$ trivially and $G(\mathbb{A}) = G(\mathbb{A})^1 A^+$, and $G(F) \backslash G(\mathbb{A})^1$ has finite volume by the reduction theory of Proposition 2.1.2. The cuspidal subspace $L^2_{\mathrm{cusp}}(G(E) A^+ \backslash G(\mathbb{A}_E))$ is the Hilbert direct sum of irreducible subspaces $V_\Pi$, where $\Pi$ runs over the cuspidal automorphic representations of $G(\mathbb{A}_E)$ whose central character is trivial on $A^+$, each with multiplicity one (Volume 7, Theorem 1.5.6). The same holds over $F$. Every cuspidal automorphic representation becomes trivial on $A^+$ after a twist by $|\det|_\mathbb{A}^{s}$ for a suitable $s \in \mathbb{C}$, and this twist commutes with base change, since $|\det|_{\mathbb{A}_F}^s \circ N_{E/F} = |\det|_{\mathbb{A}_E}^s$. So this normalization loses nothing.

For $\phi \in C_c^\infty(G(\mathbb{A}_E))$ the operator $R(\phi) = \int_{G(\mathbb{A}_E)} \phi(y) R(y) \, dy$ acts on $L^2(G(E) A^+ \backslash G(\mathbb{A}_E))$ by right translation, as in Definition 2.1.1.

**Definition 6.3.1 (the operator $I_\sigma$).** For a function $h$ on $G(E) A^+ \backslash G(\mathbb{A}_E)$ put $(I_\sigma h)(x) = h(\sigma^{-1}(x))$. For a representation $\Pi$ of $G(\mathbb{A}_E)$ or of $G(E_v)$ write $\Pi^\sigma = \Pi \circ \sigma$, and say that $\Pi$ is *$\sigma$-stable* if $\Pi^\sigma \cong \Pi$.

The operator $I_\sigma$ is well defined, since $\sigma$ preserves $G(E)$ and fixes $A^+$, and it is unitary, since $\sigma$ preserves the Haar measure of $G(\mathbb{A}_E)$: it preserves each $K_{E_v}$ for $v$ unramified in $E$, and an automorphism of finite order has modulus $1$. Also $I_\sigma^\ell = 1$ and
$$I_\sigma R(g) = R(\sigma(g)) I_\sigma, \qquad I_\sigma R(\phi) = R(\phi \circ \sigma^{-1}) I_\sigma,$$
as one checks by evaluating both sides of the first identity at $x$: $(I_\sigma R(g) h)(x) = h(\sigma^{-1}(x) g)$ and $(R(\sigma(g)) I_\sigma h)(x) = h(\sigma^{-1}(x \sigma(g)))$.

**Lemma 6.3.2 (the twisted kernel).** For $\phi \in C_c^\infty(G(\mathbb{A}_E))$ the operator $R(\phi) I_\sigma$ on $L^2(G(E) A^+ \backslash G(\mathbb{A}_E))$ is the integral operator with the kernel
$$K_{\phi, \sigma}(x, y) = \int_{A^+} \sum_{\delta \in G(E)} \phi(x^{-1} \delta a \sigma(y)) \, da.$$

Lean: not stated yet

*Proof.* For $h$ in the space,
$$(R(\phi) I_\sigma h)(x) = \int_{G(\mathbb{A}_E)} \phi(y) h(\sigma^{-1}(x y)) \, dy = \int_{G(\mathbb{A}_E)} \phi(x^{-1} \sigma(z)) h(z) \, dz,$$
with the substitution $z = \sigma^{-1}(xy)$, which preserves the measure. Fold the integral over $G(E) A^+$: since $h(\gamma a z) = h(z)$ for $\gamma \in G(E)$ and $a \in A^+$, the last integral is $\int_{G(E) A^+ \backslash G(\mathbb{A}_E)} \int_{A^+} \sum_{\gamma \in G(E)} \phi(x^{-1} \sigma(\gamma) a \sigma(z)) \, da \, h(z) \, dz$. Replace $\gamma$ by $\delta = \sigma(\gamma)$, which runs over $G(E)$ as well. $\square$

The kernel is a sum over all of $G(E)$, and the natural grouping of the terms is by $\sigma$-conjugacy: replacing $\delta$ by $g^{-1} \delta \sigma(g)$ with $g \in G(E)$ and $x$ by $g^{-1}x$ leaves the kernel on the diagonal unchanged. So the geometric side is a sum over the $\sigma$-conjugacy classes of Section 6.1.

**Lemma 6.3.3 (the spectral side).** The operator $I_\sigma$ maps $V_\Pi$ onto $V_{\Pi^{\sigma^{-1}}}$. Hence, if $R(\phi)$ is of trace class on the cuspidal subspace, then
$$\mathrm{tr}\big(R(\phi) I_\sigma \,|\, L^2_{\mathrm{cusp}}\big) = \sum_{\Pi^\sigma \cong \Pi} \mathrm{tr}\big(\Pi(\phi) I_\sigma \,|\, V_\Pi\big),$$
the sum over the $\sigma$-stable cuspidal automorphic representations whose central character is trivial on $A^+$.

Lean: not stated yet

*Proof.* Let $h \in V_\Pi$. By the relation $R(g) I_\sigma = I_\sigma R(\sigma^{-1}(g))$, the space $I_\sigma V_\Pi$ is invariant under $G(\mathbb{A}_E)$, and $I_\sigma$ is an isomorphism from $\Pi \circ \sigma^{-1}$ onto it. It consists of cusp forms, since $\sigma$ preserves the unipotent radical $N$ and the measure on $N(E) \backslash N(\mathbb{A}_E)$. By multiplicity one, $I_\sigma V_\Pi = V_{\Pi^{\sigma^{-1}}}$. Choose an orthonormal basis of $L^2_{\mathrm{cusp}}$ adapted to the decomposition $\bigoplus_\Pi V_\Pi$. The operator $R(\phi) I_\sigma$ maps $V_\Pi$ into $V_{\Pi^{\sigma^{-1}}}$, so its diagonal matrix coefficients on $V_\Pi$ vanish unless $\Pi^{\sigma^{-1}} \cong \Pi$, which is equivalent to $\Pi^\sigma \cong \Pi$. $\square$

So only the $\sigma$-stable representations contribute. On each of them, $I_\sigma$ is an operator that intertwines $\Pi$ with $\Pi^\sigma$, and its normalization matters for the local identities of Section 6.4. Fix a nontrivial character $\psi$ of $\mathbb{A}_F / F$ and put $\psi_E = \psi \circ \mathrm{Tr}_{E/F}$, a nontrivial character of $\mathbb{A}_E / E$ with $\psi_E \circ \sigma = \psi_E$. Locally $\psi_{E_v} = \psi_v \circ \mathrm{Tr}_{E_v/F_v}$.

**Lemma 6.3.4 (the Whittaker normalization).** Let $\Pi$ be a $\sigma$-stable cuspidal automorphic representation of $G(\mathbb{A}_E)$, and for each place $v$ of $F$ let $\Pi_v = \bigotimes_{w \mid v} \Pi_w$, a representation of $G(E_v)$. Then $\Pi_v$ is $\sigma$-stable, and there is a unique operator $I_{\sigma, v}$ on the Whittaker model $\mathcal{W}(\Pi_v, \psi_{E_v})$ with $I_{\sigma, v} W = W \circ \sigma^{-1}$. Under the factorization $\Pi \cong \bigotimes_v' \Pi_v$ given by the Whittaker models, $I_\sigma = \bigotimes_v I_{\sigma, v}$. At the places $v$ where $\Pi_v$ is unramified and $E_v/F_v$ is unramified, $I_{\sigma, v}$ fixes the normalized spherical Whittaker function. At a split place, $\Pi_v = \pi_0 \otimes \cdots \otimes \pi_0$ for one representation $\pi_0$ of $G(F_v)$, $I_{\sigma, v}(u_1 \otimes \cdots \otimes u_\ell) = u_2 \otimes \cdots \otimes u_\ell \otimes u_1$, and
$$\mathrm{tr} \, \Pi_v(\phi_1 \otimes \cdots \otimes \phi_\ell) I_{\sigma, v} = \mathrm{tr} \, \pi_0(\phi_1 * \cdots * \phi_\ell).$$

Lean: not stated yet

*Proof.* For a cusp form $h \in V_\Pi$, the Whittaker function $W_h(g) = \int_{N(E) \backslash N(\mathbb{A}_E)} h(n g) \overline{\psi_E(n)} \, dn$ determines $h$ by its Fourier expansion, and $h \mapsto W_h$ is an isomorphism of $V_\Pi$ onto the global Whittaker model, which is the restricted tensor product of the local models with respect to the normalized spherical vectors. Substituting $n \mapsto \sigma(n)$, which preserves the measure and the character $\psi_E$, gives $W_{I_\sigma h}(g) = W_h(\sigma^{-1}(g))$. On a pure tensor $W = \prod_v W_v$, the function $W \circ \sigma^{-1}$ is $\prod_v W_v \circ \sigma^{-1}$, since $\sigma$ acts place by place on $\mathbb{A}_E = \prod_v' E_v$. Since $W \circ \sigma^{-1}$ lies in the global model of $\Pi$, each $W_v \circ \sigma^{-1}$ lies in $\mathcal{W}(\Pi_v, \psi_{E_v})$, and the map $W_v \mapsto W_v \circ \sigma^{-1}$ intertwines $\Pi_v$ with $\Pi_v^\sigma$; this shows that $\Pi_v$ is $\sigma$-stable and gives $I_{\sigma, v}$. If $W_v^\circ$ is spherical with $W_v^\circ(1) = 1$, then so is $W_v^\circ \circ \sigma^{-1}$, as $\sigma$ preserves $K_{E_v}$, and the spherical vector is unique up to a scalar. At a split place $\sigma^{-1}(g_1, \ldots, g_\ell) = (g_\ell, g_1, \ldots, g_{\ell-1})$, so $(W_1 \otimes \cdots \otimes W_\ell) \circ \sigma^{-1} = W_2 \otimes \cdots \otimes W_\ell \otimes W_1$, and $\sigma$-stability forces the factors to be isomorphic. For the trace, write $A_i = \pi_0(\phi_i)$, which are of finite rank, and compute in a basis $(e_j)$: the operator $(A_1 \otimes \cdots \otimes A_\ell) I_{\sigma, v}$ sends $e_{j_1} \otimes \cdots \otimes e_{j_\ell}$ to $A_1 e_{j_2} \otimes A_2 e_{j_3} \otimes \cdots \otimes A_\ell e_{j_1}$, so its trace is $\sum_{j_1, \ldots, j_\ell} (A_1)_{j_1 j_2} (A_2)_{j_2 j_3} \cdots (A_\ell)_{j_\ell j_1} = \mathrm{tr}(A_1 A_2 \cdots A_\ell)$. Finally $A_1 \cdots A_\ell = \pi_0(\phi_1 * \cdots * \phi_\ell)$. $\square$

From now on $I_\sigma$ on $\Pi_v$ means $I_{\sigma, v}$. Note the agreement between Lemma 6.3.4 and Lemma 6.2.3: at a split place, the twisted trace of $\phi_1 \otimes \cdots \otimes \phi_\ell$ on $\pi_0 \otimes \cdots \otimes \pi_0$ is the ordinary trace of the transfer $\phi_1 * \cdots * \phi_\ell$ on $\pi_0$.

### Test functions at split places

We impose conditions at two places, as in Chapter 2. It is simplest to use places that split in $E$, where by Lemma 6.2.3 and Lemma 6.3.4 the twisted theory reduces to the ordinary one. By the Chebotarev density theorem there are infinitely many such finite places.

**Definition 6.3.5 (local conditions).** Let $v$ be a finite place of $F$ and $\phi_v \in C_c^\infty(G(E_v))$.

1. $\phi_v$ is *cuspidal* if $\int_{N(E_v)} \phi_v(x n y) \, dn = 0$ for all $x, y \in G(E_v)$.
2. $\phi_v$ is *$\sigma$-elliptic* if every $\delta$ in its support has a regular elliptic norm $\mathcal{N}\delta$.

**Lemma 6.3.6 (test functions at split places).** Let $v$ be a finite place of $F$ that splits in $E$, and let $f_v \in C_c^\infty(G(F_v))$. Choose a compact open subgroup $K'$ of $G(F_v)$ such that $f_v$ is invariant under $K'$ on both sides, let $e_{K'} = \mathrm{vol}(K')^{-1} 1_{K'}$, and put $\phi_v = f_v \otimes e_{K'} \otimes \cdots \otimes e_{K'}$.

1. $\phi_v$ and $f_v$ match.
2. If $f_v$ is cuspidal in the sense of Definition 2.3.1, then $\phi_v$ is cuspidal.
3. If $f_v$ is elliptic in the sense of Definition 2.3.1, then $\phi_v$ is $\sigma$-elliptic.
4. For every irreducible representation $\pi_0$ of $G(F_v)$, $\mathrm{tr}\,(\pi_0 \otimes \cdots \otimes \pi_0)(\phi_v) I_\sigma = \mathrm{tr} \, \pi_0(f_v)$.

Lean: not stated yet

*Proof.* Since $f_v * e_{K'} = f_v$, part 1 is Lemma 6.2.3 and part 4 is Lemma 6.3.4. For part 2, $N(E_v) = N(F_v)^\ell$, and the integral factors as a product of integrals over $N(F_v)$ whose first factor vanishes. For part 3, the norm class of $(\delta_1, \ldots, \delta_\ell)$ is the class of $\delta_1 \cdots \delta_\ell$, and on the support of $\phi_v$ this product lies in $\mathrm{supp}(f_v) K' \cdots K' = \mathrm{supp}(f_v)$, which consists of regular elliptic elements. $\square$

Here Definition 2.3.1 is read for $GL_2(F_v)$ rather than $PGL_2(F_v)$; the definitions are the same. A cuspidal function on $GL_2(F_v)$ exists for every supercuspidal representation, by the argument of Lemma 2.3.2: a matrix coefficient of a supercuspidal representation has compact support modulo the center, and its product with the characteristic function of the set $\{g : v(\det g) \in \{0, 1\}\}$ has compact support. This set is stable under left and right translation by $N(F_v)$, so the product is still cuspidal, and for a suitable matrix coefficient its trace on the representation is not zero.

### The simple twisted trace formula

The global measures are the products of local measures with $\mathrm{vol}(K_{E_v}) = 1$ and $\mathrm{vol}(K_v) = 1$ for almost all $v$. For a regular elliptic $\gamma \in G(F)$ with centralizer $T$, the group $T(\mathbb{A}_F)$ gets the product measure with $\mathrm{vol}(T(\mathcal{O}_v)) = 1$ for almost all $v$, and $T(F) A^+ \backslash T(\mathbb{A}_F)$ the quotient measure; it is compact, since it is $\mathbb{A}_K^\times / K^\times \mathbb{R}_{>0}$ for the quadratic field $K = F[\gamma]$. For $\delta \in G(E)$ with regular elliptic norm $\gamma$, Proposition 6.1.7 over $F$ and over each $F_v$ gives $G_{\delta\sigma}(E) = T(F)$ and $G_{\delta\sigma}(\mathbb{A}_E) = T(\mathbb{A}_F)$. Put
$$TO_\delta(\phi) = \int_{T(\mathbb{A}_F) \backslash G(\mathbb{A}_E)} \phi(x^{-1}\delta\sigma(x)) \, dx = \prod_v TO_\delta(\phi_v), \qquad O_\gamma(f) = \prod_v O_\gamma(f_v),$$
for $\phi = \bigotimes_v \phi_v$ and $f = \bigotimes_v f_v$. Almost all local factors are $1$, by Theorem 6.2.9 and the computation before Theorem 2.3.6.

**Theorem 6.3.7 (the simple twisted trace formula).** Let $\phi = \bigotimes_v \phi_v \in C_c^\infty(G(\mathbb{A}_E))$, where $\phi_v \in C_c^\infty(G(E_v))$ and $\phi_v = 1_{K_{E_v}}$ for almost all $v$. Suppose that $\phi_{v_1}$ is cuspidal and $\phi_{v_2}$ is $\sigma$-elliptic for two finite places $v_1$ and $v_2$ of $F$. Then $R(\phi) I_\sigma$ is of trace class on $L^2(G(E) A^+ \backslash G(\mathbb{A}_E))$, and
$$\sum_{\{\delta\}} \mathrm{vol}(T_\delta(F) A^+ \backslash T_\delta(\mathbb{A}_F)) \int_{A^+} TO_{\delta a}(\phi) \, da = \sum_{\Pi^\sigma \cong \Pi} \mathrm{tr} \, \Pi(\phi) I_\sigma,$$
where the first sum runs over the $\sigma$-conjugacy classes in $G(E)$ with regular elliptic norm, $T_\delta$ is the centralizer of the norm, and the second sum runs over the $\sigma$-stable cuspidal automorphic representations of $G(\mathbb{A}_E)$ whose central character is trivial on $A^+$. The first sum has finitely many nonzero terms, and the second converges absolutely.

Lean: not stated yet

*Proof.* The proof of Lemma 2.3.4 applies to the kernel $K_{\phi, \sigma}$ of Lemma 6.3.2: the integral of $K_{\phi,\sigma}(nx, y)$ over $n \in N(E) \backslash N(\mathbb{A}_E)$ unfolds into a sum of integrals over $N(\mathbb{A}_E)$, each with the vanishing local factor $\int_{N(E_{v_1})} \phi_{v_1}(x_{v_1}^{-1} n \delta a \sigma(y_{v_1})) \, dn$. So $R(\phi) I_\sigma$ maps $L^2$ into the cuspidal subspace. Its adjoint is $I_\sigma^{-1} R(\phi^*) = R(\phi^* \circ \sigma) I_\sigma^{-1}$, which also maps $L^2$ into the cuspidal subspace, since $\phi^*_{v_1} \circ \sigma$ is cuspidal. As in Lemma 2.3.4, $R(\phi) I_\sigma$ vanishes on the orthogonal complement of the cuspidal subspace and equals $P R(\phi) P I_\sigma$, with $P$ the projection onto the cuspidal subspace, which commutes with $I_\sigma$. The operator $R(\phi)$ is of trace class on the cuspidal subspace, by the same argument as for Theorem 2.1.6 (for $GL_2$ modulo $A^+$ see [AC89, Chapter 2] or Gelbart and Jacquet, *Forms of GL(2) from the analytic point of view*), and $I_\sigma$ is bounded. So $R(\phi) I_\sigma$ is of trace class, and Lemma 6.3.3 gives the spectral side.

For the geometric side, the argument of Theorem 2.3.6 shows that the trace is the integral of $K_{\phi, \sigma}(x, x)$ over $G(E) A^+ \backslash G(\mathbb{A}_E)$: the cuspidal kernel of $R(\phi)I_\sigma$ is continuous and agrees with $K_{\phi, \sigma}$. If $\phi(x^{-1}\delta a \sigma(x)) \ne 0$, then by Lemma 6.1.2 the norm of $x_{v_2}^{-1} \delta a \sigma(x_{v_2})$, which is conjugate to $N\delta \cdot a^\ell$, is regular elliptic in $G(F_{v_2})$, so the characteristic polynomial of $N\delta$ has no root in $F_{v_2}$, and $\mathcal{N}\delta$ is a regular elliptic class of $G(F)$. Group the $\delta$ by $\sigma$-conjugacy classes. The class of $\delta \in T(E)$ is in bijection with $T(F) \backslash G(E)$, by Proposition 6.1.7 over $F$. As in the proof of Theorem 2.3.6, the contribution of the class is
$$\int_{T(F) A^+ \backslash G(\mathbb{A}_E)} \int_{A^+} \phi(x^{-1} \delta a \sigma(x)) \, da \, dx = \mathrm{vol}(T(F) A^+ \backslash T(\mathbb{A}_F)) \int_{A^+} TO_{\delta a}(\phi) \, da,$$
where we used that every $t \in T(\mathbb{A}_F)$ satisfies $t^{-1} \delta a \sigma(t) = \delta a$, and that $A^+$ is central and fixed by $\sigma$. The finiteness of the set of classes that contribute follows from Lemma 2.3.5 applied to the norms: if $\delta$ contributes, the characteristic polynomial of $N\delta$, up to the action of $A^+$, lies in a compact set of the adeles determined by the support of $\phi$. The interchange of sum and integral is justified with $|\phi|$, as in Theorem 2.3.6. $\square$

With $E = F$ and $\sigma = 1$, the same proof gives the trace formula over $F$ modulo $A^+$: for $f = \bigotimes_v f_v$ with $f_{v_1}$ cuspidal and $f_{v_2}$ elliptic,
$$\sum_{\{\gamma\}} \mathrm{vol}(T_\gamma(F) A^+ \backslash T_\gamma(\mathbb{A}_F)) \int_{A^+} O_{\gamma a}(f) \, da = \sum_\pi \mathrm{tr} \, \pi(f), \qquad (6.3.1)$$
the sums over the regular elliptic classes of $G(F)$ and over the cuspidal automorphic representations of $G(\mathbb{A}_F)$ whose central character is trivial on $A^+$. This is Theorem 2.3.6 for $GL_2$ modulo $A^+$ instead of $PGL_2$.

### The comparison

**Definition 6.3.8 (matching global functions).** Functions $\phi = \bigotimes_v \phi_v \in C_c^\infty(G(\mathbb{A}_E))$ and $f = \bigotimes_v f_v \in C_c^\infty(G(\mathbb{A}_F))$ *match* if $\phi_v$ and $f_v$ match in the sense of Definition 6.2.2 for every place $v$ of $F$.

By Theorem 6.2.4, Lemma 6.2.3 and Theorem 6.2.9, every $\phi = \bigotimes_v \phi_v$ with $\phi_v = 1_{K_{E_v}}$ for almost all $v$ has a matching $f$ with $f_v = 1_{K_v}$ for almost all $v$: at the places $v$ unramified in $E$ where $\phi_v = 1_{K_{E_v}}$ we take $f_v = 1_{K_v}$.

**Proposition 6.3.9 (the elliptic terms match).** Let $\phi$ and $f$ match. Then
$$\ell \sum_{\{\delta\}} \mathrm{vol}(T_\delta(F) A^+ \backslash T_\delta(\mathbb{A}_F)) \int_{A^+} TO_{\delta a}(\phi) \, da = \sum_{\{\gamma\}} \mathrm{vol}(T_\gamma(F) A^+ \backslash T_\gamma(\mathbb{A}_F)) \int_{A^+} O_{\gamma a}(f) \, da,$$
the sums over the $\sigma$-conjugacy classes in $G(E)$ with regular elliptic norm and over the regular elliptic conjugacy classes in $G(F)$.

Lean: not stated yet

*Proof.* By Proposition 6.1.7, part 3, applied over $F$, the map $\{\delta\} \mapsto \mathcal{N}\delta$ is a bijection from the classes on the left onto the regular elliptic classes of $G(F)$ that are norms from $G(E)$. Let $\gamma$ be such a class, with $\gamma = N\delta$, $\delta \in T(E)$. Then $T_\delta = T_\gamma = T$, so the volumes agree. For $a \in A^+$, the element $\delta a$ has norm $\gamma a^\ell$, since $a$ is central and fixed by $\sigma$. At each place $v$, $\phi_v$ and $f_v$ match, so $TO_{\delta a}(\phi_v) = O_{\gamma a^\ell}(f_v)$, and taking the product over $v$, $TO_{\delta a}(\phi) = O_{\gamma a^\ell}(f)$. With $b = a^\ell$, $db/b = \ell \, da/a$, so
$$\int_{A^+} TO_{\delta a}(\phi) \, da = \int_{A^+} O_{\gamma a^\ell}(f) \, da = \frac{1}{\ell} \int_{A^+} O_{\gamma b}(f) \, db.$$
Now let $\gamma$ be a regular elliptic class of $G(F)$ that is not a norm. By Remark 6.1.9 there is a place $v$ such that $\gamma$ is not a norm from $G(E_v)$, and then $\gamma b$ is not a norm either, for $b \in A^+$, since $b_v$ is the norm of the scalar $b_v^{1/\ell}$ and $T(F_v)$ is commutative. So $O_{\gamma b}(f_v) = 0$ by part 2 of Definition 6.2.2, and the term of $\gamma$ vanishes. $\square$

The factor $\ell$ comes only from the center. If we fixed a central character instead of working modulo $A^+$, it would reappear as the index of the norm map on central characters. Its meaning on the spectral side is explained after the next theorem.

**Theorem 6.3.10 (the comparison of the simple trace formulas).** Let $v_1$ and $v_2$ be distinct finite places of $F$ that split in $E$. Let $f = \bigotimes_v f_v \in C_c^\infty(G(\mathbb{A}_F))$ with $f_{v_1}$ cuspidal and $f_{v_2}$ elliptic, and let $\phi = \bigotimes_v \phi_v$ match $f$, with $\phi_{v_1}$ and $\phi_{v_2}$ constructed from $f_{v_1}$ and $f_{v_2}$ by Lemma 6.3.6. Then
$$\ell \sum_{\Pi^\sigma \cong \Pi} \mathrm{tr} \, \Pi(\phi) I_\sigma = \sum_\pi \mathrm{tr} \, \pi(f),$$
the sums over the $\sigma$-stable cuspidal automorphic representations of $G(\mathbb{A}_E)$ and over the cuspidal automorphic representations of $G(\mathbb{A}_F)$, with central characters trivial on $A^+$.

Lean: not stated yet

*Proof.* By Lemma 6.3.6, $\phi_{v_1}$ is cuspidal and $\phi_{v_2}$ is $\sigma$-elliptic, so Theorem 6.3.7 applies to $\phi$, and (6.3.1) applies to $f$. By Proposition 6.3.9 the left side of Theorem 6.3.7 times $\ell$ equals the left side of (6.3.1). $\square$

Here is what the factor $\ell$ means. Suppose that $\Pi$ is the base change of $\pi$ in the sense of Section 6.4 at every place, so that $\mathrm{tr} \, \Pi_v(\phi_v) I_\sigma = \mathrm{tr} \, \pi_v(f_v)$ for all $v$. Let $\omega = \omega_{E/F}$ be the character of $\mathbb{A}_F^\times / F^\times N_{E/F}(\mathbb{A}_E^\times)$ of order $\ell$ given by class field theory. Each local transfer $f_v$ has orbital integrals supported on the set where $\omega_v \circ \det = 1$, as noted after Definition 6.2.2, so $f_v$ and $f_v \cdot (\omega_v^i \circ \det)$ have the same orbital integrals. By the Weyl integration formula (Proposition 2.4.3) the trace of an irreducible representation on a function depends only on the orbital integrals of the function, so $\mathrm{tr} \, (\pi \otimes \omega^i)(f) = \mathrm{tr} \, \pi(f \cdot (\omega^i \circ \det)) = \mathrm{tr} \, \pi(f)$. So the $\ell$ representations $\pi \otimes \omega^i$, $0 \le i < \ell$, all contribute $\mathrm{tr} \, \Pi(\phi) I_\sigma$ to the right side, and if they are distinct, they account exactly for the term $\ell \, \mathrm{tr} \, \Pi(\phi) I_\sigma$ on the left. The factor $\ell$ is the size of the fibres of base change.

**Remark 6.3.11 (the full comparison).** Theorem 6.3.10 only sees the cuspidal $\pi$ that are supercuspidal at $v_1$ and whose character does not vanish on the elliptic set at $v_2$. There are two ways to see more.

1. Use the conditions of Theorem 2.3.8 instead: vanishing (twisted) hyperbolic orbital integrals at two places. This admits the Steinberg representation and the discrete series at $v_1$ and $v_2$. As in the sketch of Theorem 2.3.8, and in its proof from the full formula in Theorem 3.6.6, the hyperbolic terms and the continuous spectrum drop out, but the classes with central norm and the one-dimensional representations remain. On the $E$ side the classes with central norm are those of Proposition 6.1.10. For $\ell = 2$ they include, at the places $v$ where $a \notin N(E_v^\times)$, classes whose twisted centralizer is the multiplicative group of a quaternion division algebra. Their contributions match the identity terms $\mathrm{vol}(X) f(a)$ of the formula over $F$, with the factor $\ell$, by the local matching at elements with central norm [AC89, Chapter 1] and a global argument with the cyclic algebras $(E/F, \sigma, a)$. We do not reproduce this.
2. To reach all cuspidal $\pi$, Langlands compared the full trace formulas: a full trace formula over $F$, of the kind of Chapter 3 (Theorem 3.6.1 for $PGL_2$), with its twisted analogue over $E$. Arthur and Clozel did the same for $GL_n$ in [AC89, Chapters 2 and 3]. Then the hyperbolic and unipotent terms, which are weighted orbital integrals, must be compared too, with a twisted splitting formula and a matching of weighted orbital integrals at the unramified places. The continuous spectrum also enters. A $\sigma$-stable Eisenstein series on $G(\mathbb{A}_E)$ comes from a pair of Hecke characters $(\theta_1, \theta_2)$ of $E$ with $\{\theta_1^\sigma, \theta_2^\sigma\} = \{\theta_1, \theta_2\}$. Either both $\theta_i$ are $\sigma$-invariant, so that $\theta_i = \mu_i \circ N_{E/F}$ and the term matches the Eisenstein series of $(\mu_1, \mu_2)$ over $F$; or $\ell = 2$ and $\theta_2 = \theta_1^\sigma \ne \theta_1$. In the second case $\sigma$ maps the family of induced representations $I(\theta_1 |\cdot|^s, \theta_1^\sigma |\cdot|^{-s})$ to itself with $s \mapsto -s$, and the twisted trace on this family reduces to a discrete term at $s = 0$. This term matches the cuspidal representation $\pi(\theta_1)$ of $G(\mathbb{A}_F)$ attached to $\theta_1$ by Jacquet and Langlands [JL70]. This is how the representations with $\pi \cong \pi \otimes \omega$ are seen: their base change is the Eisenstein representation $\theta_1 \boxplus \theta_1^\sigma$, not a cuspidal one.

The exact form of the full identity, with the normalizations of all these terms, is in Langlands's book and in [AC89, Chapter 3].
