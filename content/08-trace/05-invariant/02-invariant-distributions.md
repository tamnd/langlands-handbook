---
title: Invariant distributions
nodes: []
sources: [AC89]
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## Invariant distributions

This section constructs the invariant distributions $I_M(\gamma, f)$ of Arthur. The construction is local: it takes place on $G(F_S)$ for a finite set $S$ of places. It needs three ingredients. The first is the invariant Fourier transform $f \mapsto f_G$ and a description of its image, the trace Paley-Wiener theorem. The second is the map $\phi_M$, which sends $f$ to its weighted characters, viewed as an invariant object on the Levi subgroup $M$. The third is the variance formula for $\phi_M$, which has the same shape as Proposition 5.1.5. Given these, the invariance of $I_M(\gamma, f)$ is a formal consequence, and we prove it. We then state the splitting and descent formulas for $I_M(\gamma, f)$, and we derive from them the vanishing results that lead to the simple trace formula.

Throughout, $S$ is a finite set of places of $F$, and we use the notation of Section 5.1. All Levi subgroups and parabolic subgroups are defined over $F$ and contain $M_0$. The arguments work equally well for a connected reductive group over a single local field, with $S$ consisting of one place.

### The invariant Fourier transform

Let $\Pi_{\mathrm{temp}}(G(F_S))$ be the set of equivalence classes of irreducible tempered representations of $G(F_S)$. Such a representation is a tensor product $\pi = \bigotimes_{v \in S} \pi_v$ of irreducible tempered representations of the groups $G(F_v)$.

**Definition 5.2.1 (the invariant Fourier transform).** For $f \in \mathcal{H}(G(F_S))$ let $f_G$ be the function
$$f_G(\pi) = \mathrm{tr} \, \pi(f), \qquad \pi \in \Pi_{\mathrm{temp}}(G(F_S)).$$
Let $\mathcal{I}(G(F_S))$ be the space of functions on $\Pi_{\mathrm{temp}}(G(F_S))$ of this form. The map $f \mapsto f_G$ is the *invariant Fourier transform*. A linear form $\Theta$ on $\mathcal{H}(G(F_S))$ is *supported on characters* if $\Theta(f) = \hat \Theta(f_G)$ for a linear form $\hat \Theta$ on $\mathcal{I}(G(F_S))$.

The map $f \mapsto f_G$ is a projection of $\mathcal{H}(G(F_S))$ onto a space of invariant objects. For each $y$ we have $(f^y)_G = f_G$, since $\pi(f^y) = \pi(y)^{-1} \pi(f) \pi(y)$. So every linear form that is supported on characters is invariant. The converse is a deep theorem, discussed below. The value $f_G(\gamma)$ of Definition 5.1.4 at a regular semisimple element $\gamma$ is also determined by $f_G$ as a function on $\Pi_{\mathrm{temp}}(G(F_S))$, by the same theorem, so the notation is consistent. For $G = PGL_2$ and a place $v$, the value of $f_G$ on the induced representation $I_v(\mu_v, s)$ is the Mellin transform of $f_{v, B}$, by the local form of Lemma 3.5.1, and the value at $m(a)$ is $|1 - a|_v |a|_v^{-1/2}$ times the orbital integral, which is $f_{v, B}(a)$ by Proposition 5.1.7.

The image $\mathcal{I}(G(F_S))$ is described by the trace Paley-Wiener theorem. We state it for a single nonarchimedean place, where the statement is simplest. Let $F_v$ be a $p$-adic field, and let $\mathcal{R}(G(F_v))$ be the Grothendieck group of the category of smooth representations of finite length. For a Levi subgroup $M$, a parabolic subgroup $P \in \mathcal{P}(M)$ and an irreducible smooth representation $\sigma$ of $M(F_v)$, let $X(M)$ be the complex torus of unramified characters of $M(F_v)$, and let $i_P^G(\sigma \otimes \chi)$ be the normalized parabolic induction.

**Theorem 5.2.2 (trace Paley-Wiener theorem).** Let $F_v$ be a $p$-adic field. A linear form $\Phi$ on $\mathcal{R}(G(F_v))$ is of the form $\Phi(\pi) = \mathrm{tr} \, \pi(f)$ for some $f \in \mathcal{H}(G(F_v))$ if and only if the following two conditions hold.
1. There is a compact open subgroup $K_1$ such that $\Phi(\pi) = 0$ for every irreducible $\pi$ without nonzero $K_1$-fixed vectors.
2. For every Levi subgroup $M$, every $P \in \mathcal{P}(M)$ and every irreducible $\sigma$ of $M(F_v)$, the function $\chi \mapsto \Phi(i_P^G(\sigma \otimes \chi))$ is a regular function on the algebraic variety $X(M)$.

Lean: not stated yet

This is the theorem of Bernstein, Deligne and Kazhdan, *Trace Paley-Wiener theorem for reductive p-adic groups*, Journal d'Analyse Mathématique 47 (1986). For a real or complex place, the analogue is the theorem of Clozel and Delorme, *Le théorème de Paley-Wiener invariant pour les groupes de Lie réductifs*, Inventiones Mathematicae 77 (1984), with a second part in Annales Scientifiques de l'École Normale Supérieure 23 (1990). There the condition is that the function of the continuous parameter $\lambda \in \mathfrak{a}_{M, \mathbb{C}}^*$ be an entire function of Paley-Wiener type, with finitely many $K_v$-types. In both cases, the theorem implies that $\mathcal{I}(G(F_S))$ can be described as a space of functions on tempered representations: a function on $\Pi_{\mathrm{temp}}(G(F_S))$ lies in $\mathcal{I}(G(F_S))$ if and only if its extension, by analytic continuation in the induction parameters to the standard representations of the Langlands classification, satisfies the conditions of the theorem. Arthur uses this form; see Arthur, *The invariant trace formula I. Local theory*, Journal of the American Mathematical Society 1 (1988), and the section of Arthur's notes on the invariant trace formula.

The second deep input is the density theorem.

**Theorem 5.2.3 (density).** Let $f \in \mathcal{H}(G(F_S))$. The following conditions are equivalent.
1. $f_G(\pi) = 0$ for every $\pi \in \Pi_{\mathrm{temp}}(G(F_S))$.
2. $f_G(\gamma) = 0$ for every regular semisimple $\gamma \in G(F_S)$.
3. $\Theta(f) = 0$ for every invariant linear form $\Theta$ on $\mathcal{H}(G(F_S))$.

In particular every invariant linear form on $\mathcal{H}(G(F_S))$ is supported on characters.

Lean: not stated yet

The implications $3 \Rightarrow 1$ and $3 \Rightarrow 2$ are trivial. The implication $2 \Rightarrow 1$ follows from the Weyl integration formula and the theorem of Harish-Chandra that the character of an irreducible admissible representation is a locally integrable function, smooth on the regular set. The implication $1 \Rightarrow 3$ for $p$-adic groups is the density theorem of Kazhdan, *Cuspidal geometry of p-adic groups*, Journal d'Analyse Mathématique 47 (1986). For real groups it is a theorem of Bouaziz. Arthur's notes state the theorem in the section on the invariant trace formula. Theorem 5.2.3 is what makes Definition 5.2.1 a good definition: it says that $\mathcal{I}(G(F_S))$ is the space of all invariant objects attached to $\mathcal{H}(G(F_S))$, so that we lose nothing by passing from $f$ to $f_G$.

### Weighted characters

Let $M \in \mathcal{L}$ and $P \in \mathcal{P}(M)$. For an irreducible representation $\pi$ of $M(F_S)$ and $\lambda \in \mathfrak{a}_{M, \mathbb{C}}^*$, let $\pi_\lambda(m) = \pi(m) e^{\lambda(H_M(m))}$, and let $\mathcal{I}_P(\pi_\lambda)$ be the induced representation of $G(F_S)$, realized in the compact picture on a space $\mathcal{H}_P(\pi)$ of functions on $K_S$ that does not depend on $\lambda$. For $P, Q \in \mathcal{P}(M)$ let $J_{Q|P}(\pi_\lambda) : \mathcal{H}_P(\pi) \to \mathcal{H}_Q(\pi)$ be the standard intertwining operator,
$$(J_{Q|P}(\pi_\lambda) \phi)_\lambda(x) = \int_{N_Q(F_S) \cap N_P(F_S) \backslash N_Q(F_S)} \phi_\lambda(n x) \, dn,$$
defined by the convergent integral for $\mathrm{Re}(\lambda)$ in a cone and by meromorphic continuation in general. This is the local analogue of the operator $M(s)$ of Chapter 3.

Arthur proves that there are meromorphic scalar functions $r_{Q|P}(\pi_\lambda)$ such that the normalized operators
$$R_{Q|P}(\pi_\lambda) = r_{Q|P}(\pi_\lambda)^{-1} J_{Q|P}(\pi_\lambda)$$
have the following properties: $R_{P''|P}(\pi_\lambda) = R_{P''|P'}(\pi_\lambda) R_{P'|P}(\pi_\lambda)$ for $P, P', P'' \in \mathcal{P}(M)$; $R_{Q|P}(\pi_\lambda)$ is unitary for $\pi$ unitary and $\lambda \in i \mathfrak{a}_M^*$; it is holomorphic for $\pi$ tempered and $\mathrm{Re}(\lambda)$ in the closure of the positive chamber of $P$; it is compatible with induction in stages and with conjugation; and at a $p$-adic place, for $K_v$ hyperspecial and $\pi$ unramified, it fixes the $K_v$-spherical vector. This is the theorem of Arthur, *Intertwining operators and residues I. Weighted characters*, Journal of Functional Analysis 84 (1989). For $GL_n$ the normalizing factors are ratios of Rankin-Selberg $L$-functions and epsilon factors, as in Proposition 3.6.3, part 1. For $PGL_2$ the local factor is $r(\mu_v, s) = L(2s, \mu_v^2) / (L(1 + 2s, \mu_v^2) \varepsilon(2s, \mu_v^2, \psi_v))$, and $R_{\bar B|B}$ is the operator $R_v(\mu_v, s)$ of Proposition 3.6.3.

Fix $\pi$ and $\lambda$ with $\lambda \in i \mathfrak{a}_M^*$. For $Q \in \mathcal{P}(M)$ and $\Lambda \in i \mathfrak{a}_M^*$ put
$$\mathcal{R}_Q(\Lambda, \pi_\lambda, P) = R_{Q|P}(\pi_\lambda)^{-1} R_{Q|P}(\pi_{\lambda + \Lambda}).$$
This is a $(G, M)$-family of operators on $\mathcal{H}_P(\pi)$: the compatibility condition of Chapter 4 for adjacent $Q$ and $Q'$ follows from the multiplicativity and from the fact that $R_{Q'|Q}(\pi_\lambda)$ depends only on the projection of $\lambda$ onto the line orthogonal to the common wall. Let $\mathcal{R}_M(\pi_\lambda, P)$ be its value at $M$.

**Definition 5.2.4 (weighted characters and the map $\phi_M$).** Let $\pi$ be an irreducible tempered representation of $M(F_S)$, and let $f \in \mathcal{H}(G(F_S))$.
1. The *weighted character* of $f$ at $\pi$ is
$$J_M(\pi, f) = \mathrm{tr}\big( \mathcal{R}_M(\pi, P) \, \mathcal{I}_P(\pi, f) \big).$$
It does not depend on $P \in \mathcal{P}(M)$.
2. For $X \in \mathfrak{a}_{M, S} = H_M(M(F_S))$ put
$$\phi_M(f)(\pi, X) = \int_{i \mathfrak{a}_{M, S}^\vee} J_M(\pi_\lambda, f) \, e^{-\lambda(X)} \, d\lambda,$$
where $i \mathfrak{a}_{M, S}^\vee$ is the dual group of $\mathfrak{a}_{M, S}$, a quotient of $i \mathfrak{a}_M^*$, and the measure is the dual Haar measure.

For $M = G$ the operator $\mathcal{R}_G$ is the identity, $J_G(\pi, f) = \mathrm{tr} \, \pi(f) = f_G(\pi)$, and $\phi_G(f)(\pi, X)$ is the part of $f_G$ that lives on the fibre $H_G = X$. The weighted character $J_M(\pi, f)$ is not invariant in $f$, for the reason of Remark 5.1.9. The function $\phi_M(f)$ is a function on $\Pi_{\mathrm{temp}}(M(F_S)) \times \mathfrak{a}_{M, S}$, which we view as a family of functions on the tempered representations of the groups $M(F_S)^X = \{m : H_M(m) = X\}$. Its dependence on $\pi$ is through the characters of $M(F_S)$, so it is an invariant object on $M$. Arthur's point is that $\phi_M(f)$ has the same formal variance as the weighted orbital integrals.

For $Q \in \mathcal{F}(M)$ and $y \in G(F_S)$, the function $f_{Q, y}$ of Section 5.1 is a smooth function on $M_Q(F_S)$, but in general it is not $K_S$-finite. The definitions above extend to such functions, since all the operators involved are of trace class. With this understood, we write $\phi_M^{M_Q}$ for the map $\phi_M$ of the group $M_Q$.

**Proposition 5.2.5 (variance of weighted characters).** For $f \in \mathcal{H}(G(F_S))$, $y \in G(F_S)$ and $\pi$ an irreducible tempered representation of $M(F_S)$,
$$J_M(\pi, f^y) = \sum_{Q \in \mathcal{F}(M)} J_M^{M_Q}(\pi, f_{Q, y}), \qquad \phi_M(f^y) = \sum_{Q \in \mathcal{F}(M)} \phi_M^{M_Q}(f_{Q, y}).$$

Lean: not stated yet

*Sketch of proof.* The second formula follows from the first by the Fourier transform in $\lambda$. For the first, we have $\mathcal{I}_P(\pi_\lambda, f^y) = \mathcal{I}_P(\pi_\lambda, y)^{-1} \mathcal{I}_P(\pi_\lambda, f) \mathcal{I}_P(\pi_\lambda, y)$. In the compact picture, $\mathcal{I}_P(\pi_{\lambda + \Lambda}, y) = e_P(\Lambda, y) \, \mathcal{I}_P(\pi_\lambda, y)$, where $e_P(\Lambda, y)$ is the operator of multiplication by the function $k \mapsto e^{\Lambda(H_P(k y))}$, up to the order of the factors, which is fixed by a short computation. Since $R_{Q|P}(\pi_{\lambda + \Lambda})$ intertwines $\mathcal{I}_P(\pi_{\lambda + \Lambda})$ with $\mathcal{I}_Q(\pi_{\lambda + \Lambda})$, conjugation by $\mathcal{I}_P(\pi_\lambda, y)$ transforms the $(G, M)$-family $\mathcal{R}_Q(\Lambda, \pi_\lambda, P)$ into a product of the family $\mathcal{R}_Q(\Lambda, \pi_\lambda, P)$ with the families built from the multiplication operators $e_Q(\Lambda, y)$. The product formula for $(G, M)$-families then gives a sum over $Q \in \mathcal{F}(M)$. The term of $Q$ is a weighted character of $M_Q$, with the weight $u_Q'(k, y)$ attached to the multiplication operators, applied to the representation of $M_Q(F_S)$ that is obtained by inducing in stages. Unwinding the induction in stages, this term is $J_M^{M_Q}(\pi, f_{Q, y})$. The details are in Arthur's notes, in the sections on the invariant trace formula, and in Arthur, *The trace formula in invariant form*, Annals of Mathematics 114 (1981). $\square$

For $G = PGL_2$, $M = T$ and a single place, the operator $\mathcal{R}_T$ is $-R(s)^{-1} R'(s)$ up to a positive constant, and the proposition reduces to the identity $\phi_T(f^y) = \phi_T(f) + \text{(Mellin transforms of } f_{B, y} \text{ and its reflection)}$. Section 5.4 proves this case completely, starting from the conjugation identity for the operators $R(s)$.

### Why the Schwartz space enters

The definition of $I_M(\gamma, f)$ below applies invariant distributions on $L(F_S)$ to the functions $\phi_L(f)$. This would be simple if $\phi_L(f)$ lay in $\mathcal{I}(L(F_S))$, but it does not. The weighted characters $J_M(\pi_\lambda, f)$ are not entire functions of $\lambda$ of Paley-Wiener type: they are built from the logarithmic derivatives of the normalized intertwining operators, which are rational functions of $q_v^{-\lambda}$ at $p$-adic places, with poles off the imaginary axis. So the inverse Fourier transform in $\lambda$ does not have compact support in $X$.

**Example 5.2.6 (the Iwahori function for $PGL_2$).** Let $F_v$ be a $p$-adic field with residue field of order $q$ and uniformizer $\varpi$, let $G = PGL_2$, and let $e_{\mathrm{Iw}}$ be the characteristic function of the Iwahori subgroup $\mathrm{Iw} \subset K_v$, divided by its volume. Then $\mathcal{I}_B(\mu, s, e_{\mathrm{Iw}})$ is zero unless $\mu$ is unramified, and in that case it is the orthogonal projection onto the two-dimensional space of $\mathrm{Iw}$-fixed vectors. This space is the sum of the line of the spherical vector and a line on which $K_v$ acts through the Steinberg representation of $PGL_2(\mathbb{F}_q)$. Section 5.4 computes that the normalized operator $R(\mu, s)$ acts on the first line by $1$ and on the second by
$$r(z) = \frac{z - q^{-1}}{1 - q^{-1} z}, \qquad z = \mu(\varpi)^2 q^{-2s}.$$
So the weighted character $J_T(\mu_s, e_{\mathrm{Iw}})$ is, up to a positive constant, the function $-r^{-1} \, dr/ds$. For $|z| = 1$,
$$-\frac{1}{r} \frac{dr}{ds} = 2 \log q \sum_{n \in \mathbb{Z}} q^{-|n|} z^n.$$
The coefficient of $z^n = (\mu |\cdot|^s)(\varpi^{2n})$ is $2 q^{-|n|} \log q$. The map $\phi_T$ is the inverse Fourier transform in $s$, so $\phi_T(e_{\mathrm{Iw}})$, viewed as a function on $T(F_v) = F_v^\times$, is up to the same constant the function on $F_v^\times$ equal to $2 q^{-|n|} \log q / \mathrm{vol}(\mathcal{O}_v^\times)$ on $\varpi^{2n} \mathcal{O}_v^\times$ and to $0$ on the odd valuations. It is not compactly supported, but it decays exponentially in $|n|$.

The example is typical. Arthur's solution is to enlarge the spaces of test functions. Let $\mathcal{H}_{\mathrm{ac}}(G(F_S))$ be the space of functions $f$ on $G(F_S)$ such that $b(H_G(x)) f(x)$ lies in $\mathcal{H}(G(F_S))$ for every $b \in C_c^\infty(\mathfrak{a}_{G, S})$, and let $\mathcal{I}_{\mathrm{ac}}(G(F_S))$ be the analogous space of functions on $\Pi_{\mathrm{temp}}(G(F_S)) \times \mathfrak{a}_{G, S}$. These are the *almost compactly supported* functions: the support may be noncompact only in the direction of $\mathfrak{a}_{G, S}$. The definitions of $f_G$ and of $\phi_M$ extend to $\mathcal{H}_{\mathrm{ac}}(G(F_S))$, and the map $f \mapsto f_G$ sends $\mathcal{H}_{\mathrm{ac}}(G(F_S))$ onto $\mathcal{I}_{\mathrm{ac}}(G(F_S))$.

**Theorem 5.2.7 (the image of $\phi_M$).** For every $M \in \mathcal{L}$ the map $\phi_M$ sends $\mathcal{H}_{\mathrm{ac}}(G(F_S))$ continuously to $\mathcal{I}_{\mathrm{ac}}(M(F_S))$.

Lean: not stated yet

In Example 5.2.6 each fibre $M(F_S)^X$ is a coset of the compact group $\mathcal{O}_v^\times$, and the statement is visible: for each fixed $X = H_T(\varpi^{2n})$ the function is in $\mathcal{I}$ of the fibre. In general the proof has two parts. One shows that the weighted characters, and with them $\phi_M(f)$, extend continuously to Harish-Chandra's Schwartz space $\mathcal{C}(G(F_S))$; this follows from the estimates for normalized intertwining operators. The other is a trace Paley-Wiener theorem for the Schwartz space, which identifies the image of $\mathcal{C}(G(F_S))$ under $f \mapsto f_G$. Then one restricts the function to the fibres $M(F_S)^X$, where it lies in the image of the Schwartz space and has the support properties of a function in $\mathcal{H}$. This is the content of Arthur's paper *The invariant trace formula I. Local theory*. For real groups the trace Paley-Wiener theorem for the Schwartz space was completed later, in Arthur, *The trace Paley-Wiener theorem for Schwartz functions*, Contemporary Mathematics 177 (1994). In the applications to $GL_n$ in Sections 5.5 and 5.6 the test functions are cuspidal at some places, and the terms that involve $\phi_M$ vanish, so this analytic point plays no role there.

### The invariant distributions

We now define $I_M(\gamma, f)$ by induction on $\dim \mathfrak{a}_M^G$. Recall from Definition 5.1.4 that $J_M(\gamma, f)$ is defined for semisimple $\gamma \in M(F_S)$ with $G_\gamma \subset M$, and in general by a limit. For $L \in \mathcal{L}(M)$ we have the weighted orbital integral $J_M^L(\gamma, \cdot)$ of the group $L$, and, by induction, the invariant distribution $I_M^L(\gamma, \cdot)$ of $L$.

**Definition 5.2.8 (the invariant distributions $I_M(\gamma, f)$).** Let $\gamma \in M(F_S)$ be as in Definition 5.1.4. Suppose that for every $L \in \mathcal{L}(M)$ with $L \ne G$ the distribution $I_M^L(\gamma, \cdot)$ on $\mathcal{H}_{\mathrm{ac}}(L(F_S))$ has been defined and is supported on characters, so that $I_M^L(\gamma, h) = \hat I_M^L(\gamma, h_L)$ for a linear form $\hat I_M^L(\gamma, \cdot)$ on $\mathcal{I}_{\mathrm{ac}}(L(F_S))$. Define
$$I_M(\gamma, f) = J_M(\gamma, f) - \sum_{L \in \mathcal{L}(M), \, L \ne G} \hat I_M^L\big(\gamma, \phi_L(f)\big), \qquad f \in \mathcal{H}_{\mathrm{ac}}(G(F_S)).$$

For $M = G$ the sum is empty, and $I_G(\gamma, f) = J_G(\gamma, f) = f_G(\gamma)$, the invariant orbital integral. For $M \ne G$, the term with $L = M$ is $\hat I_M^M(\gamma, \phi_M(f)) = \phi_M(f)(\gamma)$, the value of the function $\phi_M(f) \in \mathcal{I}_{\mathrm{ac}}(M(F_S))$ at the regular element $\gamma$, by Theorem 5.2.3 for $M$. If $\dim \mathfrak{a}_M^G = 1$, for instance if $G = PGL_2$ and $M = T$, the definition is
$$I_M(\gamma, f) = J_M(\gamma, f) - \phi_M(f)(\gamma),$$
and $\phi_M(f)(\gamma)$ is the inverse Fourier transform of the weighted character, evaluated at $\gamma$.

The definition makes sense only if the inductive hypothesis holds for $I_M$ itself: $I_M(\gamma, \cdot)$ must be defined on $\mathcal{H}_{\mathrm{ac}}(G(F_S))$ and supported on characters, so that it can serve in the next step. The first point is part of Arthur's analysis of $J_M(\gamma, f)$: the weighted orbital integrals extend to $\mathcal{H}_{\mathrm{ac}}(G(F_S))$, since for $f$ in this space only finitely many fibres of $H_G$ meet the support of $f$ near a given conjugacy class. The second point has an invariance part, which is formal, and a support part, which is deep. We prove the first.

**Theorem 5.2.9 (invariance of $I_M(\gamma, f)$).** Assume Propositions 5.1.5 and 5.2.5. Let $\gamma \in M(F_S)$ be as in Definition 5.1.4. Then $I_M(\gamma, f^y) = I_M(\gamma, f)$ for all $f \in \mathcal{H}(G(F_S))$ and $y \in G(F_S)$.

Lean: not stated yet

*Proof.* We use induction on $\dim \mathfrak{a}_M^G$. If $M = G$ there is nothing to prove. Let $M \ne G$, and assume the theorem, together with the support property of Theorem 5.2.10 below, for every pair $(L, M)$ with $L \in \mathcal{L}(M)$, $L \ne G$, in place of $(G, M)$.

For $L \in \mathcal{L}(M)$ with $L \ne G$ and a function $h$ on $L(F_S)$, put $\phi_L^L(h) = h_L$. With this convention, the definition of $I_M^L$ can be rewritten as
$$J_M^L(\gamma, h) = \sum_{L' \in \mathcal{L}^L(M)} \hat I_M^{L'}\big(\gamma, \phi_{L'}^L(h)\big), \tag{1}$$
where $\mathcal{L}^L(M)$ is the set of Levi subgroups of $L$ that contain $M$: the term with $L' = L$ is $\hat I_M^L(\gamma, h_L) = I_M^L(\gamma, h)$, and the other terms are those of Definition 5.2.8 for the group $L$.

Now fix $f$ and $y$. By Proposition 5.1.5,
$$J_M(\gamma, f^y) - J_M(\gamma, f) = \sum_{Q \in \mathcal{F}(M), \, Q \ne G} J_M^{M_Q}(\gamma, f_{Q, y}).$$
For $Q \ne G$ the group $M_Q$ is a proper Levi subgroup containing $M$, so we can apply (1) with $L = M_Q$ and $h = f_{Q, y}$:
$$J_M(\gamma, f^y) - J_M(\gamma, f) = \sum_{Q \in \mathcal{F}(M), \, Q \ne G} \ \sum_{L \in \mathcal{L}(M), \, L \subset M_Q} \hat I_M^{L}\big(\gamma, \phi_{L}^{M_Q}(f_{Q, y})\big). \tag{2}$$
On the other hand, for $L \in \mathcal{L}(M)$ with $L \ne G$, Proposition 5.2.5 for the pair $(G, L)$ gives
$$\phi_L(f^y) - \phi_L(f) = \sum_{Q \in \mathcal{F}(L), \, Q \ne G} \phi_L^{M_Q}(f_{Q, y}),$$
where now $\phi_L^{M_Q}(f_{Q, y})$ means $(f_{Q, y})_L$ if $M_Q = L$. Apply the linear form $\hat I_M^L(\gamma, \cdot)$ and sum over $L$:
$$\sum_{L \ne G} \Big( \hat I_M^L\big(\gamma, \phi_L(f^y)\big) - \hat I_M^L\big(\gamma, \phi_L(f)\big) \Big) = \sum_{L \in \mathcal{L}(M), \, L \ne G} \ \sum_{Q \in \mathcal{F}(L), \, Q \ne G} \hat I_M^L\big(\gamma, \phi_L^{M_Q}(f_{Q, y})\big). \tag{3}$$
The right sides of (2) and (3) are sums of the same terms over two sets of pairs $(L, Q)$. In (2) the pairs satisfy $Q \in \mathcal{F}(M)$, $Q \ne G$, $L \in \mathcal{L}(M)$ and $L \subset M_Q$. In (3) they satisfy $L \in \mathcal{L}(M)$, $L \ne G$, $Q \in \mathcal{F}(L)$ and $Q \ne G$. These sets are equal. If $L \subset M_Q$ and $Q \ne G$, then $L \ne G$, and $Q$ contains $L$, so $Q \in \mathcal{F}(L)$. Conversely, if $Q \in \mathcal{F}(L)$, then $Q \supset L \supset M$, so $Q \in \mathcal{F}(M)$, and the Levi component $M_Q$ of $Q$ that contains $M_0$ contains $L$. Hence (2) and (3) are equal, and
$$I_M(\gamma, f^y) - I_M(\gamma, f) = (2) - (3) = 0. \qquad \square$$

The proof explains the shape of Definition 5.2.8. The correction terms are indexed by $L \in \mathcal{L}(M)$, and the variance formulas are indexed by $Q \in \mathcal{F}(M)$. The bijection of index sets in the proof is the combinatorial identity that makes the two variances cancel. Note that the proof uses only that each $\hat I_M^L(\gamma, \cdot)$ is a linear form on $\mathcal{I}_{\mathrm{ac}}(L(F_S))$. This is why the support property must be proved at each step of the induction, before the next step can be taken.

**Theorem 5.2.10 (the support property).** The distribution $I_M(\gamma, \cdot)$ extends to $\mathcal{H}_{\mathrm{ac}}(G(F_S))$ and is supported on characters: there is a linear form $\hat I_M(\gamma, \cdot)$ on $\mathcal{I}_{\mathrm{ac}}(G(F_S))$ with $I_M(\gamma, f) = \hat I_M(\gamma, f_G)$.

Lean: not stated yet

By Theorem 5.2.9 and Theorem 5.2.3, the restriction of $I_M(\gamma, \cdot)$ to $\mathcal{H}(G(F_S))$ is invariant and therefore factors through $f \mapsto f_G$. The issue is the extension to $\mathcal{H}_{\mathrm{ac}}$ and the continuity needed to define $\hat I_M(\gamma, \cdot)$ on all of $\mathcal{I}_{\mathrm{ac}}(G(F_S))$. This is proved in Arthur, *The invariant trace formula I. Local theory*, with the gap for real groups closed by the paper of 1994 cited above. See also the section of Arthur's notes on the invariant trace formula.

The extension to general $\gamma \in M(F_S)$, not necessarily with $G_\gamma \subset M$, is made by the same formula, using the extension of $J_M(\gamma, f)$ by limits. The invariance proof is unchanged, since the variance formula of Proposition 5.1.5 holds for these $\gamma$ too (Arthur's notes, Section 22).

### The spectral distributions

The same construction applies with $\gamma$ replaced by a representation. For an irreducible representation $\pi$ of $M(F_S)$, not necessarily tempered, Arthur defines a weighted character $J_M(\pi, X, f)$, by a variant of Definition 5.2.4 in which the normalized intertwining operators are evaluated at $\pi$ and the variable $X \in \mathfrak{a}_{M, S}$ is kept. He then puts
$$I_M(\pi, X, f) = J_M(\pi, X, f) - \sum_{L \in \mathcal{L}(M), \, L \ne G} \hat I_M^L\big(\pi, X, \phi_L(f)\big),$$
and proves that it is invariant and supported on characters, by the argument of Theorem 5.2.9. The distributions $I_M(\pi, X, f)$ are the terms of the spectral side of the invariant trace formula. For tempered $\pi$ they carry no information.

**Proposition 5.2.11 (tempered spectral terms).** Assume that for every irreducible tempered representation $\pi$ of $M(F_S)$ and every $X$, the weighted character satisfies $J_M(\pi, X, f) = \phi_M(f)(\pi, X)$, and that $\hat I_M^M(\pi, X, h) = h(\pi, X)$ for $h \in \mathcal{I}_{\mathrm{ac}}(M(F_S))$. Then $I_M(\pi, X, f) = 0$ for every $M \ne G$ and every tempered $\pi$.

Lean: not stated yet

*Proof.* We use induction on $\dim \mathfrak{a}_M^G$. Let $M \ne G$, and assume the claim for all pairs $(L, M)$ with $M \subsetneq L \ne G$. Then for such $L$ and any $h$ on $L(F_S)$, $\hat I_M^L(\pi, X, h_L) = I_M^L(\pi, X, h) = 0$. So in the sum defining $I_M(\pi, X, f)$ only the term with $L = M$ remains, and
$$I_M(\pi, X, f) = J_M(\pi, X, f) - \hat I_M^M\big(\pi, X, \phi_M(f)\big) = J_M(\pi, X, f) - \phi_M(f)(\pi, X) = 0. \qquad \square$$

The hypotheses are the definitions of Arthur, for tempered $\pi$; we have stated them as assumptions because the precise form of $J_M(\pi, X, f)$ for nontempered $\pi$ is more complicated than Definition 5.2.4. The proposition says that the spectral distributions measure the failure of the nontempered representations to behave like tempered ones. In the global trace formula the representations $\pi$ that occur are the local components of automorphic representations in the discrete spectrum of $M$, and these need not be tempered. For $GL_n$ the local components of cuspidal representations are not known to be tempered (this is the Ramanujan conjecture), and the residual representations are not tempered, so the spectral terms with $M \ne G$ do not disappear in general.

### Splitting and descent

The last two properties of $I_M(\gamma, f)$ reduce the computation of global terms to local ones. Let $S = S_1 \sqcup S_2$, let $f = f_1 \times f_2$ with $f_i \in \mathcal{H}(G(F_{S_i}))$, and let $\gamma = \gamma_1 \gamma_2$ with $\gamma_i \in M(F_{S_i})$. For $L \in \mathcal{L}(M)$ and $Q \in \mathcal{P}(L)$, the function $f_{i, Q}$ of Section 5.1 is a function on $L(F_{S_i})$, and its invariant Fourier transform $f_{i, L} = (f_{i, Q})_L$ does not depend on $Q$, by Proposition 5.1.7 and Theorem 5.2.3. Recall the coefficients $d_M^G(L_1, L_2)$ of Section 5.1.

**Theorem 5.2.12 (the splitting formula).** With this notation,
$$I_M(\gamma, f) = \sum_{L_1, L_2 \in \mathcal{L}(M)} d_M^G(L_1, L_2) \, \hat I_M^{L_1}(\gamma_1, f_{1, L_1}) \, \hat I_M^{L_2}(\gamma_2, f_{2, L_2}).$$

Lean: not stated yet

The noninvariant analogue is
$$J_M(\gamma, f) = \sum_{L_1, L_2 \in \mathcal{L}(M)} d_M^G(L_1, L_2) \, J_M^{L_1}(\gamma_1, f_{1, Q_1}) \, J_M^{L_2}(\gamma_2, f_{2, Q_2}),$$
with $(Q_1, Q_2) = s(L_1, L_2)$ a pair of parabolic subgroups determined by a fixed generic point, as in the descent formula. It follows from the splitting formula for $(G, M)$-families of Chapter 4, applied to the product $v_P(\lambda, x_1 x_2) = v_P(\lambda, x_1) v_P(\lambda, x_2)$, by the computation of the proof of Proposition 5.1.8. For $G = PGL_2$ it is part 4 of Proposition 3.4.5. The invariant version is proved by combining the noninvariant version with the corresponding splitting formula for weighted characters, and the parabolic subgroups disappear because each term on the right is invariant. See Arthur, *The invariant trace formula II. Global theory*, Journal of the American Mathematical Society 1 (1988), and the section of Arthur's notes on the invariant trace formula.

**Theorem 5.2.13 (the invariant descent formula).** Let $M_1 \subset M$ be elements of $\mathcal{L}$, and let $\gamma \in M_1(F_S)$ be semisimple with $G_\gamma \subset M_1$. Then
$$I_M(\gamma, f) = \sum_{L \in \mathcal{L}(M_1)} d_{M_1}^G(M, L) \, \hat I_{M_1}^L(\gamma, f_L).$$

Lean: not stated yet

This is the invariant form of Proposition 5.1.8, with the same proof structure as Theorem 5.2.12; it is in the same paper of Arthur. In the two special cases noted after Proposition 5.1.8 it is easy. If $M = M_1$ only $L = G$ contributes, and the formula reads $I_M(\gamma, f) = \hat I_M(\gamma, f_G)$, which is Theorem 5.2.10. If $M = G$, only $L = M_1$ contributes, and the formula reads $f_G(\gamma) = (f_{M_1})(\gamma)$, which is Proposition 5.1.7.

The two theorems give the vanishing results that we need. Say that $f \in \mathcal{H}(G(F_S))$ has *vanishing proper Fourier transforms* if $f_L = 0$ for every $L \in \mathcal{L}$ with $L \ne G$. Section 5.5 studies this condition; it is the condition that $f$ be cuspidal in the sense of Arthur.

**Corollary 5.2.14 (vanishing of invariant terms).**
1. Let $f \in \mathcal{H}(G(F_S))$ have vanishing proper Fourier transforms, let $M \ne G$, and let $\gamma \in M_1(F_S)$ with $G_\gamma \subset M_1 \subsetneq M$. Then $I_M(\gamma, f) = 0$.
2. Let $S = S_1 \sqcup S_2$ and $f = f_1 \times f_2$, where both $f_1$ and $f_2$ have vanishing proper Fourier transforms. Then $I_M(\gamma, f) = 0$ for every $M \ne G$ and every $\gamma = \gamma_1 \gamma_2$ as above.

Lean: not stated yet

*Proof.* For part 1 use Theorem 5.2.13. A term with $L = G$ has the coefficient $d_{M_1}^G(M, G)$, which is $0$ unless $\mathfrak{a}_{M_1}^M = 0$, that is $M = M_1$. Since $M_1 \ne M$, every term with a nonzero coefficient has $L \ne G$, and then $f_L = 0$. For part 2 use Theorem 5.2.12. If $d_M^G(L_1, L_2) \ne 0$, then $\mathfrak{a}_M^{L_1} \oplus \mathfrak{a}_M^{L_2} \cong \mathfrak{a}_M^G$. If $L_1 = G$ this forces $\mathfrak{a}_M^{L_2} = 0$, so $L_2 = M \ne G$. So in every term with a nonzero coefficient, $L_1 \ne G$ or $L_2 \ne G$, and the corresponding factor $\hat I_M^{L_i}(\gamma_i, f_{i, L_i})$ vanishes because $f_{i, L_i} = 0$. $\square$

Part 2 is the general form of the argument of Lemma 3.6.5, part 1: a weighted term splits into a sum of products, and in each product some place carries a factor that is a proper Fourier transform. With one place of cuspidality only part 1 is available, and the terms $I_M(\gamma, f)$ with $\gamma$ elliptic in $M$ survive. Section 5.4 shows what they are for $PGL_2$.
