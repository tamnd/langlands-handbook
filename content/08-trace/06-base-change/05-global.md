---
title: Global base change
nodes: [LGCH6QCV3P]
sources: [AC89, JL70, LL79]
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## Global base change

Now $F$ is a number field and $E/F$ is a cyclic extension of prime degree $\ell$, with $\mathrm{Gal}(E/F) = \langle \sigma \rangle$. By global class field theory there is a Hecke character $\omega = \omega_{E/F}$ of $\mathbb{A}_F^\times / F^\times N_{E/F}(\mathbb{A}_E^\times)$ of order $\ell$, and the characters of this group are the powers $\omega^i$, $0 \le i < \ell$. Its local component $\omega_v$ is a character of $F_v^\times$ with kernel $N(E_v^\times)$, as in Section 6.4; it is trivial if $v$ splits in $E$, and unramified of order $\ell$ if $v$ is inert and unramified. For a place $v$ of $F$ and an automorphic representation $\Pi = \bigotimes_w \Pi_w$ of $G(\mathbb{A}_E)$ we write $\Pi_v = \bigotimes_{w \mid v} \Pi_w$, a representation of $G(E_v)$ with $E_v = E \otimes_F F_v$.

We use the isobaric sums of Volume 7. For Hecke characters $\theta_1, \theta_2$ of $\mathbb{A}_E^\times / E^\times$ with $\theta_1 \theta_2^{-1}$ unitary, $\theta_1 \boxplus \theta_2$ is the automorphic representation of $G(\mathbb{A}_E)$ whose local components are the induced representations $I(\theta_{1,w}, \theta_{2,w})$; they are irreducible because $\theta_{1,w}\theta_{2,w}^{-1}$ is unitary. It is the representation on a space of Eisenstein series. Every cuspidal automorphic representation of $G(\mathbb{A}_F)$ is the twist of a unitary one by a power of $|\det|$, and base change commutes with this twist, so we may and do assume that the cuspidal representations are unitary.

### The statement

**Definition 6.5.1 (global base change).** Let $\pi$ be a cuspidal automorphic representation of $G(\mathbb{A}_F)$, and let $\Pi$ be an automorphic representation of $G(\mathbb{A}_E)$ that is either cuspidal or an isobaric sum $\theta_1 \boxplus \theta_2$.
1. $\Pi$ is a *weak base change lift* of $\pi$ if $\Pi_v = \mathrm{BC}(\pi_v)$ for almost all places $v$ of $F$ at which $E_v/F_v$ and $\pi_v$ are unramified. By Lemma 6.4.6 and Corollary 6.4.10 this means: if $v$ splits, then $\Pi_w \cong \pi_v$ for each $w \mid v$; if $v$ is inert, then $\Pi_w$ is unramified for the place $w$ above $v$, and its Satake parameters are the $\ell$-th powers of those of $\pi_v$.
2. $\Pi$ is a *base change lift* of $\pi$, and we write $\Pi = \mathrm{BC}(\pi)$, if $\Pi_v = \mathrm{BC}(\pi_v)$ in the sense of Definition 6.4.4 for every place $v$ of $F$.

At the inert places of part 1, the representation $\pi_v$ is a unitary irreducible unramified principal series, so it is not of the form excluded in Corollary 6.4.10: its Satake parameters satisfy $q_v^{-1/2} < |t_i| < q_v^{1/2}$, while the excluded ones have $|t_1 t_2^{-1}| = q_v^{\pm 1}$. The same remark applies at every place: a unitary generic representation is never of the excluded form of Theorem 6.4.12.

**Theorem 6.5.2 (cyclic base change for $GL_2$, Langlands).** Let $E/F$ be a cyclic extension of number fields of prime degree $\ell$, and let $\pi$ be a unitary cuspidal automorphic representation of $GL_2(\mathbb{A}_F)$.
1. There is a base change lift $\Pi = \mathrm{BC}(\pi)$, and it is unique up to isomorphism. It is $\sigma$-stable.
2. $\Pi$ is cuspidal unless $\pi \cong \pi \otimes (\omega \circ \det)$. This happens only if $\ell = 2$ and $\pi = \pi(\theta)$ is the representation attached by Jacquet and Langlands to a Hecke character $\theta$ of $\mathbb{A}_E^\times / E^\times$ with $\theta \ne \theta^\sigma$, and then $\Pi = \theta \boxplus \theta^\sigma$.
3. The central character of $\Pi$ is $\omega_\pi \circ N_{E/F}$.
4. Let $\pi'$ be another cuspidal automorphic representation of $GL_2(\mathbb{A}_F)$. Then $\mathrm{BC}(\pi') \cong \mathrm{BC}(\pi)$ if and only if $\pi' \cong \pi \otimes (\omega^i \circ \det)$ for some $i$.
5. A cuspidal automorphic representation $\Pi$ of $GL_2(\mathbb{A}_E)$ is a base change lift if and only if $\Pi^\sigma \cong \Pi$.

Node: LGCH6QCV3P · Lean: `Langlands.BaseChangeCyclic`

The Lean statement `Langlands.BaseChangeCyclic` is the weak form of the theorem of Arthur and Clozel for $GL_n$ [AC89, Chapter 3]. It asserts that a cuspidal Hecke eigenform on $GL_n$ over $F$ has an isobaric lift $\Pi$ over $E$ such that, at almost all places $w \mid v$, the Satake parameters of $\Pi_w$ are the $f$-th powers of those of $\pi_v$, where $f$ is the residue degree of $w$ over $v$. For $n = 2$ this is the existence in part 1 in the weak sense of Definition 6.5.1, and by Proposition 6.5.5 below the weak form determines $\Pi$. Part 2 uses the theorem of Labesse and Langlands [LL79] that a cuspidal $\pi$ with $\pi \otimes \omega \cong \pi$, for a quadratic $\omega$, comes from a Hecke character of the quadratic extension, as in Jacquet and Langlands [JL70]. For $\ell$ odd the exception in part 2 cannot occur: $\pi \otimes \omega \cong \pi$ gives $\omega_\pi \omega^2 = \omega_\pi$, so $\omega^2 = 1$, which is false since $\omega$ has odd order $\ell > 1$.

The rest of the section explains the proof. Parts 2, 3 and 4 and the uniqueness in part 1 follow from the existence by an argument with $L$-functions, which we give in full. The existence and part 5 come from the comparison of trace formulas. We prove them for the representations that the simple comparison of Theorem 6.3.10 can see, and we explain what more is needed in general.

### $L$-functions

The unramified computation is the following.

**Proposition 6.5.3 (the local $L$-factors of a base change).** Let $v$ be a finite place of $F$ unramified in $E$, and let $\pi_v$ and $\pi'_v$ be irreducible unramified principal series of $G(F_v)$ with lifts $\Pi_v = \mathrm{BC}(\pi_v)$ and $\Pi'_v = \mathrm{BC}(\pi'_v)$. Put $L(s, \Pi_v) = \prod_{w \mid v} L(s, \Pi_w)$, and similarly for the Rankin-Selberg factors. Then
$$L(s, \Pi_v) = \prod_{i=0}^{\ell-1} L(s, \pi_v \otimes \omega_v^i), \qquad L(s, \Pi_v \times \Pi_v'^\vee) = \prod_{i=0}^{\ell-1} L(s, \pi_v \times \pi_v'^\vee \otimes \omega_v^i).$$

Lean: not stated yet

*Proof.* Let $\{t_1, t_2\}$ and $\{t'_1, t'_2\}$ be the Satake parameters of $\pi_v$ and $\pi'_v$, and $q = q_v$. Recall that $L(s, \pi_v) = \prod_j (1 - t_j q^{-s})^{-1}$ and $L(s, \pi_v \times \pi_v'^\vee) = \prod_{j, k} (1 - t_j t_k'^{-1} q^{-s})^{-1}$. If $v$ splits, then $\omega_v = 1$, there are $\ell$ places $w \mid v$, and $\Pi_w \cong \pi_v$ for each of them by Lemma 6.4.6, so both sides are $L(s, \pi_v)^\ell$, or the corresponding product of Rankin-Selberg factors. If $v$ is inert, there is one place $w$ above $v$, with $q_w = q^\ell$, and by Corollary 6.4.10 the parameters of $\Pi_w$ are $t_j^\ell$. So $L(s, \Pi_w) = \prod_j (1 - t_j^\ell q^{-\ell s})^{-1}$. On the other side, $\omega_v$ is unramified and $\zeta = \omega_v(\varpi)$ is a primitive $\ell$-th root of unity, so the parameters of $\pi_v \otimes \omega_v^i$ are $\zeta^i t_j$. The identity $\prod_{i=0}^{\ell-1} (1 - \zeta^i x) = 1 - x^\ell$ with $x = t_j q^{-s}$ gives the first formula. The second is the same computation with $x = t_j t_k'^{-1} q^{-s}$. $\square$

For a finite set $S$ of places of $F$, containing the archimedean places and the places where $E/F$, $\pi$ or $\pi'$ ramify, we write $L^S$ for the partial $L$-function, the product of the local factors over the places of $F$ outside $S$ (on the $E$ side, over the places of $E$ above them). Proposition 6.5.3 gives, for weak base change lifts $\Pi$ and $\Pi'$ of $\pi$ and $\pi'$,
$$L^S(s, \Pi) = \prod_{i=0}^{\ell-1} L^S(s, \pi \otimes \omega^i), \qquad L^S(s, \Pi \times \Pi'^\vee) = \prod_{i=0}^{\ell-1} L^S(s, \pi \times \pi'^\vee \otimes \omega^i). \qquad (6.5.1)$$
The first identity is the automorphic form of the Artin formalism: on the Galois side, $\mathrm{Ind}_{W_E}^{W_F}(\rho|_{W_E}) = \rho \otimes \mathrm{Ind}_{W_E}^{W_F} \mathbf{1} = \bigoplus_i \rho \otimes \omega^i$.

We use the following facts on the Rankin-Selberg $L$-functions, due to Jacquet and Shalika (*On Euler products and the classification of automorphic representations I*, American Journal of Mathematics 103, 1981); for $GL_2$ they go back to Jacquet's work on $GL_2 \times GL_2$.

**Theorem 6.5.4 (the Rankin-Selberg $L$-function at $s = 1$).** Let $\pi$ and $\pi'$ be unitary cuspidal automorphic representations of $GL_n(\mathbb{A}_F)$, and let $S$ be as above. Then $L^S(s, \pi \times \pi'^\vee)$ is meromorphic near $s = 1$. It is holomorphic at $s = 1$ if $\pi' \not\cong \pi$, and it has a simple pole at $s = 1$ if $\pi' \cong \pi$.

Lean: not stated yet

For Hecke characters, the analogous facts are classical: $L^S(s, \chi)$ has a simple pole at $s = 1$ if $\chi = 1$, and it is holomorphic and nonzero at $s = 1$ if $\chi$ is unitary and $\chi \ne 1$.

**Proposition 6.5.5 (uniqueness, cuspidality and fibres).** Let $\pi$ be a unitary cuspidal automorphic representation of $G(\mathbb{A}_F)$, and let $\Pi$ be a weak base change lift of $\pi$.
1. $\Pi$ is unique up to isomorphism among the cuspidal representations and the isobaric sums $\theta_1 \boxplus \theta_2$.
2. $\Pi$ is cuspidal if and only if $\pi \not\cong \pi \otimes \omega$.
3. If $\Pi$ is cuspidal and is also a weak base change lift of a cuspidal $\pi'$, then $\pi' \cong \pi \otimes \omega^i$ for some $i$. Conversely $\Pi$ is a weak base change lift of each $\pi \otimes \omega^i$.
4. The central character of $\Pi$ is $\omega_\pi \circ N_{E/F}$.

Here we write $\pi \otimes \omega$ for $\pi \otimes (\omega \circ \det)$.

Lean: not stated yet

*Proof.* Part 1. Two weak lifts of $\pi$ have isomorphic components at almost all places of $E$: at the places above the split places by Lemma 6.4.6, and at the places above the inert places because an unramified representation is determined by its Satake parameters. So they are isomorphic by Volume 7, Theorem 1.5.10.

Part 2. Apply (6.5.1) with $\pi' = \pi$ and $\Pi' = \Pi$. On the right, the factor $L^S(s, \pi \times \pi^\vee \otimes \omega^i)$ has a simple pole at $s = 1$ if $\pi \otimes \omega^{-i} \cong \pi$, and it is holomorphic at $s = 1$ otherwise, by Theorem 6.5.4. Suppose that $\pi \not\cong \pi \otimes \omega$. Then $\pi \not\cong \pi \otimes \omega^i$ for $0 < i < \ell$, since $\omega^i$ generates the same group as $\omega$. So the right side has at most a simple pole at $s = 1$. If $\Pi = \theta_1 \boxplus \theta_2$, then $L^S(s, \Pi \times \Pi^\vee) = \prod_{j, k} L^S(s, \theta_j \theta_k^{-1})$ has a pole of order at least $2$, from the factors with $j = k$, since the other factors are holomorphic and nonzero at $s = 1$. This is a contradiction, so $\Pi$ is cuspidal. Conversely, suppose that $\pi \cong \pi \otimes \omega$. Then all $\ell$ factors on the right have a simple pole, so the right side has a pole of order $\ell \ge 2$. If $\Pi$ were cuspidal, the left side would have a simple pole, by Theorem 6.5.4. So $\Pi$ is not cuspidal.

Part 3. Apply (6.5.1) with $\Pi' = \Pi$, a weak lift of both $\pi$ and $\pi'$. The left side $L^S(s, \Pi \times \Pi^\vee)$ has a pole at $s = 1$. So some factor $L^S(s, \pi \times \pi'^\vee \otimes \omega^i) = L^S(s, \pi \times (\pi' \otimes \omega^{-i})^\vee)$ has a pole, and $\pi' \otimes \omega^{-i} \cong \pi$ by Theorem 6.5.4. For the converse, $\omega^i \circ N_{E/F} = 1$, so $\mathrm{BC}((\pi \otimes \omega^i)_v) = \mathrm{BC}(\pi_v)$ at every unramified place, by Lemma 6.4.5.

Part 4. At almost all places $w$ of $E$, the central character of $\Pi_w$ is $\omega_{\pi_v} \circ N_{E_w/F_v}$, by Lemma 6.4.5, part 2. Two Hecke characters of $\mathbb{A}_E^\times / E^\times$ that agree at all places outside a finite set $T$ are equal: their quotient is trivial on $E^\times \prod_{w \notin T} E_w^\times$, which is dense in $\mathbb{A}_E^\times$ by the weak approximation theorem. $\square$

So uniqueness and fibres are formal consequences of the $L$-function identity (6.5.1). Only the existence needs the trace formula.

### Existence from the simple comparison

We now prove the existence of the lift, and its converse, for the representations seen by Theorem 6.3.10. Fix two distinct finite places $v_1$ and $v_2$ of $F$ that split in $E$. If $\pi_{v_1}$ is supercuspidal, then $\pi \not\cong \pi \otimes \omega$: if $\ell = 2$ and $\pi = \pi(\theta)$, then at the split place $v_1$ the representation $\pi(\theta)_{v_1}$ is the principal series $I(\theta_{w_1}, \theta_{w_2})$, where $w_1$ and $w_2$ are the places of $E$ above $v_1$.

Let $S$ be a finite set of places of $F$ that contains the archimedean places, the places that ramify in $E$, and $v_1$ and $v_2$. For $v \notin S$, let $\mathcal{H}^E_v$ be the spherical Hecke algebra of $G(E_v)$ for the maximal compact subgroup $K_{E_v}$, and define $b_v : \mathcal{H}^E_v \to \mathcal{H}_v$ by Definition 6.2.5 if $v$ is inert, and by $b_v(\phi_1 \otimes \cdots \otimes \phi_\ell) = \phi_1 * \cdots * \phi_\ell$ if $v$ splits. Then $\phi_v$ and $b_v \phi_v$ match, by Theorem 6.2.6 and Lemma 6.2.3. Let $\mathcal{H}^{E, S} = \bigotimes'_{v \notin S} \mathcal{H}^E_v$, a commutative algebra.

A $\sigma$-stable cuspidal $\Pi$ that is unramified outside $S$ defines a character $\lambda_\Pi$ of $\mathcal{H}^{E,S}$ by $\lambda_\Pi(\otimes_v \phi_v) = \prod_v \mathrm{tr} \, \Pi_v(\phi_v) I_\sigma$, and a cuspidal $\pi$ that is unramified outside $S$ defines a character $\lambda_\pi$ by $\lambda_\pi(\otimes_v \phi_v) = \prod_v \mathrm{tr} \, \pi_v(b_v \phi_v)$. By Example 6.4.11 and Lemma 6.4.6, $\lambda_\Pi = \lambda_\pi$ if and only if $\Pi$ is a weak lift of $\pi$, with the possible exception of the places of $S$. The character $\lambda_\Pi$ determines $\Pi_w$ for every place $w$ of $E$ outside $S$: at an inert place, $\mathcal{H}^E_v$ acts on the line of spherical vectors through the Satake parameters of $\Pi_w$, and at a split place, $\mathrm{tr} \, \pi_0(\phi_1 * \cdots * \phi_\ell)$ for all spherical $\phi_i$ determines $\pi_0$.

**Lemma 6.5.6 (the comparison for one eigencharacter).** Let $\phi_S = \bigotimes_{v \in S} \phi_v$ and $f_S = \bigotimes_{v \in S} f_v$ be matching functions, with $\phi_{v_1}$ and $\phi_{v_2}$ constructed from a cuspidal $f_{v_1}$ and an elliptic $f_{v_2}$ by Lemma 6.3.6. Then for every character $\lambda$ of $\mathcal{H}^{E,S}$,
$$\ell \sum_{\lambda_\Pi = \lambda} \mathrm{tr} \, \Pi_S(\phi_S) I_\sigma = \sum_{\lambda_\pi = \lambda} \mathrm{tr} \, \pi_S(f_S),$$
the sums over the $\sigma$-stable cuspidal $\Pi$ and the cuspidal $\pi$ that are unramified outside $S$, with central characters trivial on $A^+$.

Lean: not stated yet

*Sketch of proof.* For $\phi^S \in \mathcal{H}^{E,S}$, the functions $\phi_S \otimes \phi^S$ and $f_S \otimes b(\phi^S)$ match, with $b = \bigotimes_v b_v$. Theorem 6.3.10 gives
$$\ell \sum_\Pi \mathrm{tr} \, \Pi_S(\phi_S) I_\sigma \, \lambda_\Pi(\phi^S) = \sum_\pi \mathrm{tr} \, \pi_S(f_S) \, \lambda_\pi(\phi^S)$$
for all $\phi^S$, where only the representations unramified outside $S$ contribute. The functions $\lambda \mapsto \lambda(\phi^S)$ separate the characters that occur, and the argument of Lemma 2.5.5 with the theorem of Stone and Weierstrass separates the terms. $\square$

**Proposition 6.5.7 (existence in the simple case).** Let $v_1$ and $v_2$ be distinct finite places of $F$ that split in $E$.
1. Let $\pi$ be a unitary cuspidal automorphic representation of $G(\mathbb{A}_F)$ with $\pi_{v_1}$ and $\pi_{v_2}$ supercuspidal. Then $\pi$ has a weak base change lift $\Pi$, and $\Pi$ is cuspidal and $\sigma$-stable.
2. Let $\Pi$ be a $\sigma$-stable cuspidal automorphic representation of $G(\mathbb{A}_E)$ such that $\Pi_w$ is supercuspidal for the places $w$ above $v_1$ and $v_2$. Then $\Pi$ is a weak base change lift of a cuspidal $\pi$.
3. In both cases, let $S$ be as above and such that $\pi$ and $\Pi$ are unramified outside $S$. Then for all matching $\phi_S$ and $f_S$ as in Lemma 6.5.6,
$$\mathrm{tr} \, \Pi_S(\phi_S) I_\sigma = \mathrm{tr} \, \pi_S(f_S).$$

Lean: not stated yet

*Proof.* We may twist $\pi$ and $\Pi$ so that their central characters are trivial on $A^+$; this changes nothing, since $A^+$ consists of $\sigma$-invariant central elements and the twist commutes with base change.

Part 1. Take $S$ as above with $\pi$ unramified outside $S$, and $\lambda = \lambda_\pi$ in Lemma 6.5.6. We first determine the right side. If $\lambda_{\pi'} = \lambda_\pi$, then $\mathrm{BC}(\pi'_v) = \mathrm{BC}(\pi_v)$ for all $v \notin S$. By Proposition 6.5.3, the partial $L$-functions $\prod_i L^S(s, \pi \times \pi'^\vee \otimes \omega^i)$ and $\prod_i L^S(s, \pi \times \pi^\vee \otimes \omega^i)$ have the same local factors outside $S$, since these depend only on the lifts. The second has a pole at $s = 1$, so the first has one, and $\pi' \cong \pi \otimes \omega^i$ by Theorem 6.5.4. Conversely each $\pi \otimes \omega^i$ has $\lambda_{\pi \otimes \omega^i} = \lambda_\pi$. These $\ell$ representations are distinct, since $\pi \not\cong \pi \otimes \omega$. As explained after Theorem 6.3.10, they have the same trace $\mathrm{tr} \, \pi_S(f_S)$ at a transfer $f_S$. So the right side of Lemma 6.5.6 is $\ell \, \mathrm{tr} \, \pi_S(f_S)$.

Next we choose $f_S$ with $\mathrm{tr} \, \pi_S(f_S) \ne 0$. At $v_1$ take a matrix coefficient of $\pi_{v_1}^\vee$, which is cuspidal by Lemma 2.3.2 (the proof applies to $GL_2$ modulo $A^+$) and has nonzero trace on $\pi_{v_1}$. At $v_2$ take an elliptic function with nonzero trace on $\pi_{v_2}$; it exists because the character of a supercuspidal representation does not vanish on the elliptic set, by the orthogonality relations for the characters of discrete series. At the other split places of $S$ every function is a transfer. At a place $v \in S$ that does not split, the traces $\mathrm{tr} \, \pi_v(f_v)$ at transfers are the integrals of the character of $\pi_v$ against the orbital integrals on the regular norms, by the Weyl integration formula, and the character of $\pi_v$ does not vanish on the regular norms. For a principal series this follows from Lemma 6.4.7, since the character is $2|D(\gamma)|^{-1/2}$ on the regular elements of $T(F_v)$ near $1$, and these are norms. For a discrete series it follows from the orthogonality relations on the elliptic set, since the elliptic $\gamma$ with $\omega_v(\det \gamma) = 1$ are norms by Proposition 6.1.8. The twisted orbital integrals of the functions $\phi_v$, restricted to the $\sigma$-regular classes, give all smooth functions with compact support on the regular norms, by the local isomorphism property of the norm used in the proof of Theorem 6.2.4. So we can choose $\phi_v$ whose transfer $f_v$ has $\mathrm{tr} \, \pi_v(f_v) \ne 0$.

With these choices, the left side of Lemma 6.5.6 is not zero, so there is a $\sigma$-stable cuspidal $\Pi$ with $\lambda_\Pi = \lambda_\pi$, which is a weak lift of $\pi$. By the remark before Lemma 6.5.6, $\lambda_\Pi$ determines $\Pi_w$ at almost all $w$, so by strong multiplicity one (Volume 7, Theorem 1.5.6), $\Pi$ is the only term on the left. This gives $\ell \, \mathrm{tr} \, \Pi_S(\phi_S) I_\sigma = \ell \, \mathrm{tr} \, \pi_S(f_S)$ for the chosen $f_S$, and by the same argument for all $f_S$ as in Lemma 6.5.6. This is part 3 for $\pi$.

Part 2. Take $\lambda = \lambda_\Pi$. By strong multiplicity one, $\Pi$ is the only term on the left of Lemma 6.5.6. Choose $\phi_S$ with $\mathrm{tr} \, \Pi_S(\phi_S) I_\sigma \ne 0$: at $v_1$ and $v_2$, $\Pi_{v_i} = \pi_0 \otimes \cdots \otimes \pi_0$ with $\pi_0$ supercuspidal, and Lemma 6.3.4 reduces the twisted trace to the trace of $\pi_0$, which we make nonzero as in part 1; at the other places the twisted trace is a nonzero distribution, since $\Pi_v(\phi_v)$ can be any finite rank operator on the smooth vectors. Then the right side is not zero, so some cuspidal $\pi$ has $\lambda_\pi = \lambda_\Pi$, and $\Pi$ is a weak lift of $\pi$. $\square$

Part 3 of Proposition 6.5.7 holds for all matching functions at the places of $S$. A standard argument, which varies the function at one place of $S$ while the others are fixed, turns it into local identities: for each $v \in S$ there is a constant $c_v$ with $\mathrm{tr} \, \Pi_v(\phi_v) I_\sigma = c_v \, \mathrm{tr} \, \pi_v(f_v)$ for all matching $\phi_v$ and $f_v$, and $\prod_{v \in S} c_v = 1$. If the local lift of $\pi_v$ is already known, as for the principal series (Proposition 6.4.9) and at the split places (Lemma 6.4.6), then the linear independence of twisted characters gives $\Pi_v \cong \mathrm{BC}(\pi_v)$ and $c_v = 1$.

**Remark 6.5.8 (local base change from global base change).** This is how Langlands proves the local theorem for a supercuspidal representation $\tau$ of $G(F_u)$, for a local extension $E_u/F_u$ that does not split. One chooses a number field $F$ with a place $u$ that gives $F_u$, and a cyclic extension $E/F$ of degree $\ell$ that gives $E_u$ at $u$ and splits at the archimedean places, by the theorem of Grunwald and Wang. One chooses a cuspidal $\pi$ with $\pi_u \cong \tau$, supercuspidal at two split places $v_1$ and $v_2$, and a principal series at the other places of $S$, by the simple trace formula of Chapter 2 with suitable test functions. Then $c_v = 1$ for all $v \in S$ except $u$, so $c_u = 1$, and $\Pi_u$ is a base change lift of $\tau$. The details, in particular the choice of $\pi$ with prescribed components, are in Langlands's book and, for $GL_n$, in [AC89, Chapter 3].

### The general case

Proposition 6.5.7 proves Theorem 6.5.2, parts 1 and 5, for the $\pi$ and $\Pi$ that are supercuspidal at places above two split places of $F$, once the local identities at the places of $S$ are known: parts 2, 3 and 4 then follow from Proposition 6.5.5, and the strong lift follows from the local identities. The representations that are not supercuspidal at two split places, which include all those attached to holomorphic modular forms of level $\Gamma_0(N)$ with $N$ squarefree and coprime to the discriminant of $E$, need the full comparison of Remark 6.3.11. Langlands carried it out for $GL_2$, and Arthur and Clozel for $GL_n$ [AC89, Chapters 2 and 3]. The main new points are these.

1. The identity terms and the other terms with central norm: by Proposition 6.1.10 the classes with central norm $a \in F^\times$ are governed by the cyclic algebra $(E/F, \sigma, a)$, and their twisted orbital integrals must be compared with the identity terms $\mathrm{vol} \cdot f(a)$ of $G(F)$.
2. The weighted orbital integrals of the hyperbolic and unipotent terms, which need a twisted form of the splitting formula and a fundamental lemma for weighted orbital integrals at the unramified places.
3. The continuous spectrum. As in Remark 6.3.11, the $\sigma$-stable Eisenstein series of $G(\mathbb{A}_E)$ come from pairs $(\theta_1, \theta_2)$. When $\ell = 2$ and $\theta_2 = \theta_1^\sigma \ne \theta_1$, they produce a discrete term on the $E$ side, which matches the cuspidal representation $\pi(\theta_1)$ of $G(\mathbb{A}_F)$. This is the source of part 2 of Theorem 6.5.2 inside the trace formula.

Once the full identity of trace formulas is established, the separation of Lemma 6.5.6 and the argument of Proposition 6.5.7 apply to every cuspidal $\pi$ and every $\sigma$-stable cuspidal $\Pi$.

### Examples and consequences

**Corollary 6.5.9 (the $L$-function of a base change).** Let $\Pi = \mathrm{BC}(\pi)$ be cuspidal. Then $L^S(s, \Pi) = \prod_{i=0}^{\ell-1} L^S(s, \pi \otimes \omega^i)$, and the same holds for the completed $L$-functions if the local identities of Theorem 6.4.16 are used at the places of $S$. In particular each $L^S(s, \pi \otimes \omega^i)$ divides $L^S(s, \Pi)$ in the sense that the quotient is a product of entire $L$-functions.

Lean: not stated yet

*Proof.* The first identity is (6.5.1). At the places of $S$, $L(s, \Pi_v) = L(s, \mathrm{rec}_{E_v}(\Pi_v)) = L(s, \mathrm{Ind}_{W_{E_v}}^{W_{F_v}} \mathrm{rec}_{F_v}(\pi_v)|_{W_{E_v}}) = \prod_i L(s, \pi_v \otimes \omega_v^i)$ by Theorem 6.4.16, the inductivity of local $L$-factors, and $\mathrm{Ind}(\rho|_{W_{E_v}}) = \bigoplus_i \rho \otimes \omega_v^i$. The last assertion holds because each $L(s, \pi \otimes \omega^i)$ is entire, $\pi \otimes \omega^i$ being cuspidal. $\square$

**Example 6.5.10 (dihedral forms).** Let $\ell = 2$, let $K$ be a quadratic extension of $F$ different from $E$, and let $\chi$ be a Hecke character of $K$ with $\chi \ne \chi^\tau$, where $\tau$ generates $\mathrm{Gal}(K/F)$. Let $\pi = \pi(\chi)$ be the cuspidal representation of $G(\mathbb{A}_F)$ attached to $\chi$ by Jacquet and Langlands [JL70]. Put $L = KE$, a biquadratic extension of $F$, and $\chi_L = \chi \circ N_{L/K}$, a Hecke character of $L$. Then $\mathrm{BC}(\pi) = \pi(\chi_L)$, the representation of $G(\mathbb{A}_E)$ attached to $\chi_L$ and the quadratic extension $L/E$, provided $\chi_L \ne \chi_L^{\tau'}$, where $\tau'$ generates $\mathrm{Gal}(L/E)$; otherwise $\mathrm{BC}(\pi)$ is an isobaric sum. On the Galois side this is Mackey's formula $(\mathrm{Ind}_{W_K}^{W_F} \chi)|_{W_E} = \mathrm{Ind}_{W_L}^{W_E} (\chi|_{W_L})$, which holds because $W_F = W_K W_E$, as $K \cap E = F$. To prove the automorphic statement, compare Satake parameters at the unramified places with Proposition 6.5.3, and apply Volume 7, Theorem 1.5.10. If $\pi$ comes from a holomorphic newform with complex multiplication by an imaginary quadratic $K$ and $E$ is a real quadratic field, this describes the Hilbert modular form over $E$ attached to the base change.

**Example 6.5.11 (the exceptional case).** Let $\ell = 2$ and let $\theta$ be a Hecke character of $E$ with $\theta \ne \theta^\sigma$. Then $\pi = \pi(\theta)$ is cuspidal, $\pi \otimes \omega \cong \pi$, and $\mathrm{BC}(\pi) = \theta \boxplus \theta^\sigma$. At an inert unramified place $v$ with $\theta_w$ unramified, $\pi_v = I(\mu, \mu\omega_v)$ with $\mu(\varpi)^2 = \theta_w(\varpi)$, whose lift is $I(\mu \circ N, \mu \circ N)$, with Satake parameters $\{\theta_w(\varpi), \theta_w(\varpi)\}$, which are those of $I(\theta_w, \theta^\sigma_w)$. At a split place $v$, with $w_1$ and $w_2$ above $v$, $\pi_v = I(\theta_{w_1}, \theta_{w_2})$, as noted before Lemma 6.5.6, and $\Pi_{w_1} = I(\theta_{w_1}, \theta_{w_2})$, $\Pi_{w_2} = I(\theta_{w_2}, \theta_{w_1})$, as Lemma 6.4.6 requires. The lift is not cuspidal, in accordance with Proposition 6.5.5, part 2. The fibre of $\pi$ is $\{\pi\}$, one element instead of two.

**Remark 6.5.12 (history and generalizations).** For $\ell = 2$, $F = \mathbb{Q}$ and $E$ real quadratic, the lifting of Doi and Naganuma from elliptic modular forms to Hilbert modular forms over $E$ is an early case of base change, found with theta series. Saito proved base change for holomorphic modular forms and cyclic extensions of totally real fields with a twisted trace formula for Hecke operators (*Automorphic forms and algebraic extensions of number fields*, Lectures in Mathematics 8, Kinokuniya, 1975). Shintani gave a representation theoretic form of the twisted trace formula and of the local character identities (*On liftings of holomorphic cusp forms*, Proceedings of Symposia in Pure Mathematics 33, part 2, 1979). Langlands put these ideas in the adelic setting of this chapter and proved Theorem 6.5.2 for all cyclic $E/F$ of prime degree. Arthur and Clozel extended the theory to $GL_n$ [AC89]. For a solvable Galois extension $E/F$ one applies base change along a chain of cyclic extensions of prime degree. In Section 6.6 this is used for the extensions cut out by the tetrahedral and octahedral groups.
