---
title: Local matching of orbital integrals
nodes: [LG7NVV7NSF]
sources: [JL70, BH06]
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## Local matching of orbital integrals

This section compares the local groups $G_v = PGL_2(F_v)$ and $G'_v = D_v^\times / F_v^\times$ at a place $v$ where $D_v$ is a division algebra. The regular elliptic conjugacy classes of the two groups correspond. A function on $G'_v$ and a function on $G_v$ *match* when their orbital integrals agree up to the sign $-1$ on corresponding classes and the hyperbolic orbital integrals of the function on $G_v$ vanish. With the Weyl integration formula this gives $\mathrm{tr} \, \pi(f) = \mathrm{tr} \, \pi'(f')$ when the characters satisfy $\Theta_\pi = -\Theta_{\pi'}$, which is the identity of the local Jacquet-Langlands correspondence. We state the existence of matching functions and the identity $f(1) = f'(1)$ for compatible measures, and we check this identity on the Steinberg representation.

In this section $v$ is a fixed real or finite place of $F$ with $D_v$ a division algebra. We write $k = F_v$, so $G_v = PGL_2(k)$ and $G'_v = D_v^\times / k^\times$, a compact group. If $k$ is finite over $\mathbb{Q}_p$ we write $q$ for the order of its residue field.

### Matching classes and tori

**Definition 2.4.1 (matching elements).** Let $\gamma \in G_v$ be regular elliptic and $\gamma' \in G'_v$. We say that $\gamma$ and $\gamma'$ *match* if they have lifts $\tilde\gamma \in GL_2(k)$ and $\tilde\gamma' \in D_v^\times$ with the same characteristic polynomial, the reduced characteristic polynomial for $\tilde\gamma'$.

By Proposition 3.5.2 of Volume 6, each regular elliptic $\tilde\gamma$ matches some $\tilde\gamma' \in D_v^\times$, unique up to conjugation, and every $\tilde\gamma' \in D_v^\times \smallsetminus k^\times$ matches a regular elliptic $\tilde\gamma$, unique up to conjugation. The reason is that every quadratic field extension $E$ of $k$ embeds both in $M_2(k)$ and in $D_v$, and the theorem of Skolem and Noether makes the embeddings unique up to conjugation. Passing to the quotients by $k^\times$, matching is a bijection between the regular elliptic conjugacy classes of $G_v$ and the conjugacy classes of $G'_v$ other than the class of $1$. The Lean project has this notion as `Langlands.IsMatching`, with `Langlands.IsRegularElliptic` for the elements of $GL_2(k)$.

For a quadratic extension $E$ of $k$ let $T_E = E^\times / k^\times$. A choice of embeddings $E \to M_2(k)$ and $E \to D_v$ identifies $T_E$ with a maximal torus of $G_v$ and with a maximal torus of $G'_v$, and every elliptic maximal torus of either group arises in this way, from an $E$ that is unique up to isomorphism. For $\gamma$ and $\gamma'$ matching, generating $E$, the centralizers $G_{v, \gamma}$ and $G'_{v, \gamma'}$ are isomorphic. Both are $T_E$ if the trace of $\tilde\gamma$ is not $0$, and both are an extension of $\mathbb{Z}/2$ by $T_E$, with the nontrivial element acting on $T_E$ by the Galois automorphism of $E$, if the trace is $0$; this is the local form of Proposition 2.2.6, part 3. We fix a Haar measure on each $T_E$, and we give each centralizer the measure that restricts to it, on both sides. The number of elliptic tori up to conjugacy is finite: it is the number of quadratic extensions of $k$, which is $|k^\times / k^{\times 2}| - 1$.

The orbital integral of $f \in C_c^\infty(G_v)$ at a regular semisimple $\gamma$ is $O_\gamma(f) = \int_{G_{v, \gamma} \backslash G_v} f(x^{-1} \gamma x) \, dx$, as in Section 2.3, and for $f' \in C^\infty(G'_v)$ and $\gamma' \neq 1$ it is $O_{\gamma'}(f') = \int_{G'_{v, \gamma'} \backslash G'_v} f'(x^{-1}\gamma' x) \, dx$.

**Definition 2.4.2 (matching functions).** Let $f \in C_c^\infty(G_v)$ and $f' \in C^\infty(G'_v)$. We say that $f$ and $f'$ *match* if:
1. $O_\gamma(f) = 0$ for every split regular semisimple $\gamma \in G_v$, and
2. $O_\gamma(f) = -O_{\gamma'}(f')$ whenever $\gamma \in G_v$ is regular elliptic and $\gamma' \in G'_v$ matches $\gamma$.

If we replace the centralizers by the tori $T_E$ in the definition of the orbital integrals, both sides of condition 2 are multiplied by the same factor, so the notion does not depend on this choice.

### Characters and traces

Let $\pi$ be an irreducible admissible representation of $G_v$. By a theorem of Harish-Chandra (see Volume 6, Section 3.5, for the $p$-adic case) there is a locally integrable function $\Theta_\pi$ on $G_v$, smooth on the regular semisimple set and invariant under conjugation, with $\mathrm{tr} \, \pi(f) = \int_{G_v} f(g)\Theta_\pi(g) \, dg$ for $f \in C_c^\infty(G_v)$. For an irreducible representation $\pi'$ of the compact group $G'_v$, $\Theta_{\pi'}(x) = \mathrm{tr} \, \pi'(x)$. For $t \in G_v$ regular semisimple, with a lift of eigenvalues $t_1 \neq t_2$, put $D(t) = (t_1 - t_2)^2 / (t_1 t_2)$, which depends only on $t$. For $t' \in G'_v$ put $D(t') = D(t)$ for a matching $t$.

**Proposition 2.4.3 (Weyl integration formula).** For $f \in C_c^\infty(G_v)$,
$$\int_{G_v} f(g) \, dg = \frac{1}{2}\int_{T_v} |D(t)|_v \, O^{T}_t(f) \, dt + \sum_E \frac{1}{2}\int_{T_E} |D(t)|_v \, O^{T_E}_t(f) \, dt,$$
where $T_v$ is the diagonal torus, $E$ runs over the quadratic extensions of $k$, and $O^T_t(f) = \int_{T \backslash G_v} f(x^{-1}tx) \, dx$. The same formula holds for $f' \in C^\infty(G'_v)$, without the term of $T_v$:
$$\int_{G'_v} f'(x) \, dx = \sum_E \frac{1}{2}\int_{T_E} |D(t)|_v \, O^{T_E}_t(f') \, dt.$$

Lean: not stated yet

*Proof.* This is the Weyl integration formula of Harish-Chandra, for which see Harish-Chandra, *Harmonic analysis on reductive p-adic groups*, Lecture Notes in Mathematics 162 (1970), and, for real groups, Knapp, *Representation theory of semisimple groups*, Princeton University Press (1986). The map $(T \backslash G_v) \times T_{\mathrm{reg}} \to G_v$, $(x, t) \mapsto x^{-1}tx$, is a covering of degree $|N(T)/T| = 2$ onto the set of the regular elements that are conjugate into $T$, with Jacobian $|D(t)|_v$, and the regular semisimple elements form a set of full measure. For the compact group $G'_v$ the same argument works, and the set of regular elements is $G'_v \smallsetminus \{1\}$, of full measure.

**Proposition 2.4.4 (traces of matching functions).** Let $f$ and $f'$ match. Let $\pi$ be an irreducible admissible representation of $G_v$ and $\pi'$ an irreducible representation of $G'_v$ with $\Theta_\pi(\gamma) = -\Theta_{\pi'}(\gamma')$ whenever $\gamma$ and $\gamma'$ match. Then $\mathrm{tr} \, \pi(f) = \mathrm{tr} \, \pi'(f')$. If $\pi$ is an irreducible principal series, then $\mathrm{tr} \, \pi(f) = 0$.

Lean: not stated yet

*Proof.* Apply Proposition 2.4.3 to the function $g \mapsto f(g)\Theta_\pi(g)$. This needs a small approximation argument, since $\Theta_\pi$ is only locally integrable, but the formula holds for $f\Theta_\pi$ because $|D|_v^{1/2}\Theta_\pi$ is locally bounded (Harish-Chandra). Since $\Theta_\pi$ is invariant under conjugation, $O^T_t(f\Theta_\pi) = \Theta_\pi(t) O^T_t(f)$. The term of $T_v$ vanishes because $O_t(f) = 0$ for $t$ split regular. So
$$\mathrm{tr} \, \pi(f) = \sum_E \frac{1}{2}\int_{T_E} |D(t)|_v \Theta_\pi(t) O^{T_E}_t(f) \, dt = \sum_E \frac{1}{2}\int_{T_E} |D(t')|_v \big(-\Theta_{\pi'}(t')\big)\big(-O^{T_E}_{t'}(f')\big) \, dt',$$
using the identification of $T_E$ in $G_v$ with $T_E$ in $G'_v$, which matches $t$ with $t'$. The right side is $\int_{G'_v} f'\Theta_{\pi'} = \mathrm{tr} \, \pi'(f')$ by Proposition 2.4.3 for $G'_v$. If $\pi$ is a principal series, $\Theta_\pi$ vanishes on the regular elliptic set (Volume 6, Example 3.5.4, and Exercise 6), so the same computation gives $0$.

**Corollary 2.4.5 (one-dimensional representations).** Let $f$ and $f'$ match, and let $\eta$ be a character of $k^\times$ with $\eta^2 = 1$. Then
$$\int_{G_v} f(g) \eta(\det g) \, dg = -\int_{G'_v} f'(x)\eta(\mathrm{Nrd}(x)) \, dx.$$

Lean: not stated yet

*Proof.* The functions $\eta \circ \det$ on $G_v$ and $\eta \circ \mathrm{Nrd}$ on $G'_v$ are well defined, because $\eta$ is trivial on squares. They are the characters of one-dimensional representations, and they take the same value on matching elements, since $\det \tilde\gamma = \mathrm{Nrd}\,\tilde\gamma'$. So $\Theta_{\eta \circ \det}(\gamma) = +\Theta_{\eta \circ \mathrm{Nrd}}(\gamma')$, and the computation in the proof of Proposition 2.4.4 gives the sign $-1$.

The sign in Corollary 2.4.5 is the reason why the trivial representation of $G'_v$ does not correspond to the trivial representation of $G_v$. Its character has the wrong sign. The representation of $G_v$ whose character on the elliptic set is $-1$ is the Steinberg representation, by Example 3.5.4 of Volume 6.

### The local correspondence

**Theorem 2.4.6 (the local Jacquet-Langlands correspondence).** There is a unique bijection $\mathrm{JL}$ from the set of isomorphism classes of the discrete series representations of $G_v$ (the irreducible representations of $GL_2(k)$ that are square integrable modulo the center, with trivial central character) onto the set of isomorphism classes of irreducible representations of $G'_v$ such that
$$\Theta_\pi(\gamma) = -\Theta_{\mathrm{JL}(\pi)}(\gamma')$$
whenever $\gamma$ and $\gamma'$ match. For $k$ nonarchimedean it maps $\eta\mathrm{St}$ to $\eta \circ \mathrm{Nrd}$ for each character $\eta$ with $\eta^2 = 1$, and it maps the supercuspidal representations onto the representations of dimension at least $2$. For $k = \mathbb{R}$ it maps the discrete series representation $D_k$ of weight $k$, with $k \ge 2$ even, to the representation $\mathrm{Sym}^{k-2}$ of $SO(3) = \mathbb{H}^\times / \mathbb{R}^\times$, of dimension $k - 1$.

Node: LG7NVV7NSF · Lean: `Langlands.JacquetLanglandsGL2`

*Proof.* For $k$ nonarchimedean this is Theorem 3.5.3 of Volume 6, restricted to the trivial central character. Volume 6 states the existence with a reference to [JL70, Chapter III] and [BH06, Chapter 13], and proves the uniqueness. The Lean statement `Langlands.JacquetLanglandsGL2` covers this case, as a statement without proof. For $k = \mathbb{R}$ the representations of $SO(3)$ are the representations $\mathrm{Sym}^{2m}$ of $SU(2)$ that are trivial on $\pm 1$, of dimension $2m + 1$, for $m \ge 0$. On the elliptic torus, with $r_\theta$ the image of the rotation by $\theta$, Harish-Chandra's formula gives $\Theta_{D_k}(r_\theta) = -\sin((k-1)\theta)/\sin\theta$, and the matching element of $\mathbb{H}^\times$ has the eigenvalues $e^{\pm i\theta}$ in $SU(2)$, where the Weyl character formula gives $\mathrm{tr} \, \mathrm{Sym}^{k-2} = \sin((k-1)\theta)/\sin\theta$. These characters determine the representations on both sides, so $\mathrm{JL}$ exists and is unique.

**Example 2.4.7 (weight 2).** For $k = \mathbb{R}$ and weight $2$, $\Theta_{D_2} = -1$ on the elliptic set, and $\mathrm{JL}(D_2)$ is the trivial representation of $SO(3)$. This is the real analogue of the Steinberg representation: there is an exact sequence $0 \to D_2 \to \mathcal{I} \to 1 \to 0$ for an induced representation $\mathcal{I}$ of $PGL_2(\mathbb{R})$, and the character of $\mathcal{I}$ vanishes on the elliptic set. The modular forms of weight $2$ correspond to the functions on a definite quaternion algebra that are invariant under $SO(3)$ at infinity. This is the case of Section 2.6.

### Existence of matching functions

**Theorem 2.4.8 (matching functions).** Let $v$ be a place with $D_v$ a division algebra.
1. For each $f' \in C^\infty(G'_v)$ there is $f \in C_c^\infty(G_v)$ that matches $f'$.
2. For each $f \in C_c^\infty(G_v)$ with vanishing hyperbolic orbital integrals there is $f' \in C^\infty(G'_v)$ that matches $f$.
3. Normalize the Haar measures on $G_v$ and on $G'_v$ so that the formal degree of each discrete series $\pi$ is $\dim \mathrm{JL}(\pi) / \mathrm{vol}(G'_v)$. Then $f(1) = f'(1)$ whenever $f$ and $f'$ match.

Lean: not stated yet

*Proof.* Part 3 follows from the other results of this section and from the Plancherel formula. On the compact group $G'_v$ the Plancherel formula is
$$f'(1) = \frac{1}{\mathrm{vol}(G'_v)} \sum_{\pi'} \dim(\pi') \, \mathrm{tr} \, \pi'(f'),$$
by the Peter-Weyl theorem (Proposition 1.6.4 of Chapter 1). On $G_v$ the Plancherel formula of Harish-Chandra writes $f(1)$ as the sum over the discrete series of $d(\pi)\,\mathrm{tr}\,\pi(f)$, with the formal degree $d(\pi)$, plus an integral of $\mathrm{tr}\,\pi(f)$ over the tempered irreducible principal series with respect to the Plancherel measure. When $f$ matches $f'$, the integral vanishes by Proposition 2.4.4, and $\mathrm{tr} \, \pi(f) = \mathrm{tr} \, \mathrm{JL}(\pi)(f')$ for each discrete series $\pi$, by Proposition 2.4.4 and Theorem 2.4.6. Since $\mathrm{JL}$ is a bijection, the two formulas agree term by term, and $f(1) = f'(1)$. That the normalization of part 3 is possible is property 4 of Theorem 3.5.3 of Volume 6.

For parts 1 and 2 we give a sketch. An orbital integral of $f'$ is a function on the set $G'_v \smallsetminus \{1\}$ that is invariant under conjugation and smooth. Restricted to an elliptic torus $T_E$, it is a smooth function on $T_E \smallsetminus \{1\}$ that is invariant under the Galois automorphism. The theorem of Harish-Chandra on the image of the orbital integral map (for $p$-adic groups proved by Vignéras and by Kazhdan, for real groups by Bouaziz) characterizes the families of functions $t \mapsto O_t(f)$ on the tori of $G_v$ as the smooth invariant functions with compact support modulo the center that have a prescribed singular behaviour near the singular set. Away from $1$, there is no condition: a smooth function on the regular elliptic set with compact support in it is the orbital integral of a function supported near the corresponding classes, by the submersion principle of Harish-Chandra. So it remains to treat a neighbourhood of $1$. Near $1$, the germ expansion of Shalika writes $O_t(f)$ for $f$ on $G_v$ as $a \, \Gamma_1(t) + b \, \Gamma_u(t)$, where $\Gamma_1$ and $\Gamma_u$ are the germs of the trivial and the regular unipotent class, and $b$ is a multiple of the unipotent orbital integral of $f$. The vanishing of the hyperbolic orbital integrals forces $b = 0$, as in the sketch of Theorem 2.3.8, and on the side of $G'_v$ there is only the trivial class, so $O_{t'}(f')$ is a constant times a germ $\Gamma'_1$ near $1$. So the condition near $1$ is one linear condition on each side, and it is met by adding a multiple of the function that matches the constant function, that is, a pseudo-coefficient of the Steinberg representation (Example 2.4.9), for which the matching can be checked directly. At the real place the role of the pseudo-coefficients is played by those of Clozel and Delorme. See [JL70, Chapter III], Kottwitz, *Sign changes in harmonic analysis on reductive groups*, Transactions of the AMS 278 (1983), and Langlands, *Base change for GL(2)*, Annals of Mathematics Studies 96 (1980), Section 5.

The proof of part 3 shows how to compute a function that matches a given $f'$, at the level of the traces. If $f' = \dim(\sigma) \overline{\Theta_\sigma} / \mathrm{vol}(G'_v)$ for an irreducible $\sigma$ of $G'_v$, then $\mathrm{tr} \, \pi'(f') = 1$ for $\pi' \cong \sigma$ and $0$ for the other $\pi'$, by the orthogonality of characters, so a matching $f$ satisfies $\mathrm{tr} \, \pi(f) = 1$ for $\pi = \mathrm{JL}^{-1}(\sigma)$ and $\mathrm{tr} \, \pi(f) = 0$ for all other tempered irreducible $\pi$. Such an $f$ is called a *pseudo-coefficient* of $\mathrm{JL}^{-1}(\sigma)$.

**Example 2.4.9 (the Steinberg representation and the volume of D).** Let $k$ be nonarchimedean, and give $G_v$ the measure with $\mathrm{vol}(PGL_2(\mathcal{O}_k)) = 1$. We compute the volume of $G'_v$ for the normalization of Theorem 2.4.8, part 3, and we find $\mathrm{vol}(G'_v) = 2/(q - 1)$.

The group $G_v$ acts on its tree $\mathcal{X}$, transitively on the vertices, with stabilizer $PGL_2(\mathcal{O}_k)$, and transitively on the edges. The stabilizer of an edge is the normalizer $N(I)$ of the Iwahori subgroup $I$. It contains $I$ with index $2$, and its element $\left(\begin{smallmatrix} 0 & 1 \\ \varpi & 0 \end{smallmatrix}\right)$ exchanges the two ends. Since $[PGL_2(\mathcal{O}_k) : I] = q + 1$, we have $\mathrm{vol}(I) = 1/(q+1)$ and $\mathrm{vol}(N(I)) = 2/(q+1)$. Let $\epsilon$ be the character of $N(I)$ that is $-1$ on the elements that exchange the ends. The function
$$f_{\mathrm{EP}} = \frac{1_{PGL_2(\mathcal{O}_k)}}{\mathrm{vol}(PGL_2(\mathcal{O}_k))} - \frac{\epsilon \cdot 1_{N(I)}}{\mathrm{vol}(N(I))}$$
is the Euler-Poincaré function of Kottwitz. For an irreducible representation $\pi$ of $G_v$, $\mathrm{tr} \, \pi(f_{\mathrm{EP}}) = \dim \pi^{PGL_2(\mathcal{O}_k)} - \dim \pi^{N(I), \epsilon}$, where $\pi^{N(I), \epsilon}$ is the subspace on which $N(I)$ acts by $\epsilon$. This is $1$ for the trivial representation, $-1$ for the Steinberg representation, and $0$ for the other irreducible tempered representations; for example, an unramified principal series has a fixed line under $PGL_2(\mathcal{O}_k)$ and a fixed plane under $I$ on which the element $\left(\begin{smallmatrix} 0 & 1 \\ \varpi & 0 \end{smallmatrix}\right)$ exchanges the two functions supported on the two Iwahori cells, so it has the eigenvalues $1$ and $-1$. The Steinberg representation has an $I$-fixed line on which this element acts by $-1$, and the representations without $I$-fixed vectors give $0$. So $-f_{\mathrm{EP}}$ has the traces of a pseudo-coefficient of $\mathrm{St}$, and it has trace $-1$ on the trivial representation, as Corollary 2.4.5 predicts for a function that matches $1/\mathrm{vol}(G'_v)$. By the Plancherel formula as in the proof of Theorem 2.4.8, the value at $1$ of a pseudo-coefficient of $\mathrm{St}$ is $d(\mathrm{St})$, so
$$d(\mathrm{St}) = -f_{\mathrm{EP}}(1) = \frac{1}{\mathrm{vol}(N(I))} - \frac{1}{\mathrm{vol}(PGL_2(\mathcal{O}_k))} = \frac{q + 1}{2} - 1 = \frac{q - 1}{2}.$$
The normalization of Theorem 2.4.8, part 3, says that $d(\mathrm{St}) = \dim(1)/\mathrm{vol}(G'_v)$, so $\mathrm{vol}(G'_v) = 2/(q - 1)$.

This agrees with the volumes of the Tamagawa measures. For the invariant differential forms of top degree on $PGL_2$ and on $D^\times / \mathbb{G}_m$ that correspond under an inner twist, the local measures give $\mathrm{vol}(PGL_2(\mathcal{O}_k)) = 1 - q^{-2}$, and they give the units $\mathcal{O}_{D_v}^\times$ of the maximal order the volume $q^{-1}(1 - q^{-2})$ in $D_v^\times$, so that the compact open subgroup $\mathcal{O}_{D_v}^\times k^\times / k^\times$ has the volume $q^{-1}(1 - q^{-2}) / (1 - q^{-1}) = (q + 1)/q^2$, and $G'_v$, which contains it with index $2$, has the volume $2(q + 1)/q^2$. The ratio is
$$\frac{\mathrm{vol}(G'_v)}{\mathrm{vol}(PGL_2(\mathcal{O}_k))} = \frac{2(q+1)/q^2}{(q^2 - 1)/q^2} = \frac{2}{q - 1},$$
as above. So the transfer of measures by the invariant forms is the normalization of part 3. This is a case of the general results of Kottwitz on the transfer of Haar measures between inner forms (Kottwitz, *Tamagawa numbers*, Annals of Mathematics 127, 1988).
