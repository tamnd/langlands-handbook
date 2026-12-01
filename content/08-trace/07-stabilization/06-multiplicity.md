---
title: The multiplicity formula
nodes: [LG75V240RB]
sources: [LL79, JL70]
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## The multiplicity formula

The comparison of the stabilized trace formula with the trace formulas of the tori gives the multiplicities of the automorphic representations of $SL_2$. The answer is the first example of a multiplicity formula of the kind that Arthur later proved for the classical groups. We state it, with the local pairings it needs, and we draw the consequences: multiplicity one holds for $SL_2$, but strong multiplicity one fails, and the global L-packets contain representations that are not automorphic. The proof of the formula is in [LL79], with one global input added later by Ramakrishnan. We do not reproduce it, but Remark 7.6.10 checks that its constants agree with Theorem 7.5.6.

### Local packets as torsors

Let $F$ be a local field of characteristic $0$. For an irreducible admissible representation $\pi$ of $GL_2(F)$ let $X(\pi)$ be the group of characters $\chi$ of $F^\times$ with $\pi \otimes \chi \circ \det \cong \pi$, and let $\Pi(\pi)$ be the set of irreducible summands of $\pi|_{SL_2(F)}$, as in Volume 6, Section 3.4. For $t \in GL_2(F)$ and a representation $\sigma$ of $SL_2(F)$ let $\sigma^t(g) = \sigma(t^{-1} g t)$, as in Section 7.2. We recall the local results of Volume 6 for nonarchimedean $F$. For $F = \mathbb{R}$ the same statements hold, with the packets $\{D_k^+, D_k^-\}$ of Section 7.2, and with packets of size $1$ or $2$ coming from the principal series.

**Theorem 7.6.1 (the L-packets of SL(2), Labesse and Langlands).** Let $F$ be a nonarchimedean local field of characteristic $0$. Every irreducible smooth representation of $SL_2(F)$ lies in $\Pi(\pi)$ for some irreducible $\pi$. The members of $\Pi(\pi)$ are pairwise not isomorphic, $\Pi(\pi) \cap \Pi(\pi') \ne \emptyset$ if and only if $\pi' \cong \pi \otimes \chi \circ \det$ for a character $\chi$, and $|\Pi(\pi)| = |X(\pi)|$. The packets $\Pi(\pi)$ are in bijection with the L-parameters of $SL_2$, and $|\Pi(\pi)|$ is the order of the component group $A_\phi$ of the centralizer of the parameter $\phi$ in $PGL_2(\mathbb{C})$.

Node: LG75V240RB · Lean: `Langlands.LocalLanglandsSL2`

This is Volume 6, Theorem 3.4.8, with Theorem 3.4.2 and Proposition 3.4.3. The group $GL_2(F)$ permutes $\Pi(\pi)$ transitively by $\sigma \mapsto \sigma^t$, by Volume 6, Proposition 3.4.1, and $Z \cdot SL_2(F)$ acts trivially, where $Z$ is the center. The next lemma finds the stabilizer.

**Lemma 7.6.2 (the stabilizer of a member).** Let $\pi$ be an irreducible admissible representation of $GL_2(F)$ and $\sigma \in \Pi(\pi)$. Then $\sigma^t \cong \sigma$ if and only if $\chi(\det t) = 1$ for every $\chi \in X(\pi)$.

Lean: not stated yet

*Proof.* Let $G = GL_2(F)$, let $G^\sigma$ be the set of $t$ with $\sigma^t \cong \sigma$, and let $G_X = \{ t : \chi(\det t) = 1 \text{ for all } \chi \in X(\pi) \}$. The characters $\chi \circ \det$ with $\chi \in X(\pi)$ are trivial on $Z \cdot SL_2(F)$, because $\chi^2 = 1$, and $G / Z \cdot SL_2(F) \cong F^\times / F^{\times 2}$ is a finite abelian group. By duality for finite abelian groups, $[G : G_X] = |X(\pi)|$. By transitivity, $[G : G^\sigma] = |\Pi(\pi)|$, and $|\Pi(\pi)| = |X(\pi)|$ by Theorem 7.6.1. So it suffices to prove $G^\sigma \subset G_X$.

Let $V$ be the space of $\pi$ and $V_\sigma \subset V$ the summand isomorphic to $\sigma$. It is the $\sigma$-isotypic part of $V$, since the summands are pairwise not isomorphic. For $t \in G$, $\pi(t) V_\sigma$ is an $SL_2(F)$-stable summand isomorphic to $\sigma^t$, so $t \in G^\sigma$ if and only if $\pi(t) V_\sigma = V_\sigma$. Let $\chi \in X(\pi)$ and let $A : V \to V$ be an isomorphism with $A \pi(g) = \chi(\det g) \pi(g) A$ for $g \in G$. Then $A$ commutes with $SL_2(F)$, so it preserves $V_\sigma$, and by Schur's lemma it acts on $V_\sigma$ by a scalar $c$, which is not $0$ because $A$ is injective. For $t \in G^\sigma$ and $w \in V_\sigma$, the vector $\pi(t) w$ lies in $V_\sigma$, so
$$c \, \pi(t) w = A \pi(t) w = \chi(\det t) \, \pi(t) A w = \chi(\det t) \, c \, \pi(t) w.$$
Taking $w \ne 0$ gives $\chi(\det t) = 1$. $\square$

So $\Pi(\pi)$ is a principal homogeneous space under the group $G / G_X$, which $\det$ identifies with $F^\times / F^\times_X$, where $F^\times_X = \bigcap_{\chi \in X(\pi)} \ker \chi$. The characters of $F^\times / F^\times_X$ are the elements of $X(\pi)$. Once a base point $\sigma^0 \in \Pi(\pi)$ is fixed, this gives a pairing.

**Definition 7.6.3 (the local pairing).** Let $\pi$ be infinite-dimensional and let $\psi$ be a nontrivial character of $F$. Let $\sigma^0 \in \Pi(\pi)$ be the $\psi$-generic member (Volume 6, Theorem 3.4.2). For $\chi \in X(\pi)$ and $\sigma = (\sigma^0)^{t_a}$ with $a \in F^\times$ put
$$\langle \chi, \sigma \rangle_\psi = \chi(a).$$

By Lemma 7.6.2 this does not depend on the choice of $a$, and $\chi \mapsto \langle \chi, \sigma \rangle_\psi$ is a character of $X(\pi)$. The map $\sigma \mapsto \langle \cdot, \sigma \rangle_\psi$ is a bijection from $\Pi(\pi)$ onto the group of characters of $X(\pi)$, and it sends $\sigma^0$ to the trivial character. This is the parametrization of the packet by the characters of the component group $A_\phi \cong X(\pi)$, normalized by the Whittaker datum given by $\psi$, as in Volume 6, Remark 3.4.12.

**Lemma 7.6.4 (change of ψ).** For $b \in F^\times$ let $\psi_b(y) = \psi(by)$. Then $\langle \chi, \sigma \rangle_{\psi_b} = \chi(b) \langle \chi, \sigma \rangle_\psi$.

Lean: not stated yet

*Proof.* Let $\lambda$ be a $\psi$-Whittaker functional on $\sigma^0$, and let $t_c = \mathrm{diag}(c, 1)$. A direct computation gives $t_c^{-1} n_y t_c = n_{c^{-1} y}$. So $\lambda(\sigma^{0}(t_c^{-1} n_y t_c) w) = \psi(c^{-1} y) \lambda(w)$, and $\lambda$ is a $\psi_{c^{-1}}$-Whittaker functional on $(\sigma^0)^{t_c}$. Hence the $\psi_b$-generic member is $(\sigma^0)^{t_{b^{-1}}}$. Since $(\sigma^{t})^{t'} = \sigma^{t' t}$ and diagonal matrices commute, $\sigma = (\sigma^0)^{t_a}$ is $((\sigma^0)^{t_{b^{-1}}})^{t_{ab}}$, and $\langle \chi, \sigma \rangle_{\psi_b} = \chi(ab) = \chi(b) \langle \chi, \sigma \rangle_\psi$. $\square$

With the other convention $\sigma^t(g) = \sigma(t g t^{-1})$, used in Volume 6, Remark 3.4.12, one gets $\chi(b^{-1})$ instead. This is the same, because $\chi^2 = 1$.

**Proposition 7.6.5 (the pairing and the character identities).** Let $E/F$ be a quadratic extension, $\theta$ a character of $E^1$ and $\epsilon$ the function of Theorem 7.3.16 for the packet $\Pi_\theta = \Pi(\pi(\tilde\theta))$. Then $\eta_E \in X(\pi(\tilde\theta))$, and for $\sigma \in \Pi_\theta$
$$\epsilon(\sigma) = \epsilon(\sigma^0) \, \langle \eta_E, \sigma \rangle_\psi.$$

Lean: not stated yet

*Proof.* The representation $\pi(\tilde\theta)$ has the parameter $\mathrm{Ind}_{W_E}^{W_F} \tilde\theta$, which is isomorphic to its twist by $\eta_E$. So $\eta_E \in X(\pi(\tilde\theta))$ by the twist property of the correspondence for $GL_2$. For $\sigma = (\sigma^0)^{t_a}$, Theorem 7.3.16 gives $\epsilon(\sigma) = \eta_E(a) \epsilon(\sigma^0) = \langle \eta_E, \sigma \rangle_\psi \, \epsilon(\sigma^0)$. $\square$

So the signs in the local character identities are the values of the pairing at the element of $X(\pi)$ that corresponds to $s_0$, up to one overall sign. The natural normalization is $\epsilon(\sigma^0) = 1$. It is the normalization of the transfer factor by a Whittaker datum, and with it the constant $c$ of Theorem 7.3.16 is determined by the measures. We do not verify the compatibility of this normalization with Definition 7.3.8.

### Global packets

Now let $F$ be a number field, $\mathbb{A}$ its adeles, and $\pi = \otimes_v \pi_v$ a cuspidal automorphic representation of $GL_2(\mathbb{A})$. Let $X(\pi)$ be the group of Hecke characters $\chi$ of $F^\times \backslash \mathbb{A}^\times$ with $\pi \otimes \chi \circ \det \cong \pi$. Its elements satisfy $\chi^2 = 1$, and $\chi \ne 1$ lies in $X(\pi)$ if and only if $\chi = \eta_E$ for a quadratic extension $E$ such that $\pi$ is the automorphic induction $\pi(\tilde\theta)$ of a Hecke character $\tilde\theta$ of $E$. Such $\pi$ are called *dihedral*. The group $X(\pi)$ has order $1$, $2$ or $4$.

At almost all $v$, $\pi_v$ is an unramified principal series, and exactly one member $\sigma_v^{\mathrm{sph}}$ of $\Pi(\pi_v)$ has a nonzero vector fixed by $K_v = SL_2(\mathcal{O}_v)$. Indeed, the vectors of $\pi_v$ fixed by $K_v$ form a representation of $GL_2(\mathcal{O}_v) / K_v \cong \mathcal{O}_v^\times$, and a character $\mu$ of $\mathcal{O}_v^\times$ occurs in it only if $\pi_v$ is a twist of an unramified representation by a character that restricts to $\mu$; for unramified $\pi_v$ this forces $\mu = 1$, and the space of $GL_2(\mathcal{O}_v)$-fixed vectors has dimension $1$.

**Definition 7.6.6 (global L-packets).** The *global L-packet* of $\pi$ is the set $\Pi(\pi)$ of irreducible representations $\sigma = \otimes_v \sigma_v$ of $SL_2(\mathbb{A})$ with $\sigma_v \in \Pi(\pi_v)$ for all $v$ and $\sigma_v = \sigma_v^{\mathrm{sph}}$ for almost all $v$.

Fix a nontrivial character $\psi = \otimes_v \psi_v$ of $F \backslash \mathbb{A}$. For almost all $v$, $\psi_v$ has conductor $\mathcal{O}_v$, $\pi_v$ is unramified, and the $\psi_v$-generic member of $\Pi(\pi_v)$ is $\sigma_v^{\mathrm{sph}}$: the $GL_2(\mathcal{O}_v)$-fixed vector $w_v$ of $\pi_v$ lies in $\sigma_v^{\mathrm{sph}}$, and its $\psi_v$-Whittaker function does not vanish at $1$, by the explicit formula for unramified Whittaker functions. So $\langle \chi_v, \sigma_v \rangle_{\psi_v} = 1$ for almost all $v$, and the product
$$\langle \chi, \sigma \rangle = \prod_v \langle \chi_v, \sigma_v \rangle_{\psi_v}, \qquad \chi \in X(\pi), \ \sigma \in \Pi(\pi),$$
is a finite product. Here $\chi_v \in X(\pi_v)$ is the local component of $\chi$.

**Lemma 7.6.7 (the global pairing does not depend on ψ).** The pairing $\langle \chi, \sigma \rangle$ is the same for $\psi$ and for $\psi_b$, $b \in F^\times$. For fixed $\sigma$, it is a character of $X(\pi)$ with values in $\{\pm 1\}$.

Lean: not stated yet

*Proof.* The nontrivial characters of $F \backslash \mathbb{A}$ are the $\psi_b$ with $b \in F^\times$. By Lemma 7.6.4, replacing $\psi$ by $\psi_b$ multiplies the pairing by $\prod_v \chi_v(b) = \chi(b)$, which is $1$ because $\chi$ is trivial on $F^\times$. The second claim holds place by place. $\square$

### The formula

Let $L^2_{\mathrm{disc}}$ be the discrete part of $L^2(SL_2(F) \backslash SL_2(\mathbb{A}))$. For an irreducible representation $\sigma$ of $SL_2(\mathbb{A})$ let $m(\sigma)$ be the multiplicity of $\sigma$ in $L^2_{\mathrm{disc}}$.

**Theorem 7.6.8 (the multiplicity formula; Labesse and Langlands, Ramakrishnan).** Let $\pi$ be a cuspidal automorphic representation of $GL_2(\mathbb{A})$ and let $\sigma \in \Pi(\pi)$. Then
$$m(\sigma) = \frac{1}{|X(\pi)|} \sum_{\chi \in X(\pi)} \langle \chi, \sigma \rangle.$$
So $m(\sigma) = 1$ if the character $\langle \cdot, \sigma \rangle$ of $X(\pi)$ is trivial, and $m(\sigma) = 0$ otherwise. Every infinite-dimensional irreducible representation of $SL_2(\mathbb{A})$ that occurs in $L^2_{\mathrm{disc}}$ lies in $\Pi(\pi)$ for some cuspidal $\pi$, and the global packets of two cuspidal representations $\pi$ and $\pi'$ meet only if $\pi' \cong \pi \otimes \chi \circ \det$ for a Hecke character $\chi$. In particular $m(\sigma) \le 1$ for every $\sigma$.

Lean: not stated yet

The theorem has two parts with different histories. Labesse and Langlands [LL79] proved, by the comparison sketched at the end of Section 7.5, that the multiplicity of $\sigma$ is the sum, over the twist classes of cuspidal $\pi$ with $\sigma \in \Pi(\pi)$, of the averages above. They also showed that each summand of the restriction of $\pi$ to $SL_2(\mathbb{A})$ that occurs has the form $\sigma \in \Pi(\pi)$. If $\sigma$ lies in $\Pi(\pi)$ and in $\Pi(\pi')$, then $\pi'_v \cong \pi_v \otimes \chi_v \circ \det$ at every place $v$ for some local characters $\chi_v$, by Theorem 7.6.1, but it is not clear that $\pi'$ is a global twist of $\pi$. Ramakrishnan proved that it is, in *Modularity of the Rankin-Selberg L-series, and multiplicity one for SL(2)* (Annals of Mathematics 152, 2000). His proof uses the automorphy of the Rankin-Selberg product $\pi \boxtimes \pi'$ on $GL_4$. With his theorem there is one twist class, the sum has one term, and $m(\sigma) \in \{0, 1\}$. We have stated the result in the form that follows from both papers together, and with the pairing normalized by $\psi$; we have not checked that the normalizations of [LL79] agree with ours in every detail.

The finite-dimensional representations are easy to add: the only one in $L^2_{\mathrm{disc}}$ is the trivial representation, with multiplicity $1$, because $SL_2(\mathbb{A})$ has no other one-dimensional characters trivial on $SL_2(F)$ and the residual spectrum of $SL_2$ consists of the constants.

### Consequences

**Corollary 7.6.9 (multiplicity one without strong multiplicity one).** Let $\pi$ be a cuspidal automorphic representation of $GL_2(\mathbb{A})$.
1. If $\pi$ is not dihedral, then every $\sigma \in \Pi(\pi)$ occurs in $L^2_{\mathrm{disc}}$ with multiplicity $1$.
2. If $\pi$ is dihedral with $X(\pi) = \{1, \eta_E\}$, then $\sigma \in \Pi(\pi)$ occurs if and only if $\prod_v \langle \eta_{E,v}, \sigma_v \rangle_{\psi_v} = 1$. If $\sigma, \sigma' \in \Pi(\pi)$ differ only at one place $v$, where $|\Pi(\pi_v)| = 2$ and $\eta_{E,v} \ne 1$, then exactly one of them occurs.
3. Multiplicity one holds for $SL_2$: $m(\sigma) \le 1$ for every irreducible $\sigma$. Strong multiplicity one fails: there are nonisomorphic $\sigma, \sigma'$ with $m(\sigma) = m(\sigma') = 1$ and $\sigma_v \cong \sigma'_v$ for all but one place $v$. And there are $\sigma$ with $m(\sigma) = 0$ that are isomorphic at all but one place to some $\sigma'$ with $m(\sigma') = 1$.

Lean: not stated yet

*Proof.* Part 1 is the case $X(\pi) = 1$ of Theorem 7.6.8. In part 2 the formula is $m(\sigma) = \frac12 (1 + \langle \eta_E, \sigma \rangle)$. Let $\sigma$ and $\sigma'$ differ only at $v$. The local component $\eta_{E,v} \ne 1$ lies in $X(\pi_v)$, and $|X(\pi_v)| = |\Pi(\pi_v)| = 2$, so $X(\pi_v) = \{1, \eta_{E,v}\}$. The map $\sigma_v \mapsto \langle \cdot, \sigma_v \rangle_{\psi_v}$ is a bijection onto the two characters of this group, so $\langle \eta_{E,v}, \sigma_v \rangle_{\psi_v} = -\langle \eta_{E,v}, \sigma'_v \rangle_{\psi_v}$. So exactly one of $\langle \eta_E, \sigma \rangle$ and $\langle \eta_E, \sigma' \rangle$ is $1$.

For part 3, the first claim is in Theorem 7.6.8. For the second, take a non-dihedral $\pi$ such that $|\Pi(\pi_v)| = 2$ for some $v$, and change $\sigma_v$ only. Example 7.6.11 gives such $\pi$. For the third, take a dihedral $\pi$ with $X(\pi) = \{1, \eta_E\}$, and a place $v$ that is inert in $E$ where $\pi_v$ is unramified. There $\pi_v = \mu \times \mu \eta_{E,v}$ for an unramified $\mu$, as the parameter is induced from the unramified character $\tilde\theta_w$ of $E_w^\times$, which is $\mu \circ N$. So $|\Pi(\pi_v)| = 2$ by Volume 6, Example 3.4.9, and part 2 applies. There are infinitely many such places, by the Chebotarev density theorem. $\square$

The sign condition in part 2 has the same shape as the condition of Proposition 7.1.12 for a family of local conjugacy classes to come from a global class. On the geometric side the classes in a stable class form a torsor under $F^\times / N E^\times$, and a family of local classes is global when a product of signs is $1$. On the spectral side the members of a packet form a torsor under the dual group of $X(\pi)$, and a family of local members is automorphic when a product of signs is $1$. Both conditions come from the same character $\eta_E$ of $F^\times \backslash \mathbb{A}^\times$, and the trace formula exchanges them.

**Remark 7.6.10 (the constants).** The formula of Theorem 7.6.8 is consistent with the coefficient $\frac14$ of Theorem 7.5.6. Consider a dihedral $\pi = \pi(\tilde\theta)$ with $X(\pi) = \{1, \eta_E\}$, and let $\theta$ be the restriction of $\tilde\theta$ to $T_E(\mathbb{A})$. Then $\theta \ne \theta^{-1}$, and both $\theta$ and $\theta^{-1}$ give the global packet $\Pi(\pi)$. In the spectral expansion of the term $\frac14 T^{T_E}(f^E)$ of Section 7.5, these two characters contribute
$$\frac14 \cdot 2 \cdot \prod_v \sum_{\sigma_v \in \Pi(\pi_v)} \epsilon_v(\sigma_v) \Theta_{\sigma_v}(f_v) = \frac12 \sum_{\sigma \in \Pi(\pi)} \langle \eta_E, \sigma \rangle \, \mathrm{tr} \, \sigma(f),$$
if the constants $c_v$ of Theorem 7.3.16 have product $1$ and $\epsilon_v(\sigma_v^0) = 1$, by Proposition 7.6.5. The stable part contributes $\frac12 \sum_{\sigma} \mathrm{tr}\,\sigma(f)$, the term $\chi = 1$. The sum is $\sum_\sigma \frac12 (1 + \langle \eta_E, \sigma \rangle) \, \mathrm{tr}\,\sigma(f)$, which is the formula. If $|X(\pi)| = 4$, then $\pi$ is dihedral with respect to the three quadratic subextensions $E_1, E_2, E_3$ of a biquadratic extension, the characters $\theta_i$ satisfy $\theta_i = \theta_i^{-1}$, each torus contributes once with the coefficient $\frac14$, and the result is $\frac14 (1 + \sum_i \langle \eta_{E_i}, \sigma \rangle)$, again the formula. This is a consistency check, not a proof, since it assumes the stabilization of all the terms and the normalizations.

**Example 7.6.11 (an elliptic curve).** Let $A$ be an elliptic curve over $\mathbb{Q}$ without complex multiplication, and $\pi$ the cuspidal representation of $GL_2(\mathbb{A}_\mathbb{Q})$ attached to $A$ by modularity. It is not dihedral. If it were, the $\ell$-adic Galois representations of $A$ would be induced from a quadratic field, and their images would not be open, which contradicts the open image theorem of Serre for curves without complex multiplication. Let $p \ge 5$ be a prime of good supersingular reduction. Then $a_p = 0$ by the Hasse bound, so the Satake parameters of $\pi_p$ are $\pm \alpha$, and $\pi_p = \mu \times \mu \eta_p$ with $\eta_p$ the unramified quadratic character of $\mathbb{Q}_p^\times$. By Volume 6, Example 3.4.9, $|\Pi(\pi_p)| = 2$. Elkies proved that $A$ has infinitely many supersingular primes, in *The existence of infinitely many supersingular primes for every elliptic curve over Q* (Inventiones Mathematicae 89, 1987). So the global packet $\Pi(\pi)$ is infinite, and by Corollary 7.6.9 all its members occur in $L^2_{\mathrm{disc}}$, each once. Two members that differ at one supersingular prime are automorphic, nonisomorphic, and isomorphic at every other place.

**Remark 7.6.12 (higher rank).** Multiplicity one is special to $SL_2$. Blasius constructed cuspidal representations of $SL_n$, for $n \ge 3$, with multiplicity greater than $1$, in *On multiplicities for SL(n)* (Israel Journal of Mathematics 88, 1994). The source is a phenomenon that Ramakrishnan's theorem excludes for $n = 2$: two cuspidal representations of $GL_n(\mathbb{A})$ that are locally twists of each other at every place but not globally twists. In Arthur's multiplicity formula for general groups, the multiplicity of a representation in a packet is a sum over the global parameters that contain it, and it can exceed $1$ when several parameters contain the same representation.
