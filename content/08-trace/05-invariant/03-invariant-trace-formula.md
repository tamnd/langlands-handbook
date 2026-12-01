---
title: The invariant trace formula
nodes: []
sources: [AC89]
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## The invariant trace formula

This section turns the linear form $J$ into an invariant linear form $I$, by the method of Section 5.2. We prove that $I$ is invariant, given the variance formulas, and that its geometric expansion is the expansion of Theorem 5.1.2 with every $J_M(\gamma, f)$ replaced by $I_M(\gamma, f)$. The spectral expansion is more complicated. We describe it, and we prove that its discrete part is invariant. The main theorem is due to Arthur, *The invariant trace formula II. Global theory*, Journal of the American Mathematical Society 1 (1988).

### The global setting

Let $S$ be a finite set of places of $F$ that contains the archimedean places and the places where $G$ is ramified, and such that $K_v$ is hyperspecial for $v \notin S$. As in Section 5.1, a function $f$ on $G(F_S)$ is identified with $f \times \mathbf{1}_{K^S}$ on $G(\mathbb{A})$. We write $\mathcal{H}(G(F_S)^1)$ for the space of restrictions to $G(F_S)^1$ of functions in $\mathcal{H}(G(F_S))$. The linear form $J$ of Chapter 4 is defined on $\mathcal{H}(G(F_S)^1)$ for every such $S$, and it is compatible with enlarging $S$.

The construction of Section 5.2 used functions on all of $G(F_S)$, with the variable $X = H_G(x)$. Here the test functions live on $G(F_S)^1$, the fibre $X = 0$. For a Levi subgroup $M$ and $f \in \mathcal{H}(G(F_S)^1)$, Arthur defines $\phi_M(f)$ as the restriction of the function of Definition 5.2.4 to the representations of $M(F_S)^1$, that is, to the fibre $X \in \mathfrak{a}_{M, S}$ with projection $0$ to $\mathfrak{a}_{G, S}$. The result lies in $\mathcal{I}_{\mathrm{ac}}(M(F_S))$, restricted to the fibres over $\mathfrak{a}_{M, S}^G$. We use the notation $\phi_M(f)$ for it, and we suppress the variable $X$.

For each $M \in \mathcal{L}$ with $M \ne G$, we assume by induction that an invariant linear form $I^M$ on $\mathcal{H}_{\mathrm{ac}}(M(F_S)^1)$ has been defined, and that it is supported on characters: $I^M(h) = \hat I^M(h_M)$ for a linear form $\hat I^M$ on $\mathcal{I}_{\mathrm{ac}}(M(F_S)^1)$. Here $\mathcal{H}_{\mathrm{ac}}(M(F_S)^1)$ is the space of functions on $M(F_S)^1$ whose restriction to each fibre of $H_M : M(F_S)^1 \to \mathfrak{a}_{M, S}^G$ is smooth and compactly supported, and whose support meets only finitely many fibres near each point; the image $\mathcal{I}_{\mathrm{ac}}$ is defined in the same way. The extension of $J^M$ from $\mathcal{H}$ to $\mathcal{H}_{\mathrm{ac}}$ is part of Arthur's theorem.

**Definition 5.3.1 (the invariant linear form $I$).** For $f \in \mathcal{H}(G(F_S)^1)$ put
$$I(f) = J(f) - \sum_{M \in \mathcal{L}, \, M \ne G} w_M \, \hat I^M\big(\phi_M(f)\big), \qquad w_M = \frac{|W_0^M|}{|W_0^G|}.$$

The weights $w_M$ are those of the expansions of Theorems 5.1.2 and 5.1.3. If $G$ is a torus, then $\mathcal{L} = \{G\}$, and $I = J$ is the trace formula of the compact abelian group $G(F) \backslash G(\mathbb{A})^1$.

We need two identities between the weights. For $M \subset L$ in $\mathcal{L}$ put $w_M^L = |W_0^M| / |W_0^L|$. Then
$$w_L \, w_M^L = \frac{|W_0^L|}{|W_0^G|} \cdot \frac{|W_0^M|}{|W_0^L|} = w_M. \tag{1}$$
The second identity is the form of Theorem 5.1.6 for a Levi subgroup: for $L \in \mathcal{L}$, the linear form $J^L$ has the variance formula of Theorem 5.1.6 with $G$ replaced by $L$ and the weights replaced by $w^L$.

**Theorem 5.3.2 (invariance of $I$).** Assume Theorem 5.1.6 and Proposition 5.2.5. Then $I(f^y) = I(f)$ for all $f \in \mathcal{H}(G(F_S)^1)$ and $y \in G(F_S)$.

Lean: not stated yet

*Proof.* We use induction on $\dim \mathfrak{a}_{M_0}^G$, and we assume the theorem, with the support property, for every proper Levi subgroup $L$ in place of $G$. For such $L$ and $h$ on $L(F_S)^1$, put $\phi_L^L(h) = h_L$. Then Definition 5.3.1 for $L$ reads
$$J^L(h) = \sum_{M \in \mathcal{L}^L} w_M^L \, \hat I^M\big(\phi_M^L(h)\big), \tag{2}$$
where $\mathcal{L}^L$ is the set of $M \in \mathcal{L}$ contained in $L$. Fix $f$ and $y$. By Theorem 5.1.6, (2) and (1),
$$J(f^y) - J(f) = \sum_{Q \in \mathcal{F}(M_0), \, Q \ne G} w_{M_Q} J^{M_Q}(f_{Q, y}) = \sum_{Q \in \mathcal{F}(M_0), \, Q \ne G} \ \sum_{M \in \mathcal{L}, \, M \subset M_Q} w_M \, \hat I^M\big(\phi_M^{M_Q}(f_{Q, y})\big).$$
By Proposition 5.2.5, for each $M \ne G$,
$$w_M \Big( \hat I^M\big(\phi_M(f^y)\big) - \hat I^M\big(\phi_M(f)\big) \Big) = \sum_{Q \in \mathcal{F}(M), \, Q \ne G} w_M \, \hat I^M\big(\phi_M^{M_Q}(f_{Q, y})\big).$$
Sum this over $M \ne G$. The pairs $(Q, M)$ in the first double sum satisfy $Q \in \mathcal{F}(M_0)$, $Q \ne G$ and $M \subset M_Q$. The pairs in the second satisfy $M \ne G$, $Q \in \mathcal{F}(M)$ and $Q \ne G$. As in the proof of Theorem 5.2.9 the two sets of pairs are equal: $M \subset M_Q \ne G$ implies $M \ne G$ and $Q \supset M$, and $Q \in \mathcal{F}(M)$ implies $Q \in \mathcal{F}(M_0)$ and $M \subset M_Q$. So the two sums are equal, and $I(f^y) - I(f) = 0$. $\square$

As in Section 5.2, invariance and Theorem 5.2.3 show that the restriction of $I$ to $\mathcal{H}(G(F_S)^1)$ is supported on characters. The extension to $\mathcal{H}_{\mathrm{ac}}(G(F_S)^1)$, which is needed for the next step of the induction, is part of the global theorem of Arthur.

The linear form $I$ depends on $S$ only through the obvious compatibility, and it does not depend on $K$: two admissible maximal compact subgroups are conjugate under $G(F_S)$ at the places where they differ, and $I$ is invariant. Every term of the invariant trace formula below is independent of $K$ in the same sense.

### The geometric side

We now derive the geometric expansion of $I$ from that of $J$. The derivation is formal, given the expansions for the Levi subgroups, but the analytic justification is not. The functions $\phi_M(f)$ are not compactly supported, so one must know that the geometric expansion of $I^M$ holds for functions in $\mathcal{H}_{\mathrm{ac}}(M(F_S)^1)$ whose support is not contained in a fixed compact set. Arthur proves that the expansion holds for these functions as well, with a set $S$ that does not depend on the fibre. We take this as part of the inductive hypothesis.

**Proposition 5.3.3 (the geometric expansion of $I$).** Assume that for every $M \in \mathcal{L}$ with $M \ne G$ and every $h \in \mathcal{H}_{\mathrm{ac}}(M(F_S)^1)$,
$$I^M(h) = \sum_{L \in \mathcal{L}^M} w_L^M \sum_{\gamma \in (L(F))_{L, S}} a^L(S, \gamma) \, \hat I_L^M(\gamma, h_M),$$
and assume Theorem 5.1.2 for $G$, with $S$ large enough for $f$. Then
$$I(f) = \sum_{M \in \mathcal{L}} w_M \sum_{\gamma \in (M(F))_{M, S}} a^M(S, \gamma) \, I_M(\gamma, f).$$

Lean: not stated yet

*Proof.* Apply the hypothesis to $\hat I^M(\phi_M(f))$, for $M \ne G$. Since $\phi_M(f)$ already lies in $\mathcal{I}_{\mathrm{ac}}(M(F_S)^1)$, it plays the role of $h_M$:
$$\hat I^M\big(\phi_M(f)\big) = \sum_{L \in \mathcal{L}^M} w_L^M \sum_{\gamma \in (L(F))_{L, S}} a^L(S, \gamma) \, \hat I_L^M\big(\gamma, \phi_M(f)\big).$$
Insert this and Theorem 5.1.2 into Definition 5.3.1, and use $w_M w_L^M = w_L$:
$$I(f) = \sum_{L \in \mathcal{L}} w_L \sum_{\gamma \in (L(F))_{L, S}} a^L(S, \gamma) \Big( J_L(\gamma, f) - \sum_{M \in \mathcal{L}(L), \, M \ne G} \hat I_L^M\big(\gamma, \phi_M(f)\big) \Big).$$
Here the double sum over $M \ne G$ and $L \subset M$ was rewritten as a double sum over $L$ and $M \in \mathcal{L}(L)$ with $M \ne G$. The coefficient $a^L(S, \gamma)$ is the same in both expansions, since it depends only on $L$, $S$ and $\gamma$. By Definition 5.2.8 the expression in brackets is $I_L(\gamma, f)$. Only finitely many $\gamma$ contribute, for each $L$, by Theorem 5.1.2 and the corresponding finiteness for the Levi subgroups, so the rearrangement is allowed. $\square$

The terms with $M = G$ are $a^G(S, \gamma) f_G(\gamma)$: the elliptic and central terms are unchanged. The terms with $M \ne G$ are the invariant distributions $I_M(\gamma, f)$, with the same global coefficients as before. So the invariant trace formula has the same global coefficients as the noninvariant one, and different local distributions.

### The spectral side

On the spectral side the derivation has the same structure, but the terms are less explicit. Let $t \ge 0$. For $M \in \mathcal{L}$ let $\Pi_{\mathrm{disc}}(M, t)$ be the set of irreducible representations $\pi$ of $M(\mathbb{A})^1$ that occur in the discrete spectrum $L^2_{\mathrm{disc}}(M(F) \backslash M(\mathbb{A})^1)$, unramified outside $S$, with archimedean infinitesimal character of norm $t$. We first isolate the part of the spectral side of Theorem 5.1.3 that is already invariant.

**Definition 5.3.4 (the discrete part).** For $f \in \mathcal{H}(G(F_S)^1)$ and $t \ge 0$ put
$$I_{\mathrm{disc}, t}(f) = \sum_{M \in \mathcal{L}} w_M \sum_{s \in W(M)_{\mathrm{reg}}} |\det(s - 1)_{\mathfrak{a}_M^G}|^{-1} \, \mathrm{tr}\big( M_P(s, 0) \, \rho_{P, t}(0, f) \big),$$
where $P \in \mathcal{P}(M)$, $W(M)$ is the Weyl set $W^G(M)$ of Theorem 5.1.3, the group of elements of $W_0^G$ that normalize $M$ modulo $W_0^M$, and $W(M)_{\mathrm{reg}}$ is the set of $s \in W(M)$ with $\det(s - 1)_{\mathfrak{a}_M^G} \ne 0$.

The term with $M = G$ is $\mathrm{tr} \, R_{\mathrm{disc}, t}(f)$, the trace of $f$ on the part of the discrete spectrum of $G$ with archimedean infinitesimal character of norm $t$. The other terms come from residues and from the points $\lambda = 0$ of the continuous spectrum where an element $s$ of the Weyl set fixes $\lambda$ but does not act trivially on $\mathfrak{a}_M^G$. They are the terms of Theorem 5.1.3 with $L = G$, evaluated at the single point $\lambda = 0$, where no integration takes place.

**Proposition 5.3.5 (the discrete part is invariant).** The linear form $I_{\mathrm{disc}, t}$ is invariant, and
$$I_{\mathrm{disc}, t}(f) = \sum_{\pi} a_{\mathrm{disc}}^G(\pi) \, f_G(\pi_S),$$
where $\pi$ runs over a countable set of irreducible unitary representations of $G(\mathbb{A})^1$, unramified outside $S$, with archimedean infinitesimal character of norm $t$, and $a_{\mathrm{disc}}^G(\pi)$ are complex numbers. For only finitely many $\pi$ with a given $K_S$-type is $a_{\mathrm{disc}}^G(\pi) \ne 0$.

Lean: not stated yet

*Proof.* Let $s \in W(M)_{\mathrm{reg}}$. In Theorem 5.1.3 the operator $M_P(s, \lambda)$ acts on the space of $\rho_P(\lambda)$, and it intertwines $\rho_P(\lambda)$ with $\rho_P(s \lambda)$; this is the functional equation of Eisenstein series. At $\lambda = 0$ we have $s \lambda = \lambda$, so $M_P(s, 0)$ intertwines $\rho_P(0)$ with itself. So $\rho_{P, t}(0, y) M_P(s, 0) = M_P(s, 0) \rho_{P, t}(0, y)$ for $y \in G(F_S)$. Since $\rho_{P, t}(0, f^y) = \rho_{P, t}(0, y)^{-1} \rho_{P, t}(0, f) \rho_{P, t}(0, y)$, and the operator $\rho_{P, t}(0, f)$ has finite rank on each $K_S$-isotypic subspace, the trace is invariant:
$$\mathrm{tr}\big(M_P(s, 0) \rho_{P, t}(0, f^y)\big) = \mathrm{tr}\big(\rho_{P, t}(0, y) M_P(s, 0) \rho_{P, t}(0, y)^{-1} \rho_{P, t}(0, f)\big) = \mathrm{tr}\big(M_P(s, 0) \rho_{P, t}(0, f)\big).$$
For the expansion, decompose $\rho_{P, t}(0)$ into irreducible representations. It is induced from the discrete spectrum of $M$ with the given norm $t$, and for each $K_S$-type only finitely many automorphic representations of $M$ contribute, by the finiteness of the multiplicities and the finiteness of the discrete spectrum with given infinitesimal character and $K$-type. The operator $M_P(s, 0)$ commutes with $\rho_{P, t}(0)$, so it preserves the isotypic components. On an isotypic component $\pi$, the trace of $M_P(s, 0) \rho_{P, t}(0, f)$ is the trace of a finite matrix, the restriction of $M_P(s, 0)$ to the multiplicity space, times $\mathrm{tr} \, \pi(f)$. Since $f$ is a function on $G(F_S)^1$ extended by $\mathbf{1}_{K^S}$, this is $\mathrm{tr} \, \pi_S(f)$, the value of $f_G$ at the component $\pi_S$. $\square$

The coefficients $a_{\mathrm{disc}}^G(\pi)$ are the multiplicities in the discrete spectrum, for the terms with $M = G$, corrected by the traces of the operators $|\det(s - 1)|^{-1} M_P(s, 0)$ on the multiplicity spaces for $M \ne G$. For $G = PGL_2$, the terms with $M = T$ give $w_T \cdot \frac12 \sum_{\mu^2 = 1} \mathrm{tr}(M(0) I(\mu, 0, f))$, with $w_T = \frac12$ and $|\det(w - 1)| = 2$, and $M(0) = \epsilon_\mu$ by Proposition 3.6.3. So $a_{\mathrm{disc}}^G(I(\mu, 0)) = \frac14 \epsilon_\mu$ for $\mu^2 = 1$. These are the representations that are not in the discrete spectrum but contribute to $I_{\mathrm{disc}}$.

The rest of the spectral side of Theorem 5.1.3 consists of the integrals over $\lambda \in i \mathfrak{a}_L^* / i \mathfrak{a}_G^*$ for $L \ne G$. Arthur writes each global intertwining operator as a product
$$M_{Q|P}(\pi_\lambda) = r_{Q|P}(\pi_\lambda) \, R_{Q|P}(\pi_\lambda),$$
where $r_{Q|P}(\pi_\lambda)$ is a global normalizing factor, a product of ratios of automorphic $L$-functions for $GL_n$, and $R_{Q|P}(\pi_\lambda) = \bigotimes_v R_{Q|P}(\pi_{v, \lambda})$ is the product of the local normalized operators of Section 5.2. The logarithmic derivative of a product is a sum, and the operator $\mathcal{M}_L(P, \lambda)$ of Theorem 5.1.3 is the value at $L$ of a product of $(G, L)$-families. By the product formula for $(G, M)$-families, it becomes a sum of terms, each the product of a logarithmic derivative of global normalizing factors, which is a scalar and invariant, and a local weighted character at the places of $S$, which is not. Exactly as for the geometric side, Arthur subtracts the terms $w_M \hat I^M(\phi_M(f))$, using the spectral expansion of $\hat I^M$, and the local weighted characters are replaced by the invariant distributions $I_M(\pi, X, f)$ of Section 5.2.

**Theorem 5.3.6 (the invariant trace formula).** Let $S$ be large enough for $f \in \mathcal{H}(G(F_S)^1)$ in the sense of Theorem 5.1.2. Then $I(f)$ equals both
$$\sum_{M \in \mathcal{L}} w_M \sum_{\gamma \in (M(F))_{M, S}} a^M(S, \gamma) \, I_M(\gamma, f)$$
and
$$\sum_{t \ge 0} \sum_{M \in \mathcal{L}} w_M \int_{\Pi(M, t)} a^M(\pi) \, I_M(\pi, f) \, d\pi.$$
Here $\Pi(M, t)$ is the set of representations $\pi_\lambda$ of $M(F_S)$ obtained from the components at $S$ of the representations in the discrete part of $M$ with norm $t$, twisted by $\lambda \in i \mathfrak{a}_M^* / i \mathfrak{a}_G^*$, with the measure $d\pi$ that is the counting measure on the discrete parameter times Lebesgue measure on $\lambda$; $a^M(\pi)$ is a global coefficient built from the coefficients $a_{\mathrm{disc}}^L$ of Levi subgroups $L \subset M$ and from logarithmic derivatives of global normalizing factors; and $I_M(\pi, f)$ is the invariant distribution of Section 5.2 at the point $X = 0$. The sum over $t$ converges absolutely.

Lean: not stated yet

This is the main theorem of Arthur, *The invariant trace formula II. Global theory*, and of the section of Arthur's notes on the invariant trace formula. Arthur proved the convergence of the sum over $t$ in a weaker form, and used it in that form. The absolute convergence of the spectral side of the noninvariant formula, and with it of the invariant one, is the theorem of Finis, Lapid and Müller cited after Theorem 5.1.3; for $GL_n$ the earlier trace class theorem of Müller, *The trace class conjecture in the theory of automorphic forms*, Annals of Mathematics 130 (1989), is the main input. The term with $M = G$ and the terms of the discrete part combine into $\sum_t I_{\mathrm{disc}, t}(f)$: for $M = G$ the integral over $\Pi(G, t)$ is a sum, $a^G(\pi) = a_{\mathrm{disc}}^G(\pi)$, and $I_G(\pi, f) = f_G(\pi)$. So the spectral side has the form
$$\sum_{t \ge 0} \Big( I_{\mathrm{disc}, t}(f) + \sum_{M \ne G} w_M \int_{\Pi(M, t)} a^M(\pi) \, I_M(\pi, f) \, d\pi \Big).$$
The terms with $M \ne G$ involve the representations $\pi$ through the distributions $I_M(\pi, f)$ only, and these vanish when $\pi$ is tempered, by Proposition 5.2.11. They do not vanish in general, because the local components of automorphic representations need not be tempered.

**Remark 5.3.7 (what is explicit).** In the invariant trace formula, the terms with $M = G$ are explicit on both sides: $a^G(S, \gamma) f_G(\gamma)$ on the geometric side, with $a^G(S, \gamma)$ a volume for regular elliptic $\gamma$, and $I_{\mathrm{disc}, t}(f)$ on the spectral side. The terms with $M \ne G$ are explicit up to two kinds of objects: the global coefficients $a^M(S, \gamma)$ for nonregular $\gamma$, which are not known in general, and the local distributions $I_M(\gamma, f)$ and $I_M(\pi, f)$, which are defined by the induction of Section 5.2. The comparison of two trace formulas, as in the stabilization of the trace formula or in the comparisons of Section 5.6, proceeds by matching the local distributions through the transfer of functions, and the global coefficients through their definitions. The simple trace formula of Section 5.5 avoids both, by choosing $f$ so that all terms with $M \ne G$ vanish.

### A consistency check for $PGL_2$

For $G = PGL_2$ we have $\mathcal{L} = \{T, G\}$, $w_T = \frac12$, and Definition 5.3.1 reads
$$I(f) = J(f) - \tfrac12 \hat I^T\big(\phi_T(f)\big).$$
The torus $T \cong GL_1$ has $\mathcal{L}^T = \{T\}$, so $I^T = J^T$ is the trace formula of the torus. For a function $h$ on $T(F_S)$, extended by the characteristic functions of $T(\mathcal{O}_v)$ outside $S$, it is $\hat I^T(h) = \sum_{\alpha \in T(F)} h(\alpha)$, a sum which is finite for each fibre. Section 5.4 makes this precise and shows that $I(f) = J(f) - \frac12 \sum_{\alpha \in F^\times} h(\alpha)$, where $h$ is the function on $\mathbb{A}^\times$ obtained from the local functions $\phi_{T, v}(f_v)$ and the constant terms $f_{w, B}$. Proposition 5.3.3 then gives the geometric expansion
$$I(f) = \mathrm{vol}(X_G) f(1) + \sum_{\{\gamma\} \ \mathrm{ell}} \mathrm{vol}(G_\gamma(F) \backslash G_\gamma(\mathbb{A})) \, O_\gamma(f) + \frac12 \sum_{\alpha \ne 1} I_T(\alpha, f) + I_{\mathrm{unip}}(f),$$
where the first two terms are the terms with $M = G$ and regular or central $\gamma$, the third collects the terms with $M = T$ and $\alpha \ne 1$, and $I_{\mathrm{unip}}(f)$ collects the unipotent terms. Section 5.4 derives this formula directly from Theorem 3.6.1, without Proposition 5.3.3, and computes each term.
