---
title: First examples
nodes: []
sources: []
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## First examples

This section computes both sides of the trace formula in three cases where everything is explicit: a finite group, a compact group, and a torus. In each case the formula is a classical theorem. For finite groups it is the formula of Frobenius for an induced character. For compact groups it is a consequence of the theorem of Peter and Weyl. For tori it is the Poisson summation formula. The examples show what the two sides measure, and they are the models for the surfaces of Section 1.8.

### Finite groups

Let $G$ be a finite group with the counting measure, and let $H$ be a subgroup. Then $H$ is a uniform lattice, $L^2(H \backslash G)$ is the permutation representation of $G$ on the functions on $H \backslash G$, and this is the induced representation $\mathrm{Ind}_H^G \mathbf{1}$. Each function on $G$ is a sum of convolutions, since $f = f * \delta_1$, so Theorem 1.5.2 applies to each $f$. By Example 1.3.7 the geometric side is
$$\sum_{\{\gamma\}_H} \frac{|G_\gamma|}{|H_\gamma|} \sum_{y \in \gamma^G} f(y),$$
where $\{\gamma\}_H$ runs over the conjugacy classes of $H$, $G_\gamma$ and $H_\gamma$ are the centralizers of $\gamma$ in $G$ and in $H$, and $\gamma^G$ is the conjugacy class of $\gamma$ in $G$. For an irreducible representation $\pi$ the trace of $\pi(f) = \sum_x f(x) \pi(x)$ is $\sum_x f(x) \chi_\pi(x)$, where $\chi_\pi$ is the character.

**Proposition 1.6.1 (Frobenius).** Let $\chi$ be the character of $\mathrm{Ind}_H^G \mathbf{1}$ and let $c$ be a conjugacy class of $G$. Then
$$\chi(c) = \frac{|G| \, |c \cap H|}{|H| \, |c|}.$$

Lean: not stated yet

*Proof.* Apply the trace formula to the indicator function $f = \mathbf{1}_c$. The spectral side is $\sum_\pi m(\pi) \sum_{x \in c} \chi_\pi(x) = |c| \sum_\pi m(\pi) \chi_\pi(c) = |c| \, \chi(c)$. On the geometric side, the inner sum $\sum_{y \in \gamma^G} f(y)$ is $|c|$ if $\gamma \in c$ and $0$ otherwise. So the geometric side is $|c| \sum |G_\gamma| / |H_\gamma|$, where the sum is over the $H$-classes contained in $c \cap H$. For $\gamma \in c$ we have $|G_\gamma| = |G| / |c|$, and the $H$-class of $\gamma$ has $|H| / |H_\gamma|$ elements. So
$$\sum_{\{\gamma\}_H \subset c \cap H} \frac{|G_\gamma|}{|H_\gamma|} = \frac{|G|}{|c|} \sum_{\{\gamma\}_H \subset c \cap H} \frac{|\gamma^H|}{|H|} = \frac{|G| \, |c \cap H|}{|c| \, |H|}.$$
Divide both sides by $|c|$. $\square$

Here the two sides are dual sets of data. The spectral side gives the multiplicities $m(\pi)$, and the geometric side gives the numbers $|c \cap H|$. The character table of $G$ is invertible, so either set of data determines the other. This gives a criterion for two permutation representations to be isomorphic.

**Corollary 1.6.2 (Gassmann).** Let $H_1$ and $H_2$ be subgroups of a finite group $G$. Then $L^2(H_1 \backslash G) \cong L^2(H_2 \backslash G)$ as representations of $G$ if and only if $|c \cap H_1| = |c \cap H_2|$ for each conjugacy class $c$ of $G$.

Lean: not stated yet

*Proof.* Two representations of a finite group are isomorphic if and only if they have the same character. By Proposition 1.6.1 the characters are equal if and only if $|c \cap H_1| / |H_1| = |c \cap H_2| / |H_2|$ for each $c$. Both conditions imply $|H_1| = |H_2|$: the first by comparing the dimensions $|G| / |H_i|$, the second by summing over $c$. $\square$

**Example 1.6.3 (a Gassmann pair).** In the symmetric group $S_6$ let
$$H_1 = \{1, (12)(34), (13)(24), (14)(23)\}, \qquad H_2 = \{1, (12)(34), (12)(56), (34)(56)\}.$$
Both are groups of order $4$, and the three elements other than $1$ in each are products of two disjoint transpositions. So each conjugacy class meets $H_1$ and $H_2$ in the same number of elements, and $L^2(H_1 \backslash S_6) \cong L^2(H_2 \backslash S_6)$. The subgroups are not conjugate, because each element of $H_1$ fixes $5$ and $6$, while no point of $\{1, \dots, 6\}$ is fixed by all of $H_2$. Sunada used pairs of this kind, with $G$ acting on a manifold, to construct manifolds that are isospectral and not isometric. The trace formula is the reason: equal geometric data force an equal spectrum.

### Compact groups

Let $G$ be a compact group with Haar measure of total mass $1$, and let $\Gamma = \{1\}$. Then $\Gamma$ is a uniform lattice, $\Gamma_\gamma \backslash G_\gamma = G$ for $\gamma = 1$ has volume $1$, and the geometric side is $f(1)$. By the theorem of Peter and Weyl, Volume 2, Theorem 4.5.8, each irreducible representation $\pi$ occurs in $L^2(G)$ with multiplicity $\dim \pi$.

**Proposition 1.6.4 (the Plancherel formula for a compact group).** Let $G$ be a compact group and $f = \sum_j g_j * h_j$ with $g_j, h_j \in C(G)$. Then
$$f(1) = \sum_{\pi} \dim \pi \cdot \mathrm{tr}\, \pi(f),$$
where the sum is over the irreducible representations of $G$, and it converges absolutely.

Lean: not stated yet

*Proof.* This is Theorem 1.5.2 for $\Gamma = \{1\}$, with $m(\pi) = \dim \pi$. $\square$

For $f = g * g^*$ the formula reads $\|g\|_2^2 = \sum_\pi \dim \pi \, \|\pi(g)\|_{HS}^2$. This is the Plancherel formula, and the trace formula for $\Gamma = \{1\}$ is in general the Plancherel formula of $G$ evaluated at the identity. For a noncompact group, such as $G = \mathbb{R}$ with $\Gamma = \{1\}$, the quotient is not compact and the sum over $\pi$ becomes an integral, the Fourier inversion formula $f(0) = \int \hat f(\xi) \, d\xi$.

### Tori and Poisson summation

Let $V$ be a Euclidean space of dimension $n$ with the Lebesgue measure of its inner product, and let $\Lambda \subset V$ be a lattice, with dual lattice $\Lambda^\vee = \{\mu \in V : \langle \mu, \lambda \rangle \in \mathbb{Z} \text{ for all } \lambda \in \Lambda\}$. The Fourier transform is $\hat f(\xi) = \int_V f(x) e^{-2\pi i \langle x, \xi \rangle} \, dx$. By Example 1.2.9, the space $L^2(\Lambda \backslash V)$ is the Hilbert direct sum of the lines spanned by the characters $\chi_\mu(x) = e^{2\pi i \langle \mu, x \rangle}$ for $\mu \in \Lambda^\vee$, and each occurs once.

**Proposition 1.6.5 (Poisson summation from the trace formula).** Let $f \in C_c^\infty(V)$. Then
$$\sum_{\lambda \in \Lambda} f(\lambda) = \frac{1}{\mathrm{covol}(\Lambda)} \sum_{\mu \in \Lambda^\vee} \hat f(\mu).$$

Lean: `Langlands.Tate.tsum_zlattice_eq_of_hasDecay`

*Proof.* By Corollary 1.5.3 the trace formula holds for $f$. For the spectral side, $R(f) \chi_\mu(x) = \int f(y) \chi_\mu(x + y) \, dy = \hat f(-\mu) \chi_\mu(x)$, so $\mathrm{tr}\, \chi_\mu(f) = \hat f(-\mu)$. The spectral side is $\sum_{\mu \in \Lambda^\vee} \hat f(-\mu) = \sum_{\mu \in \Lambda^\vee} \hat f(\mu)$, since $\Lambda^\vee = -\Lambda^\vee$. The group $V$ is abelian, so each conjugacy class of $\Lambda$ is a single element $\lambda$, with $G_\lambda = V$ and $\Gamma_\lambda = \Lambda$. Thus $\mathrm{vol}(\Gamma_\lambda \backslash G_\lambda) = \mathrm{covol}(\Lambda)$, and $G_\lambda \backslash G$ is a point of mass $1$, so $O_\lambda(f) = f(\lambda)$. The geometric side is $\mathrm{covol}(\Lambda) \sum_{\lambda} f(\lambda)$. $\square$

The trace formula gives Poisson summation only for the functions of Corollary 1.5.3, and it gives absolute convergence of $\sum_\mu \hat f(\mu)$ as part of the conclusion. The direct proof of Volume 3, Proposition 5.3.8, periodizes $f$ and expands the periodization in a Fourier series. It needs only the decay condition $|f(v)| \le C (1 + |v|)^{-N}$ with $N > n$ and the summability of $\hat f$ on $\Lambda^\vee$. The Lean theorem cited above is that version, and the Lean proof is the proof by periodization, not the proof by the trace formula. The two proofs are the same computation in different words: the periodization $\sum_\lambda f(x + \lambda)$ is the kernel $K_f(0, x)$ of Proposition 1.2.2.

### The heat trace on a flat torus

The Laplacian $\Delta = -\sum_i \partial_i^2$ on the torus $T = \Lambda \backslash V$ has the eigenfunctions $\chi_\mu$, with the eigenvalues $4\pi^2 |\mu|^2$ for $\mu \in \Lambda^\vee$. The heat operator $e^{-\tau \Delta}$ for $\tau > 0$ is $R(f_\tau)$, where $f_\tau(x) = (4\pi\tau)^{-n/2} e^{-|x|^2 / 4\tau}$ is the heat kernel of $V$, because $\hat f_\tau(\xi) = e^{-4\pi^2 \tau |\xi|^2}$.

**Example 1.6.6 (the heat trace).** The function $f_\tau$ is not compactly supported, but Poisson summation holds for it by Volume 3, Corollary 5.3.9, applied to the lattice $\Lambda^\vee$ with $t = 4\pi\tau$. Since $(\Lambda^\vee)^\vee = \Lambda$ and $\mathrm{covol}(\Lambda^\vee) = \mathrm{covol}(\Lambda)^{-1}$, it gives
$$\sum_{\mu \in \Lambda^\vee} e^{-4\pi^2 \tau |\mu|^2} = \frac{\mathrm{vol}(T)}{(4\pi\tau)^{n/2}} \sum_{\lambda \in \Lambda} e^{-|\lambda|^2 / 4\tau}.$$
The left side is the trace of the heat operator, $\sum_j e^{-\tau \lambda_j}$, where $\lambda_0 \le \lambda_1 \le \dots$ are the eigenvalues of $\Delta$ counted with multiplicity. On the right, the term of $\lambda = 0$ is $\mathrm{vol}(T) (4\pi\tau)^{-n/2}$, and the other terms come from the closed geodesics of $T$, whose lengths are the numbers $|\lambda|$ with $\lambda \ne 0$. Let $\ell > 0$ be the shortest of these lengths and let $0 < c < \ell^2/4$. Then the sum of the terms with $\lambda \ne 0$, with the factor $(4\pi\tau)^{-n/2}$, is $O(e^{-c/\tau})$ as $\tau \to 0$.

Lean: `Langlands.Tate.tsum_zlattice_gaussian`

As $\tau \to 0$ the heat trace is therefore asymptotic to $\mathrm{vol}(T) (4\pi\tau)^{-n/2}$. A Tauberian theorem turns this into the asymptotics of the eigenvalues.

**Theorem 1.6.7 (Karamata).** Let $\nu$ be a positive measure on $[0, \infty)$, let $N(x) = \nu([0, x])$, and assume that $\int_0^\infty e^{-\tau x} \, d\nu(x)$ is finite for each $\tau > 0$. Let $C > 0$ and $a > 0$. If $\int_0^\infty e^{-\tau x} \, d\nu(x) \sim C \tau^{-a}$ as $\tau \to 0^+$, then $N(x) \sim C x^a / \Gamma(a + 1)$ as $x \to \infty$.

Lean: not stated yet

We do not prove this theorem. A short proof is due to Karamata, and Feller, *An introduction to probability theory and its applications*, Volume II, Chapter XIII, gives it in this form. The positivity of $\nu$ is essential.

**Corollary 1.6.8 (Weyl's law for a flat torus).** Let $N(x)$ be the number of eigenvalues of $\Delta$ on $T$ that are at most $x$, counted with multiplicity. Then
$$N(x) \sim \frac{\mathrm{vol}(T)}{(4\pi)^{n/2} \, \Gamma(n/2 + 1)} \, x^{n/2}, \qquad x \to \infty.$$

Lean: not stated yet

*Proof.* Apply Theorem 1.6.7 to $\nu = \sum_j \delta_{\lambda_j}$, with $C = \mathrm{vol}(T) (4\pi)^{-n/2}$ and $a = n/2$. $\square$

For a torus the corollary is also a lattice point count: $N(x)$ is the number of $\mu \in \Lambda^\vee$ in the ball of radius $\sqrt{x} / 2\pi$, which is asymptotic to the volume of the ball divided by $\mathrm{covol}(\Lambda^\vee)$. The proof through the heat trace has the advantage that it uses only the term of the identity on the geometric side and an estimate for the other terms. Section 1.8 applies it in the same way to a compact hyperbolic surface, where there is no lattice point count.
