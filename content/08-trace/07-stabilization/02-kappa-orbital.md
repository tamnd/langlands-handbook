---
title: Stable and kappa-orbital integrals
nodes: []
sources: [LL79]
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## Stable and κ-orbital integrals

In this section $F$ is a local field of characteristic $0$, that is, $\mathbb{R}$, $\mathbb{C}$ or a finite extension of $\mathbb{Q}_p$. Over $\mathbb{C}$ every regular element is split and nothing interesting happens, so we assume $F \ne \mathbb{C}$ when we speak of elliptic elements. Section 7.1 split each regular elliptic stable class of $SL_2(F)$ into two conjugacy classes. Here we take the sum and the difference of the orbital integrals over the two classes. The sum is the *stable orbital integral*, and the difference is the *$\kappa$-orbital integral*. A distribution is *stable* if it depends on $f$ only through the stable orbital integrals of $f$. We prove that the sum of the characters of the members of an L-packet is stable, and that the character of a single member is not stable when the packet has more than one member. For the discrete series of $SL_2(\mathbb{R})$ everything is explicit.

### Orbital integrals and measures

Fix a Haar measure $dg$ on $G(F) = SL_2(F)$. For a regular semisimple $\gamma$ let $T_\gamma$ be its centralizer, a maximal torus by Lemma 7.1.2, and fix a Haar measure $dt$ on $T_\gamma(F)$.

**Definition 7.2.1 (orbital integral).** Let $\gamma \in SL_2(F)$ be regular semisimple and $f \in C_c^\infty(SL_2(F))$. The *orbital integral* of $f$ at $\gamma$ is
$$O_\gamma(f) = \int_{T_\gamma(F) \backslash G(F)} f(g^{-1} \gamma g) \, \frac{dg}{dt}.$$
The *normalized orbital integral* is $|D(\gamma)|^{1/2} O_\gamma(f)$, where $D(\gamma) = (\mathrm{tr}\,\gamma)^2 - 4$.

Lean: not stated yet

The integral converges because the conjugacy class of a regular semisimple element is closed in $G(F)$, so the map $T_\gamma(F) \backslash G(F) \to G(F)$, $g \mapsto g^{-1} \gamma g$, is proper. This is the same orbital integral as in Chapter 2, with the convention $g^{-1} \gamma g$.

The measures on the centralizers have to be chosen in a coherent way inside a stable class. Let $\gamma' = t \gamma t^{-1}$ with $t \in GL_2(F)$. The map $\mathrm{Ad}(t) : T_\gamma \to T_{\gamma'}$ is an isomorphism of tori over $F$. It does not depend on $t$: if also $\gamma' = t' \gamma t'^{-1}$, then $t^{-1} t'$ lies in the centralizer $F[\gamma]^\times$ of $\gamma$, which commutes with $T_\gamma$. So the centralizers of the elements of one stable class are canonically isomorphic. We say that the measures on $T_\gamma(F)$ and $T_{\gamma'}(F)$ are *compatible* if this isomorphism carries one to the other. From now on the measures inside a stable class are compatible.

**Lemma 7.2.2 (conjugation by GL(2)).** For $t \in GL_2(F)$ and a function $f$ on $SL_2(F)$ put $f^t(x) = f(t x t^{-1})$. Then $\mathrm{Ad}(t)$ preserves the Haar measure of $SL_2(F)$, and with compatible measures
$$O_\gamma(f^t) = O_{t \gamma t^{-1}}(f)$$
for each regular semisimple $\gamma$ and each $f \in C_c^\infty(SL_2(F))$.

Lean: not stated yet

*Proof.* The automorphism $\mathrm{Ad}(t)$ of $SL_2(F)$ multiplies the Haar measure by a positive number $\mu(t)$, and $\mu$ is a continuous homomorphism $GL_2(F) \to \mathbb{R}_{>0}$. It is trivial on $SL_2(F)$, since $SL_2(F)$ is unimodular, and on the center $F^\times$. So it factors through $GL_2(F) / F^\times SL_2(F) \cong F^\times / F^{\times 2}$, a finite group, and a homomorphism from a finite group to $\mathbb{R}_{>0}$ is trivial. Now substitute $g = t^{-1} h t$ in the integral: $f^t(g^{-1} \gamma g) = f(h^{-1} \, t\gamma t^{-1} \, h)$, the substitution preserves $dg$, and it carries $T_\gamma(F)$ with its measure onto $T_{t\gamma t^{-1}}(F)$ with the compatible measure. $\square$

### Stable and κ-orbital integrals

**Definition 7.2.3 (stable and κ-orbital integrals).** Let $\gamma \in SL_2(F)$ be regular semisimple and $f \in C_c^\infty(SL_2(F))$. If $\gamma$ is split, put $SO_\gamma(f) = O_\gamma(f)$. If $\gamma$ is elliptic with splitting field $E$, put
$$SO_\gamma(f) = \sum_{a \in F^\times / N E^\times} O_{\gamma_a}(f), \qquad O^\kappa_\gamma(f) = \sum_{a \in F^\times / N E^\times} \eta_E(a) \, O_{\gamma_a}(f),$$
with compatible measures, where $\gamma_a = t_a \gamma t_a^{-1}$ as in Proposition 7.1.5. These are the *stable orbital integral* and the *$\kappa$-orbital integral* of $f$ at $\gamma$. In the second sum, $\eta_E(a) = \eta_E(\mathrm{inv}(\gamma, \gamma_a))$.

Lean: not stated yet

Since $[F^\times : N E^\times] = 2$, there are two terms. If $\gamma'$ is the other class, $SO_\gamma(f) = O_\gamma(f) + O_{\gamma'}(f)$ and $O^\kappa_\gamma(f) = O_\gamma(f) - O_{\gamma'}(f)$. The name comes from the general theory: $\kappa$ is the character $\eta_E$ of $F^\times / N E^\times = H^1(F, T_E)$, which by Section 7.1 is the pairing with the element $\kappa = -1$ of $\hat T^\Gamma$. The stable orbital integral is the case $\kappa = 1$. For a split $\gamma$ we also put $O^\kappa_\gamma = O_\gamma$, which is the only possible choice.

**Lemma 7.2.4 (dependence on the base point).** Let $\gamma$ be regular elliptic with splitting field $E$, let $b \in F^\times$ and $t \in GL_2(F)$.
1. $SO_{\gamma_b}(f) = SO_\gamma(f)$, so $SO_\gamma$ depends only on the stable class of $\gamma$, and $SO_\gamma(f^t) = SO_\gamma(f)$.
2. $O^\kappa_{\gamma_b}(f) = \eta_E(b) \, O^\kappa_\gamma(f)$, and $O^\kappa_\gamma(f^t) = \eta_E(\det t) \, O^\kappa_\gamma(f)$.

Lean: not stated yet

*Proof.* The classes of the $\gamma_{ab}$ for $a \in F^\times / N E^\times$ are the classes of the $\gamma_a$ in another order, and $\eta_E(a) = \eta_E(b) \eta_E(ab)$. This gives the statements for $\gamma_b$. By Lemma 7.2.2, $O_{\gamma_a}(f^t) = O_{t \gamma_a t^{-1}}(f)$, and $t \gamma_a t^{-1}$ is conjugate to $\gamma_{a \det t}$ by Proposition 7.1.5. So the statements for $f^t$ follow from those for $\gamma_b$ with $b = \det t$. $\square$

So the stable orbital integral is a function on the set of stable classes, while the $\kappa$-orbital integral is a function on the set of conjugacy classes that changes sign when one moves to the other class in the same stable class. To make it a function on stable classes one has to choose a base point in each stable class. A *transfer factor* in Section 7.3 is a coherent way to make this choice.

**Example 7.2.5 (the real case).** Let $F = \mathbb{R}$. The regular elliptic stable classes are the classes $\{k_\theta, k_{-\theta}\}$ of Example 7.1.8, and $O^\kappa_{k_\theta}(f) = O_{k_\theta}(f) - O_{k_{-\theta}}(f)$. As a function of $\theta$ it is odd, while $SO_{k_\theta}(f)$ is even. If $f$ is invariant under $\mathrm{Ad}(t_{-1})$, for example if $f$ is the restriction of a function on $GL_2(\mathbb{R})$ that is invariant under conjugation, then $O^\kappa_{k_\theta}(f) = 0$ by Lemma 7.2.4.

### Stable distributions

**Definition 7.2.6 (stable distribution).** A *distribution* on $SL_2(F)$ is a linear form on $C_c^\infty(SL_2(F))$, continuous if $F$ is archimedean. A distribution $S$ is *stable* if $S(f) = 0$ for each $f$ such that $SO_\gamma(f) = 0$ for all regular semisimple $\gamma$.

Lean: not stated yet

A stable distribution $S$ is invariant under $\mathrm{Ad}(t)$ for every $t \in GL_2(F)$, not only for $t \in SL_2(F)$: by Lemma 7.2.4 the function $f - f^t$ has stable orbital integrals $0$, so $S(f) = S(f^t)$. For each regular semisimple $\gamma$ the distribution $SO_\gamma$ is stable. The orbital integral $O_\gamma$ at an elliptic $\gamma$ is not. Take $p$-adic $F$, a compact open neighborhood $U$ of $\gamma$ that does not meet the closed set $\{ g^{-1} \gamma' g \}$, where $\gamma'$ is the other class, and $f = 1_U - (1_U)^{t_a}$ with $\eta_E(a) = -1$. Then $SO_\delta(f) = 0$ for all $\delta$ by Lemma 7.2.4, while $O_\gamma(f) = O_\gamma(1_U) - O_{\gamma'}(1_U) = O_\gamma(1_U) > 0$.

**Proposition 7.2.7 (averaging over GL(2)).** Let $f \in C_c^\infty(SL_2(F))$, and let
$$\bar f = \frac{1}{[F^\times : F^{\times 2}]} \sum_{a \in F^\times / F^{\times 2}} f^{t_a}.$$
1. If $\gamma$ is split, then $O_\gamma(\bar f) = O_\gamma(f)$.
2. If $\gamma$ is elliptic, then $O_\gamma(\bar f) = \tfrac12 SO_\gamma(f)$.
3. If $SO_\gamma(f) = 0$ for all regular semisimple $\gamma$, then $O_\gamma(\bar f) = 0$ for all regular semisimple $\gamma$.

Lean: not stated yet

*Proof.* The group $F^\times / F^{\times 2}$ is finite, and $f^{t_a}$ depends only on the class of $a$ modulo $F^{\times 2}$ up to conjugation by $SL_2(F)$, which does not change orbital integrals. By Lemma 7.2.2, $O_\gamma(\bar f)$ is the average of the $O_{\gamma_a}(f)$ over $a \in F^\times / F^{\times 2}$. If $\gamma$ is split, all the $\gamma_a$ are conjugate to $\gamma$ by Proposition 7.1.5. If $\gamma$ is elliptic, $F^{\times 2} \subset N E^\times$, so the map $F^\times / F^{\times 2} \to F^\times / N E^\times$ is onto and its two fibers have the same size. So half of the $\gamma_a$ are conjugate to $\gamma$ and half to $\gamma'$, and the average is $\tfrac12(O_\gamma(f) + O_{\gamma'}(f))$. Part 3 follows from parts 1 and 2. $\square$

### Characters of L-packets

Let $\sigma$ be an irreducible admissible representation of $SL_2(F)$. By a theorem of Harish-Chandra, its distribution character $\Theta_\sigma(f) = \mathrm{tr}\,\sigma(f)$ is given by a locally integrable function $\Theta_\sigma$ on $SL_2(F)$, smooth on the regular semisimple set and invariant under conjugation by $SL_2(F)$:
$$\Theta_\sigma(f) = \int_{G(F)} f(g) \Theta_\sigma(g) \, dg.$$
We combine it with the *Weyl integration formula*. For $SL_2(F)$ it says that for $\phi \in L^1(G(F))$,
$$\int_{G(F)} \phi(g) \, dg = \sum_T \frac{1}{|W(T)|} \int_{T(F)} |D(x)| \int_{T(F) \backslash G(F)} \phi(g^{-1} x g) \, \frac{dg}{dx} \, dx,$$
where $T$ runs over a set of representatives of the $SL_2(F)$-classes of maximal tori, $W(T) = N_{G(F)}(T(F)) / T(F)$, and the outer integral is taken over the regular elements $x$, since the singular elements of $T(F)$ form a set of measure zero. The proof is the one of Chapter 2, Proposition 2.4.3. If $\phi = f \Theta_\sigma$, the inner integral is $\Theta_\sigma(x) O_x(f)$. So
$$\Theta_\sigma(f) = \sum_T \frac{1}{|W(T)|} \int_{T(F)} |D(x)| \, \Theta_\sigma(x) \, O_x(f) \, dx. \qquad (7.2.1)$$
In particular, if $O_x(f) = 0$ for all regular semisimple $x$, then $\Theta_\sigma(f) = 0$.

For a representation $\sigma$ of $SL_2(F)$ and $t \in GL_2(F)$ let $\sigma^t(g) = \sigma(t^{-1} g t)$, as in Volume 6, Section 3.4. Then
$$\Theta_{\sigma^t}(f) = \mathrm{tr} \int f(g) \sigma(t^{-1} g t) \, dg = \mathrm{tr} \int f(t g t^{-1}) \sigma(g) \, dg = \Theta_\sigma(f^t),$$
by Lemma 7.2.2. In Volume 6, Definition 3.4.5, the L-packet $\Pi(\pi)$ of an irreducible representation $\pi$ of $GL_2(F)$, for $p$-adic $F$, is the set of irreducible summands of $\pi|_{SL_2(F)}$, and by Volume 6, Proposition 3.4.1, $GL_2(F)$ permutes them transitively by $\sigma \mapsto \sigma^t$. For $F = \mathbb{R}$ we use the same definition with $\pi$ an irreducible admissible representation of $GL_2(\mathbb{R})$. Its restriction to $SL_2(\mathbb{R})$ has one or two summands, and $t_{-1}$ permutes them.

**Theorem 7.2.8 (the character of a packet is stable).** Let $\Pi$ be an L-packet of $SL_2(F)$. Then the distribution
$$f \longmapsto \sum_{\sigma \in \Pi} \Theta_\sigma(f)$$
is stable.

Lean: not stated yet

*Proof.* The set $\Pi$ is stable under $\sigma \mapsto \sigma^t$ for $t \in GL_2(F)$, so $\sum_{\sigma} \Theta_\sigma(f^t) = \sum_\sigma \Theta_{\sigma^t}(f) = \sum_\sigma \Theta_\sigma(f)$. Averaging over $t_a$, $a \in F^\times / F^{\times 2}$, gives $\sum_\sigma \Theta_\sigma(f) = \sum_\sigma \Theta_\sigma(\bar f)$. If $SO_\gamma(f) = 0$ for all $\gamma$, then all orbital integrals of $\bar f$ vanish by Proposition 7.2.7, and $\Theta_\sigma(\bar f) = 0$ for each $\sigma$ by (7.2.1). $\square$

The proof shows a little more. Any distribution of the form $D(\bar f)$, with $D$ invariant under $SL_2(F)$-conjugation, is stable. The sum over a packet has this form because it is invariant under all of $GL_2(F)$.

**Proposition 7.2.9 (single characters are not stable).** Let $\Pi$ be an L-packet with at least two members, and let $\sigma \in \Pi$. Then $\Theta_\sigma$ is not stable.

Lean: not stated yet

*Proof.* Choose $\sigma' \in \Pi$ with $\sigma' \not\cong \sigma$ and $t \in GL_2(F)$ with $\sigma^t \cong \sigma'$. The characters of pairwise non-isomorphic irreducible admissible representations are linearly independent, by a theorem of Harish-Chandra in the real case and by the density theorem for the Hecke algebra in the $p$-adic case. So there is $f$ with $\Theta_\sigma(f) \ne \Theta_{\sigma'}(f)$. Let $h = f - f^t$. By Lemma 7.2.4, $SO_\gamma(h) = 0$ for all $\gamma$. But $\Theta_\sigma(h) = \Theta_\sigma(f) - \Theta_{\sigma'}(f) \ne 0$. $\square$

So the stable objects on the spectral side are the packets, not their members, just as on the geometric side they are the stable classes, not the conjugacy classes. The question that drives endoscopy is what the other combinations of characters inside a packet are. The real discrete series answer it.

### The discrete series of SL(2, R)

For an integer $k \ge 2$ let $D_k$ be the discrete series representation of $GL_2(\mathbb{R})$ of weight $k$, the representation attached to holomorphic modular forms of weight $k$. Its restriction to $SL_2(\mathbb{R})$ is the sum of two irreducible representations $D_k^+$ and $D_k^-$, the holomorphic and the antiholomorphic discrete series. They are exchanged by $t_{-1}$: $D_k^- \cong (D_k^+)^{t_{-1}}$. So $\{D_k^+, D_k^-\}$ is an L-packet with two members. The Weyl integration formula for $SL_2(\mathbb{R})$ has two terms, by Proposition 7.1.10: the split torus $A$ of diagonal matrices, with $|W(A)| = 2$, and the torus $SO(2)$, with $|W(SO(2))| = 1$. With $D(k_\theta) = (2\cos\theta)^2 - 4 = -4\sin^2\theta$, we have $|D(k_\theta)| = 4\sin^2\theta$.

**Proposition 7.2.10 (characters of the discrete series).** Label $D_k^+$ and $D_k^-$ so that for $\theta \notin \pi \mathbb{Z}$
$$\Theta_{D_k^+}(k_\theta) = - \frac{e^{i(k-1)\theta}}{e^{i\theta} - e^{-i\theta}}.$$
Then:
1. $\Theta_{D_k^-}(k_\theta) = \Theta_{D_k^+}(k_{-\theta}) = \dfrac{e^{-i(k-1)\theta}}{e^{i\theta} - e^{-i\theta}}$, and $\Theta_{D_k^-} = \Theta_{D_k^+}$ on the regular split elements.
2. On the regular elliptic set, $\Theta_{D_k^+} + \Theta_{D_k^-}$ is the even function $-\sin((k-1)\theta)/\sin\theta$ of $\theta$, and $\Theta_{D_k^+} - \Theta_{D_k^-}$ is the odd function $i \cos((k-1)\theta)/\sin\theta$.
3. For $f \in C_c^\infty(SL_2(\mathbb{R}))$,
$$\Theta_{D_k^+}(f) - \Theta_{D_k^-}(f) = 2i \int_{SO(2)} \sin\theta \cos((k-1)\theta) \, O^\kappa_{k_\theta}(f) \, d\theta,$$
where $d\theta$ is the Haar measure on $SO(2)$ used in (7.2.1).

Lean: not stated yet

*Proof.* The formula for $\Theta_{D_k^+}$ on the elliptic set is the character formula of Harish-Chandra for the discrete series of $SL_2(\mathbb{R})$. We quote it from Knapp, *Representation theory of semisimple groups*, where it is computed from the action of $SO(2)$ on the weights $k, k+2, \dots$ of $D_k^+$. Part 1: $\Theta_{D_k^-}(x) = \Theta_{D_k^+}(t_{-1}^{-1} x t_{-1})$, and $t_{-1}^{-1} k_\theta t_{-1} = k_{-\theta}$, while $t_{-1}$ commutes with the diagonal matrices. Part 2 is a computation: the sum is $(-e^{i(k-1)\theta} + e^{-i(k-1)\theta}) / (2i \sin\theta)$ and the difference is $-(e^{i(k-1)\theta} + e^{-i(k-1)\theta}) / (2i\sin\theta)$. For part 3 apply (7.2.1) to the difference. The split term vanishes by part 1. The elliptic term is $\int 4\sin^2\theta \cdot i\cos((k-1)\theta)/\sin\theta \cdot O_{k_\theta}(f) \, d\theta$. Replace $\theta$ by $-\theta$ in half of it. Since $\sin\theta\cos((k-1)\theta)$ is odd, we get $2i\int \sin\theta\cos((k-1)\theta) (O_{k_\theta}(f) - O_{k_{-\theta}}(f)) \, d\theta$. $\square$

For $k = 2$ part 2 gives $\Theta_{D_2^+} + \Theta_{D_2^-} = -1$ on the elliptic set. This agrees with the fact that $D_2^+ \oplus D_2^-$ and the trivial representation are the composition factors of a principal series representation, whose character vanishes on the elliptic set. The label in the proposition is a choice. Which of the two is holomorphic depends on the orientation conventions for $k_\theta$ and for the upper half plane, and the reader should check it against the source before using signs.

Part 3 is the first example of the phenomenon of endoscopy. The difference of the two characters in the packet is not stable, but it is not arbitrary either: it depends on $f$ only through the $\kappa$-orbital integrals. Also, the weight in front of $O^\kappa_{k_\theta}(f)$ is $\sin\theta$ times a character of the torus $SO(2) \cong \mathbb{R}/2\pi\mathbb{Z}$. If we put
$$f^H(e^{i\theta}) = 2\sin\theta \, \big( O_{k_\theta}(f) - O_{k_{-\theta}}(f) \big),$$
which is an even function of $\theta$, then part 3 reads
$$\Theta_{D_k^+}(f) - \Theta_{D_k^-}(f) = i \int_{SO(2)} e^{i(k-1)\theta} f^H(e^{i\theta}) \, d\theta.$$
The right side is, up to the constant $i$, the value at $f^H$ of the character $e^{i\theta} \mapsto e^{i(k-1)\theta}$ of the torus $SO(2) = T_{\mathbb{C}}(\mathbb{R})$. So a combination of characters of $SL_2(\mathbb{R})$ that is not stable becomes a character of a smaller group, the torus $T_\mathbb{C}$, after a transfer of functions $f \mapsto f^H$. The factor $2\sin\theta = \mathrm{sign}(\sin\theta) \, |D(k_\theta)|^{1/2}$ is the transfer factor. Section 7.3 sets this up for every local field.
