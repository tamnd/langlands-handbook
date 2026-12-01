---
title: Stabilization of the elliptic terms
nodes: []
sources: [LL79, Neu99]
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## Stabilization of the elliptic terms

We now put the local results together. Let $F$ be a number field and $G = SL_2$. The geometric side of the trace formula for $G$ has a regular elliptic part, a sum over the regular elliptic $G(F)$-classes of a volume times an orbital integral, as in Theorem 2.3.8 for $GL_2$. We write this sum as a stable part plus one term for each quadratic extension $E$ of $F$, and we identify the term for $E$ with the regular part of the trace formula of the torus $T_E$, applied to the transfer $f^E$. The proof uses three facts: the classes in a stable class are described by the Hasse norm theorem (Proposition 7.1.12), the transfer factors satisfy the product formula (Proposition 7.3.10), and the fundamental lemma holds (Section 7.4). The other terms of the trace formula need more work, and we only describe the result for them.

### Global conventions

For each place $v$ of $F$ we use the notation of the earlier sections for $F_v$, with $G_v = SL_2(F_v)$ and $K_v = SL_2(\mathcal{O}_v)$ for $v$ finite. We use a Haar measure $dg = \prod_v dg_v$ on $G(\mathbb{A})$ with $\mathrm{vol}(K_v) = 1$ for almost all $v$. Let $E/F$ be a quadratic extension. The torus $T_E$ is defined over $F$, $T_E(F) = E^1$ and $T_E(\mathbb{A}) = \prod'_v T_E(F_v)$, where $T_E(F_v) = (E \otimes F_v)^1$ is $E_w^1$ if $v$ has one place $w$ above it in $E$, and is isomorphic to $F_v^\times$ if $v$ splits in $E$. We use a Haar measure $dt = \prod_v dt_v$ on $T_E(\mathbb{A})$ with $\mathrm{vol}(T_E(\mathcal{O}_v)) = 1$ for almost all $v$, and we put
$$a_E = \mathrm{vol}\big( T_E(F) \backslash T_E(\mathbb{A}) \big).$$
This is finite, because $T_E$ is anisotropic over $F$ and so $T_E(F) \backslash T_E(\mathbb{A})$ is compact. For the Tamagawa measure it is $\tau(T_E) = 2$, by Proposition 7.1.13. The Tamagawa measure is a product of local measures only after convergence factors are inserted, so we keep $a_E$ as a constant attached to our choice of measures. All that matters below is that the same constant appears on both sides.

Let $f = \otimes_v f_v \in C_c^\infty(G(\mathbb{A}))$, with $f_v = 1_{K_v}$ for $v$ outside a finite set $S$. We take $S$ to contain the archimedean places and the places above $2$. For $\gamma \in G(F)$ regular elliptic, the centralizer $G_\gamma$ is a torus, and we transport the measure $dt$ to it as in Section 7.3. The adelic orbital integral is
$$O_\gamma(f) = \int_{G_\gamma(\mathbb{A}) \backslash G(\mathbb{A})} f(g^{-1} \gamma g) \, dg = \prod_v O_\gamma(f_v),$$
where almost all factors are $1$ (Lemma 7.5.2 below). The regular elliptic part of the geometric side is
$$T^G_{\mathrm{ell}}(f) = \sum_{\{\gamma\}} \mathrm{vol}\big( G_\gamma(F) \backslash G_\gamma(\mathbb{A}) \big) \, O_\gamma(f),$$
where $\gamma$ runs over the regular elliptic $G(F)$-classes. The sum is finite, as in Lemma 2.3.5. The central elements $\pm 1$ are not regular, and their terms $\mathrm{vol}(G(F) \backslash G(\mathbb{A})) f(\pm 1)$ are part of the singular terms.

### The terms of one stable class

By Lemma 7.3.7, the regular elliptic stable classes of $G(F)$ are indexed by pairs $(E, \{x, \bar x\})$, where $E$ is a quadratic extension and $x \in E^1$ with $x \ne \pm 1$. Fix such a pair. Write $E = F(\sqrt d)$ and $x = a + b\sqrt d$, and let $\gamma = \gamma_d(x)$ be the base point of Definition 7.1.7. For $a' \in F^\times$ let $\gamma_{a'} = t_{a'} \gamma t_{a'}^{-1}$. By Proposition 7.1.5, $a' \mapsto \gamma_{a'}$ is a bijection from $F^\times / N E^\times$ onto the $G(F)$-classes in the stable class of $\gamma$. We use the global base point $\gamma$ at every place, so $O^\kappa_\gamma(f_v)$ and $SO_\gamma(f_v)$ are the local integrals of Definition 7.2.3 for the element $\gamma \in G(F_v)$. If $v$ splits in $E$, the stable class of $\gamma$ in $G(F_v)$ is a single class, and $O^\kappa_\gamma(f_v) = SO_\gamma(f_v) = O_\gamma(f_v)$.

**Lemma 7.5.1 (the volumes).** For each $a' \in F^\times$ the conjugation by $t_{a'}$ is an isomorphism of $F$-tori from $G_\gamma$ onto $G_{\gamma_{a'}}$, and both are identified with $T_E$ by the eigenvalue $x$. So $\mathrm{vol}(G_{\gamma_{a'}}(F) \backslash G_{\gamma_{a'}}(\mathbb{A})) = a_E$ for all $a'$.

Lean: not stated yet

*Proof.* The centralizer of $\gamma$ in $M_2(F)$ is the field $F[\gamma] \cong E$, with $\gamma \mapsto x$, and $G_\gamma$ is its group of elements of norm $1$. Conjugation by $t_{a'} \in GL_2(F)$ is an $F$-algebra isomorphism $F[\gamma] \to F[\gamma_{a'}]$ that sends $\gamma$ to $\gamma_{a'}$, so it respects the identifications with $E$. The measures are transported along these identifications. $\square$

**Lemma 7.5.2 (almost all places).** There is a finite set $S' \supset S$ of places such that for $v \notin S'$ the following hold: $v$ is unramified in $E$, the element $\gamma$ lies in $K_v$, and
$$O_\gamma(f_v) = SO_\gamma(f_v) = O^\kappa_\gamma(f_v) = 1, \qquad O_{\gamma_{a'}}(f_v) = 0 \ \text{ if } \eta_{E_v}(a') = -1.$$

Lean: not stated yet

*Proof.* Let $S'$ contain $S$, the places where $d$ or $b$ is not a unit, and the places where $a$ is not integral. For $v \notin S'$, $E_v/F_v$ is unramified, since $d$ is a unit and $v \nmid 2$, and $\gamma \in K_v$. If $v$ splits in $E$, then $x \in \mathcal{O}_v^\times$ and $|x - x^{-1}|_v = |2b\sqrt d|_v = 1$, so $O_\gamma(f_v) = 1$ by Proposition 7.4.8, and there is nothing else to prove. If $E_v$ is a field, write $d = \epsilon u^2$ with $u \in \mathcal{O}_v^\times$ and $\epsilon$ the unit of Section 7.4. Then $\gamma = t_u \gamma_\epsilon(x) t_u^{-1}$, as one checks directly, and $t_u \in GL_2(\mathcal{O}_v)$ normalizes $K_v$, so the orbital integrals of $1_{K_v}$ at $\gamma$ and at $\gamma_\epsilon(x)$ agree. Here $r = v(b) = 0$, and Example 7.4.6 gives $O_\gamma(f_v) = 1$ and $O_{\gamma'}(f_v) = 0$ for the other class $\gamma'$. $\square$

**Proposition 7.5.3 (the terms of one stable class).** With the notation above,
$$\sum_{a' \in F^\times / N E^\times} \mathrm{vol}\big( G_{\gamma_{a'}}(F) \backslash G_{\gamma_{a'}}(\mathbb{A}) \big) \, O_{\gamma_{a'}}(f) = \frac{a_E}{2} \Big( \prod_v SO_\gamma(f_v) + \prod_v O^\kappa_\gamma(f_v) \Big),$$
where almost all factors of both products are $1$.

Lean: not stated yet

*Proof.* By Lemma 7.5.1 every volume is $a_E$. For each place $v$ let $\mathcal{C}_v = F_v^\times / N E_v^\times$, a group of order $1$ or $2$, and let $\mathcal{C} = \bigoplus_v \mathcal{C}_v$, the group of families $(a_v)$ with $a_v = 1$ for almost all $v$. Here $\eta_v = \eta_{E_v}$ is an isomorphism of $\mathcal{C}_v$ onto a subgroup of $\{\pm 1\}$. By Proposition 7.1.12, which rests on the Hasse norm theorem and on the reciprocity law, the diagonal map $F^\times / N E^\times \to \mathcal{C}$ is injective and its image is the kernel of the character $\eta(a_v) = \prod_v \eta_v(a_v)$ of $\mathcal{C}$. The global element $\gamma_{a'}$ is $G(F_v)$-conjugate to $\gamma_{a'_v}$ at each place, so
$$O_{\gamma_{a'}}(f) = \prod_v O_{\gamma_{a'}}(f_v), \qquad \text{and we put} \quad \Phi(a_v) = \prod_v O_{\gamma_{a_v}}(f_v) \quad \text{for } (a_v) \in \mathcal{C}.$$
By Lemma 7.5.2, $\Phi(a_v) = 0$ unless $a_v = 1$ for $v \notin S'$, and the products have only finitely many factors that are not $1$. So the left side of the proposition is
$$a_E \sum_{(a_v) \in \ker \eta} \Phi(a_v) = a_E \sum_{(a_v) \in \mathcal{C}} \frac{1 + \eta(a_v)}{2} \, \Phi(a_v) = \frac{a_E}{2} \Big( \sum_{(a_v)} \Phi(a_v) + \sum_{(a_v)} \eta(a_v) \Phi(a_v) \Big).$$
Both sums are finite and factor as products over the places in $S'$: the first is $\prod_v \sum_{a_v \in \mathcal{C}_v} O_{\gamma_{a_v}}(f_v) = \prod_v SO_\gamma(f_v)$ and the second is $\prod_v \sum_{a_v} \eta_v(a_v) O_{\gamma_{a_v}}(f_v) = \prod_v O^\kappa_\gamma(f_v)$. $\square$

The proof is the global form of the identity $1_{\{1\}} = \frac12 (1 + \eta)$ on a group of order $2$. The global classes form the kernel of a character of the group of adelic classes, and the indicator function of a kernel is the average of the trivial character and of the character itself. The trivial character gives the stable term and the character $\eta$ gives the $\kappa$-term. This is the reason why only one endoscopic group appears for each $E$: the dual of the group of order $2$ that measures the failure of the Hasse principle for conjugacy has one nontrivial element. In general the group is a finite abelian group, and each of its characters gives an endoscopic term (Section 7.7).

### The κ-terms are endoscopic

**Proposition 7.5.4 (the κ-term is the transfer).** For $v$ outside a finite set the transfer $f_v^E$ is the unit $1_{T_E(\mathcal{O}_v)}$. So $f^E = \otimes_v f_v^E$ is a smooth function of compact support on $T_E(\mathbb{A})$, and for each $G$-regular $x \in E^1$ and $\gamma \in \mathcal{A}(x)$,
$$\prod_v O^\kappa_\gamma(f_v) = f^E(x).$$
If $E$ is ramified at some place $v \notin S$, then $f^E = 0$. So $f^E \ne 0$ for only finitely many $E$.

Lean: not stated yet

*Proof.* Let $v \notin S$. If $E$ is ramified at $v$, then $f_v^E = 0$ by Proposition 7.4.9, so $f^E = 0$. If $E$ is unramified at $v$, then $f_v^E = 1_{T_E(\mathcal{O}_v)}$: for $E_v$ a field this is the fundamental lemma, Theorem 7.4.1, after the conjugation by $t_u$ used in Lemma 7.5.2, and for $v$ split it is Proposition 7.4.8. The functions $f_v^E$ for $v \in S$ are smooth with compact support by Theorem 7.3.13, so $f^E$ is a smooth function of compact support on $T_E(\mathbb{A})$. By (7.3.1), $f_v^E(x) = \Delta_v(x, \gamma) O^\kappa_\gamma(f_v)$ at each place. Take the product over $v$. By the product formula, Proposition 7.3.10, $\prod_v \Delta_v(x, \gamma) = 1$, which gives the identity. The last claim holds because, by a theorem of Hermite, only finitely many quadratic extensions of $F$ are unramified outside $S$. $\square$

For a single $x$, the identity $\prod_v O^\kappa_\gamma(f_v) = f^E(x)$ only needs the trivial case $r_v = 0$ of the fundamental lemma at almost all $v$, as in Lemma 7.5.2. The full fundamental lemma is needed for the first claim: it says that the local transfers fit together into a test function on $T_E(\mathbb{A})$, so that the trace formula of $T_E$ can be applied to it. Without it, the product $\prod_v f_v^E$ would be a function on the $G$-regular points of $T_E(\mathbb{A})$ with no control near the boundary of $T_E(\mathcal{O}_v)$ at infinitely many places.

**Definition 7.5.5 (the stable and endoscopic elliptic terms).** Let
$$S^G_{\mathrm{ell}}(f) = \sum_E \frac{a_E}{2} \sum_{\{x, \bar x\}} \prod_v SO_{\gamma_x}(f_v),$$
where $E$ runs over the quadratic extensions of $F$, the inner sum runs over the pairs $\{x, \bar x\}$ with $x \in E^1$ and $x \ne \pm 1$, and $\gamma_x$ is any element of $\mathcal{A}(x)$. For a quadratic extension $E$ and $\phi \in C_c^\infty(T_E(\mathbb{A}))$, let
$$T^{T_E}(\phi) = a_E \sum_{x \in E^1} \phi(x), \qquad T^{T_E}_{G\text{-reg}}(\phi) = a_E \sum_{x \in E^1, \ x \ne \pm 1} \phi(x).$$

The distribution $T^{T_E}$ is the geometric side of the trace formula of the torus $T_E$. The quotient $T_E(F) \backslash T_E(\mathbb{A})$ is compact, the kernel of $R(\phi)$ is $K(s, t) = \sum_{x \in E^1} \phi(s^{-1} x t)$, and its integral over the diagonal is $T^{T_E}(\phi)$, as for the Selberg trace formula of Chapter 1. The distribution $S^G_{\mathrm{ell}}$ is stable in the sense of Definition 7.2.6: it depends on $f$ only through the stable orbital integrals of the $f_v$.

**Theorem 7.5.6 (stabilization of the regular elliptic terms; Labesse and Langlands).** Let $f = \otimes_v f_v \in C_c^\infty(SL_2(\mathbb{A}))$. Then
$$T^G_{\mathrm{ell}}(f) = S^G_{\mathrm{ell}}(f) + \frac14 \sum_E T^{T_E}_{G\text{-reg}}(f^E),$$
where $E$ runs over the quadratic extensions of $F$. All the sums are finite.

Lean: not stated yet

*Proof.* Group the regular elliptic classes of $G(F)$ into stable classes, that is, by the pairs $(E, \{x, \bar x\})$. By Proposition 7.5.3, the terms of one stable class add up to $\frac{a_E}{2}$ times the sum of $\prod_v SO_\gamma(f_v)$ and $\prod_v O^\kappa_\gamma(f_v)$. The first products add up to $S^G_{\mathrm{ell}}(f)$. By Proposition 7.5.4 the second is $f^E(x)$. Since $f^E(\bar x) = f^E(x)$ and $x \ne \bar x$,
$$\sum_{\{x, \bar x\}} \frac{a_E}{2} f^E(x) = \frac{a_E}{4} \sum_{x \in E^1, \ x \ne \pm 1} f^E(x) = \frac14 \, T^{T_E}_{G\text{-reg}}(f^E).$$
The sum over $E$ is finite by Proposition 7.5.4, and each sum over $x$ is finite because $E^1$ is discrete in $T_E(\mathbb{A})$ and $f^E$ has compact support. $\square$

**Corollary 7.5.7 (a case with no endoscopic terms).** Suppose that for each quadratic extension $E$ of $F$ there is a place $v$ such that $E_v$ is a field and $f_v$ is invariant under conjugation by $GL_2(F_v)$. Then $T^G_{\mathrm{ell}}(f) = S^G_{\mathrm{ell}}(f)$. This holds in particular when $f_v$ is invariant under conjugation by $GL_2(F_v)$ at every place $v$.

Lean: not stated yet

*Proof.* For such $v$, $f_v^E = 0$ by the remark after (7.3.1), so $f^E = 0$. $\square$

This is the case that comes from $GL_2$: if $f$ is the restriction to $SL_2(\mathbb{A})$ of a function that is invariant under conjugation by $GL_2(\mathbb{A})$, the trace formula for $SL_2$ only sees stable data, and it sees the representations of $SL_2(\mathbb{A})$ only through their $GL_2(\mathbb{A})$-orbits, that is, through the packets.

**Remark 7.5.8 (comparison with the formula of Kottwitz).** Kottwitz's general formula, recalled in Section 7.7, writes the regular elliptic part as $\sum_H \iota(G, H) \, ST^H_{\mathrm{ell}}(f^H)$, with the coefficient
$$\iota(G, H) = \tau(G) \, \tau(H)^{-1} \, |\mathrm{Out}(H, s, \xi)|^{-1}.$$
For $G = SL_2$ and $H = T_E$ we have $\tau(G) = 1$ and $\tau(H) = 2$ by Proposition 7.1.13, and $|\mathrm{Out}| = 2$ by Proposition 7.3.4, so $\iota(G, T_E) = \frac14$. The stable trace formula of a torus is its trace formula, and with the Tamagawa measure $a_E = \tau(T_E)$. So in the form of Kottwitz the contribution of $T_E$ is $\iota(G, T_E) \, \tau(T_E) \sum_x f^E(x) = \frac12 \sum_x f^E(x)$, and in Theorem 7.5.6 it is $\frac{a_E}{4} \sum_x f^E(x)$ with $a_E = 2$. The two agree. In our proof the coefficient $\frac{a_E}{4}$ is the product of $a_E$, of the factor $\frac12$ of the average $\frac12 (1 + \eta)$ in Proposition 7.5.3, and of the factor $\frac12$ that comes from the pairs $\{x, \bar x\}$. The last factor is $|\mathrm{Out}(T_E, s_0, \xi_E)|^{-1}$. The factor of the average is one over the order of the group $\mathcal{C} / \ker \eta$ of order $2$, whose characters are the two values $\pm 1$ of $\kappa$. In the formula of Ono used in Proposition 7.1.13, $\tau(T_E) = 2$ is the order of a group of the same kind, $H^1(F, X^*(T_E))$, so this factor is $\tau(T_E)^{-1}$, and it cancels $a_E = \tau(T_E)$.

### The spectral side of the endoscopic terms

For a torus the spectral side is simple. The space $L^2(T_E(F) \backslash T_E(\mathbb{A}))$ is the Hilbert sum of the characters $\theta$ of $T_E(\mathbb{A})$ that are trivial on $T_E(F)$, each with multiplicity one, since the quotient is a compact abelian group. So for $\phi \in C_c^\infty(T_E(\mathbb{A}))$,
$$a_E \sum_{x \in E^1} \phi(x) = \sum_\theta \hat\phi(\theta), \qquad \hat\phi(\theta) = \int_{T_E(\mathbb{A})} \phi(t) \, \theta(t) \, dt.$$
This is a Poisson summation formula, as in Section 1.6. For $\phi = f^E$, the Fourier coefficient factors as $\prod_v \int f_v^E \theta_v$, and by the local character identities, Theorem 7.3.16, each factor is a combination with signs of the characters of the members of the local packet $\Pi_{\theta_v}$. So
$$\widehat{f^E}(\theta) = \prod_v c_v^{-1} \sum_{\sigma_v \in \Pi_{\theta_v}} \epsilon_v(\sigma_v) \Theta_{\sigma_v}(f_v),$$
and the endoscopic term of Theorem 7.5.6 becomes, up to the singular terms $x = \pm 1$, a sum over the automorphic characters $\theta$ of $E^1$ of sums over the global packets $\prod_v \Pi_{\theta_v}$ with the signs $\prod_v \epsilon_v(\sigma_v)$. For a coherent result the constants must satisfy $\prod_v c_v = 1$, and the signs must be normalized compatibly with the global transfer factor. Labesse and Langlands arranged this in [LL79]. We have not checked these normalizations in our conventions.

This is where the multiplicity formula of Section 7.6 comes from. To get it, the identity of Theorem 7.5.6 is not enough. One needs the full trace formula for $SL_2$, with its singular, hyperbolic and unipotent terms on the geometric side and its continuous spectrum on the spectral side, and one needs to stabilize all of it. Labesse and Langlands did this. The singular elliptic terms $\pm 1$ of $SL_2$ are matched with the terms $x = \pm 1$ of the tori, which is why $T^{T_E}_{G\text{-reg}}$ and not $T^{T_E}$ appears above; the hyperbolic and unipotent terms of $SL_2$ are compared with the corresponding terms of the stable formula and with the split torus. The result is an identity of the form
$$T^G(f) = S^G(f) + \frac14 \sum_E T^{T_E}(f^E)$$
between the whole trace formula of $SL_2$, a stable distribution $S^G$, and the trace formulas of the tori, under conditions on $f$ that remove the continuous spectrum, or with the continuous spectrum treated as well. Then one compares spectral sides. The stable part $S^G$ is a sum over the global packets $\Pi(\pi)$ of the stable characters $\prod_v \sum_{\sigma_v \in \Pi(\pi_v)} \Theta_{\sigma_v}(f_v)$, the endoscopic parts are the signed sums above, and the linear independence of characters gives the multiplicity of each representation.
