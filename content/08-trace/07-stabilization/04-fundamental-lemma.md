---
title: The fundamental lemma for SL(2)
nodes: [LGH8C75DFX]
sources: [LL79, Ngo10]
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## The fundamental lemma for SL(2)

A global test function $f = \otimes_v f_v$ is the unit $1_{K_v}$ of the spherical Hecke algebra at almost all places. For the global argument of Section 7.5 we need to know the transfer of $1_{K_v}$ to each endoscopic group, at each place where everything is unramified. The expected answer is the unit of the Hecke algebra of $H$. This is the *fundamental lemma*. For $SL_2$ it is a count of lattices in a quadratic extension, which we do in full. The count has a picture in the tree of $SL_2(F)$: the $\kappa$-orbital integral is an alternating count of the vertices in a ball. At the end we survey the fundamental lemma for general groups, which was a conjecture of Langlands and Shelstad for more than twenty years and was proved by Ngô.

### Setting

In this section $F$ is a finite extension of $\mathbb{Q}_p$ with $p$ odd. Let $\mathcal{O}$ be its ring of integers, $\varpi$ a uniformizer, $q$ the order of the residue field and $v$ the valuation with $v(\varpi) = 1$. Let $K = SL_2(\mathcal{O})$. We normalize the Haar measure of $SL_2(F)$ by $\mathrm{vol}(K) = 1$. If $E/F$ is a quadratic extension, the group $E^1$ is compact, and we normalize its Haar measure by $\mathrm{vol}(E^1) = 1$. We use these measures, transported to the centralizers as in Section 7.3, in all orbital integrals of this section. Let $E = F(\sqrt\epsilon)$ be the unramified quadratic extension, where $\epsilon \in \mathcal{O}^\times$ is not a square, and let $\mathcal{O}_E = \mathcal{O} + \mathcal{O}\sqrt\epsilon$ be its ring of integers. Then $E^1 \subset \mathcal{O}_E^\times$, and $E^1 = T_E(\mathcal{O})$ is the maximal compact subgroup of $T_E(F)$. The character $\eta_E$ is $a \mapsto (-1)^{v(a)}$, because the units are norms from the unramified extension and $N(\varpi) = \varpi^2$.

**Theorem 7.4.1 (the fundamental lemma for SL(2), Labesse and Langlands).** Let $E/F$ be the unramified quadratic extension and let $x \in E^1$ with $x \ne \pm 1$. Then
$$(1_K)^E(x) = \sum_{\gamma} \Delta_E(x, \gamma) \, O_\gamma(1_K) = 1 = 1_{E^1}(x).$$
That is, the transfer of the unit of the Hecke algebra of $SL_2(F)$ to $T_E$ is the unit $1_{T_E(\mathcal{O})}$ of the Hecke algebra of $T_E(F)$.

Lean: not stated yet

The proof occupies the next three subsections. We fix $x = a + b\sqrt\epsilon \in E^1$ with $b \ne 0$, and put $r = v(b)$. Since $x \in \mathcal{O}_E$, $a, b \in \mathcal{O}$ and $r \ge 0$. Let
$$\gamma = \gamma_\epsilon(x) = \begin{pmatrix} a & b\epsilon \\ b & a \end{pmatrix} \in K, \qquad \gamma' = t_\varpi \gamma t_\varpi^{-1} = \begin{pmatrix} a & \varpi b\epsilon \\ b/\varpi & a \end{pmatrix}.$$
By Example 7.1.9 these represent the two classes in $\mathcal{A}(x)$. The matrix $\gamma$ is the matrix of multiplication by $x$ on $E$ in the basis $1, \sqrt\epsilon$, which is an $\mathcal{O}$-basis of $\mathcal{O}_E$. From now on we identify $F^2$ with $E$ by this basis, so that $\mathcal{O}^2$ becomes $\mathcal{O}_E$ and $\gamma$ becomes multiplication by $x$.

### Orbital integrals as lattice counts

A *lattice* is a finitely generated $\mathcal{O}$-submodule $L$ of $E$ that spans $E$ over $F$. Write $L = h \mathcal{O}_E$ with $h \in GL_2(F)$, and put $d(L) = v(\det h)$, which does not depend on $h$. If $L \subset \mathcal{O}_E$, then $[\mathcal{O}_E : L] = q^{d(L)}$. The group $GL_2(F)$ acts transitively on the lattices with stabilizer $GL_2(\mathcal{O})$, so $g \mapsto g\mathcal{O}_E$ is a bijection from $SL_2(F)/K$ onto the set $\mathcal{L}_0$ of lattices with $d(L) = 0$.

**Lemma 7.4.2 (orbital integrals of the unit as lattice counts).** Let $\delta \in SL_2(F)$ be regular elliptic, with centralizer $T = T_\delta$, and normalize the measure of $T(F)$ by $\mathrm{vol}(T(F)) = 1$. Then
$$O_\delta(1_K) = \sum_{L} \big[ T(F) : \mathrm{Stab}_{T(F)}(L) \big],$$
where $L$ runs over a set of representatives of the $T(F)$-orbits on the set of lattices $L \in \mathcal{L}_0$ with $\delta L = L$. The sum is also the number of lattices $L \in \mathcal{L}_0$ with $\delta L = L$.

Lean: not stated yet

*Proof.* The function $\phi(g) = 1_K(g^{-1} \delta g)$ is left $T(F)$-invariant and right $K$-invariant, and $\phi(g) = 1$ if and only if $\delta g \mathcal{O}_E = g \mathcal{O}_E$. So the integral of $\phi$ over $T(F) \backslash G(F)$ is a sum over the double cosets $T(F) g K$ with $\delta g\mathcal{O}_E = g\mathcal{O}_E$, and these correspond to the $T(F)$-orbits of the lattices $L = g\mathcal{O}_E$. To find the volume of the image of $T(F) g K$ in $T(F) \backslash G(F)$, apply the formula $\int_{G(F)} h(x) \, dx = \int_{T(F) \backslash G(F)} \int_{T(F)} h(tx) \, dt \, d\dot x$ to $h = 1_{gK}$. For $x = t_0 g k$ with $t_0 \in T(F)$ and $k \in K$, the set of $t$ with $tx \in gK$ is $(T(F) \cap gKg^{-1}) \, t_0^{-1}$, of volume $\mathrm{vol}(T(F) \cap gKg^{-1})$. So $1 = \mathrm{vol}(gK)$ is $\mathrm{vol}(T(F) \cap gKg^{-1})$ times the volume of the image, and with $\mathrm{vol}(T(F)) = 1$ the volume of the image is $[T(F) : T(F) \cap g K g^{-1}]$. Here $T(F) \cap gKg^{-1}$ is the stabilizer of $L$ in $T(F)$. The last sentence holds because the orbit of $L$ has $[T(F) : \mathrm{Stab}(L)]$ elements. $\square$

### Lattices in an unramified quadratic extension

For an integer $s \ge 0$ let $\mathcal{O}_s = \mathcal{O} + \varpi^s \mathcal{O}_E$. It is a subring of $\mathcal{O}_E$ with $\mathcal{O}$-basis $1, \varpi^s \sqrt\epsilon$, so $d(\mathcal{O}_s) = s$. These are the *orders* of $E$: every subring of $E$ that is a lattice is integral over $\mathcal{O}$, so it lies in $\mathcal{O}_E$, and it contains $\mathcal{O}$, so it is $\mathcal{O} \oplus \varpi^s \mathcal{O} \sqrt\epsilon$ for some $s$. Each $\mathcal{O}_s$ is a local ring, with maximal ideal $\mathfrak{m}_s = \varpi\mathcal{O} + \varpi^s \mathcal{O}_E$ if $s \ge 1$, and residue field $\mathcal{O}_s/\mathfrak{m}_s = \mathcal{O}/\varpi\mathcal{O}$.

**Lemma 7.4.3 (lattices and orders).** Let $L$ be a lattice in $E$.
1. The ring $R(L) = \{ y \in E : yL \subset L \}$ is an order $\mathcal{O}_s$, and $L = e\mathcal{O}_s$ for some $e \in E^\times$. So the lattices with $R(L) = \mathcal{O}_s$ are the $e\mathcal{O}_s$, and $e$ is unique up to $\mathcal{O}_s^\times$.
2. $d(e\mathcal{O}_s) = 2 v_E(e) + s$, where $v_E$ is the valuation of $E$ with $v_E(\varpi) = 1$.
3. Let $x = a + b\sqrt\epsilon \in E^1$ with $b \ne 0$, and $r = v(b)$. Then $xL = L$ if and only if $L = e\mathcal{O}_s$ with $s \le r$.

Lean: not stated yet

*Proof.* Part 1. The ring $R(L)$ is a subring of $E$ and a lattice, since it is contained in $c^{-1} L$ for any nonzero $c \in L$ and contains $\varpi^k \mathcal{O}_E$ for large $k$. So $R(L) = \mathcal{O}_s$ for some $s$. If $s = 0$, $L$ is a module over the discrete valuation ring $\mathcal{O}_E$, so it is free of rank $1$. Let $s \ge 1$. By Nakayama's lemma $L$ is generated over $\mathcal{O}_s$ by $\dim L/\mathfrak{m}_s L$ elements, and $\dim L/\mathfrak{m}_s L \le \dim L/\varpi L = 2$ over $\mathcal{O}/\varpi\mathcal{O}$. If the dimension were $2$, then $\mathfrak{m}_s L = \varpi L$, so $\varpi^s \sqrt\epsilon L \subset \varpi L$ and $\varpi^{s-1}\sqrt\epsilon \in R(L)$, which contradicts $R(L) = \mathcal{O}_s$. So $L = e\mathcal{O}_s$ for some $e$.

Part 2. Multiplication by $e$ has determinant $N(e)$ on $E$, and $v(N(e)) = 2v_E(e)$ because $E/F$ is unramified. The matrix with columns $1, \varpi^s\sqrt\epsilon$ has determinant $\varpi^s$.

Part 3. Since $N(x) = 1$, $x$ is a unit of $\mathcal{O}_E$, and $xL \subset L$ implies $xL = L$ by comparing $d$. And $xL \subset L$ if and only if $x \in R(L) = \mathcal{O}_s$, that is, $b \in \varpi^s \mathcal{O}$, that is, $s \le r$. $\square$

**Lemma 7.4.4 (the weights).** Let $s \ge 0$ and $m \in \mathbb{Z}$, and let $\mathcal{L}_{s,m}$ be the set of lattices $e\mathcal{O}_s$ with $v_E(e) = m$. The group $E^1$ acts on $\mathcal{L}_{s,m}$ by multiplication, and
$$\sum_{L} [E^1 : \mathrm{Stab}_{E^1}(L)] = |\mathcal{L}_{s,m}| = c_s := [\mathcal{O}_E^\times : \mathcal{O}_s^\times] = \begin{cases} 1 & s = 0, \\ (q + 1) q^{s - 1} & s \ge 1, \end{cases}$$
where $L$ runs over representatives of the orbits.

Lean: not stated yet

*Proof.* The map $u \mapsto \varpi^m u\mathcal{O}_s$ is a bijection from $\mathcal{O}_E^\times / \mathcal{O}_s^\times$ onto $\mathcal{L}_{s,m}$, by Lemma 7.4.3, so $|\mathcal{L}_{s,m}| = c_s$, and the sum of the orbit sizes is the number of elements. For $s \ge 1$, the group $1 + \varpi^s\mathcal{O}_E$ is contained in $\mathcal{O}_s^\times$, and $\mathcal{O}_s^\times = \mathcal{O}^\times (1 + \varpi^s \mathcal{O}_E)$, with $\mathcal{O}^\times \cap (1 + \varpi^s\mathcal{O}_E) = 1 + \varpi^s \mathcal{O}$. So
$$c_s = \frac{[\mathcal{O}_E^\times : 1 + \varpi^s \mathcal{O}_E]}{[\mathcal{O}^\times : 1 + \varpi^s\mathcal{O}]} = \frac{(q^2 - 1) q^{2(s-1)}}{(q - 1) q^{s - 1}} = (q + 1) q^{s-1}. \qquad \square$$

The number of orbits is also easy to find. It is $[\mathcal{O}_E^\times : E^1 \mathcal{O}_s^\times] = [\mathcal{O}^\times : N(\mathcal{O}_s^\times)]$, since the norm maps $\mathcal{O}_E^\times$ onto $\mathcal{O}^\times$ with kernel $E^1$. For $s = 0$ it is $1$. For $s \ge 1$, $N(\mathcal{O}_s^\times) = \mathcal{O}^{\times 2} N(1 + \varpi^s\mathcal{O}_E) = \mathcal{O}^{\times 2}$, because $p$ is odd, so there are two orbits. We do not need this.

### Proof of Theorem 7.4.1

**Proposition 7.4.5 (the orbital integrals of the unit).** With the notation above,
$$O_\gamma(1_K) = \sum_{\substack{0 \le s \le r \\ s \text{ even}}} c_s, \qquad O_{\gamma'}(1_K) = \sum_{\substack{0 \le s \le r \\ s \text{ odd}}} c_s.$$
Hence
$$SO_\gamma(1_K) = 1 + \frac{(q + 1)(q^r - 1)}{q - 1}, \qquad O^\kappa_\gamma(1_K) = O_\gamma(1_K) - O_{\gamma'}(1_K) = (-q)^r.$$

Lean: not stated yet

*Proof.* The centralizer of $\gamma$ is $E^1$ acting by multiplication. By Lemma 7.4.2, $O_\gamma(1_K)$ is the number of lattices $L$ with $d(L) = 0$ and $xL = L$. By Lemma 7.4.3 these are the $e\mathcal{O}_s$ with $s \le r$ and $2 v_E(e) + s = 0$. So $s$ is even and $v_E(e) = -s/2$, and Lemma 7.4.4 gives $c_s$ lattices for each even $s \le r$. For $\gamma'$, the lattices with $\gamma' L = L$ and $d(L) = 0$ are the $t_\varpi L_1$ with $\gamma L_1 = L_1$ and $d(L_1) = -1$, and the map $L_1 \mapsto t_\varpi L_1$ is compatible with the actions of the centralizers. The condition $2v_E(e) + s = -1$ forces $s$ to be odd, with $v_E(e) = -(s+1)/2$. This gives the formulas for $O_\gamma$ and $O_{\gamma'}$, and the formula for $SO_\gamma$ is a geometric sum. For $O^\kappa_\gamma$, let $A_r = \sum_{s=0}^r (-1)^s c_s$. Then $A_0 = 1 = (-q)^0$, and if $A_r = (-q)^r$, then
$$A_{r+1} = (-q)^r + (-1)^{r+1} (q+1) q^r = (-1)^{r+1} q^r \big( -1 + q + 1 \big) = (-q)^{r+1}. \qquad \square$$

*Proof of Theorem 7.4.1.* By (7.3.1), $(1_K)^E(x) = \Delta_E(x, \gamma) O^\kappa_\gamma(1_K)$. Here $\gamma_{21} = b$, so $\eta_E(\gamma_{21}) = (-1)^r$, and $D(\gamma) = 4a^2 - 4 = 4\epsilon b^2$, so $|D(\gamma)|^{1/2} = q^{-r}$, since $2$ and $\epsilon$ are units. So $\Delta_E(x, \gamma) = (-1)^r q^{-r}$, and $(1_K)^E(x) = (-1)^r q^{-r} (-q)^r = 1$. $\square$

The proof shows where each piece of the transfer factor is needed. The $\kappa$-orbital integral grows like $q^r$, and $|D|^{1/2} = q^{-r}$ cancels the growth. It also alternates in sign with $r$, and $\eta_E(\gamma_{21}) = (-1)^r$ cancels the sign. The stable orbital integral also grows like $q^r$, but it does not alternate, and the transfer of $1_K$ to $G$ itself is a different matter: $|D(\gamma)|^{1/2} SO_\gamma(1_K)$ is not constant, and it is the stable orbital integral of a function on $SL_2(F)$, not a function on a torus.

**Example 7.4.6 (the first values).** If $r = 0$, then $O_\gamma(1_K) = 1$ and $O_{\gamma'}(1_K) = 0$: the element $\gamma$ is "very regular", it lies in $K$ and in no other conjugate of $K$ of the same type, and $\gamma'$ lies in no conjugate of $K$ at all. If $r = 1$, then $O_\gamma(1_K) = 1$ and $O_{\gamma'}(1_K) = q + 1$, so $O^\kappa_\gamma(1_K) = -q$ and $SO_\gamma(1_K) = q + 2$. If $r = 2$, then $O_\gamma(1_K) = 1 + (q+1)q$ and $O_{\gamma'}(1_K) = q + 1$, so $O^\kappa_\gamma(1_K) = q^2$.

**Remark 7.4.7 (the tree).** Let $X$ be the tree of $PGL_2(F)$, whose vertices are the lattices of $E \cong F^2$ up to multiplication by $F^\times$, with two vertices adjacent when they have representatives $L \supset L'$ with $L/L'$ of order $q$. Each vertex has $q + 1$ neighbors. The group $SL_2(F)$ acts on $X$ without exchanging the two classes of vertices at even and at odd distance from the vertex $v_0 = [\mathcal{O}_E]$, because $d(gL) = d(L)$ for $g \in SL_2(F)$, and $d$ modulo $2$ is the parity of the distance from $v_0$. The vertices at distance $s$ from $v_0$ are the classes $[e\mathcal{O}_s]$, and there are $c_s$ of them. Lemma 7.4.3 says that the fixed points of $x$ on $X$ are the ball of radius $r$ around $v_0$. Proposition 7.4.5 says that $O_\gamma(1_K)$ is the number of fixed vertices at even distance from $v_0$, that $O_{\gamma'}(1_K)$ is the number of fixed vertices at odd distance, and that the alternating count is $(-q)^r$. For general groups the analogue of the ball is the affine Springer fiber, a much more complicated space, and the $\kappa$-orbital integral is a count of its points with signs.

### The split and ramified cases

At an unramified place of a global field, the global datum attached to $E$ may become the split datum, or a ramified datum. Both cases are easy.

**Proposition 7.4.8 (the split datum).** Let $x \in F^\times$ with $x \ne \pm 1$ and $\gamma = \mathrm{diag}(x, x^{-1})$. Normalize the measure of the diagonal torus $A(F) \cong F^\times$ by $\mathrm{vol}(\mathcal{O}^\times) = 1$. Then
$$(1_K)^H(x) = |D(\gamma)|^{1/2} O_\gamma(1_K) = 1_{\mathcal{O}^\times}(x).$$

Lean: not stated yet

*Proof.* With the Iwasawa decomposition $G(F) = A(F) N(F) K$, the quotient measure on $A(F) \backslash G(F)$ is the image of $dn \, dk$ under $(n, k) \mapsto nk$, where $\mathrm{vol}(N(\mathcal{O})) = 1$; both sides give the volume $1$ to the image of $K$. So $O_\gamma(1_K) = \int_{N(F)} 1_K(n^{-1} \gamma n) \, dn$. For $n = \begin{pmatrix} 1 & u \\ 0 & 1 \end{pmatrix}$ we get
$$n^{-1} \gamma n = \begin{pmatrix} x & u(x - x^{-1}) \\ 0 & x^{-1} \end{pmatrix}.$$
This lies in $K$ if and only if $x \in \mathcal{O}^\times$ and $u(x - x^{-1}) \in \mathcal{O}$. So $O_\gamma(1_K) = |x - x^{-1}|^{-1}$ if $x \in \mathcal{O}^\times$ and $0$ otherwise. Since $D(\gamma) = (x - x^{-1})^2$, the claim follows. $\square$

**Proposition 7.4.9 (ramified tori).** Let $E/F$ be a ramified quadratic extension. Then $(1_K)^E = 0$. More generally $f^E = 0$ for each $f \in C_c^\infty(SL_2(F))$ that is invariant under conjugation by $GL_2(\mathcal{O})$.

Lean: not stated yet

*Proof.* Since $E$ is ramified, $\eta_E$ is not trivial on $\mathcal{O}^\times$, by local class field theory. Choose $u \in \mathcal{O}^\times$ with $\eta_E(u) = -1$. Then $t_u \in GL_2(\mathcal{O})$, so $f^{t_u} = f$, and by Lemma 7.2.4, $O^\kappa_\gamma(f) = O^\kappa_\gamma(f^{t_u}) = -O^\kappa_\gamma(f)$. So $O^\kappa_\gamma(f) = 0$ and $f^E = 0$ by (7.3.1). $\square$

The function $1_K$ is invariant under $GL_2(\mathcal{O})$, so the same argument shows nothing for unramified $E$: there $\eta_E$ is trivial on $\mathcal{O}^\times$, and the matrices that exchange the two classes have determinant of odd valuation. They move $K$ to the other conjugacy class of maximal compact subgroups.

**Remark 7.4.10 (the whole Hecke algebra).** Let $\mathcal{H}(G, K)$ be the spherical Hecke algebra of $SL_2(F)$. For the comparison of spectral sides one needs the transfer of every $f \in \mathcal{H}(G, K)$, not only of $1_K$, because Hecke operators at the unramified places are used to separate representations. The expected answer is given by the L-homomorphism $\xi_E$ through the Satake isomorphism, Volume 2, Theorem 5.5.11. For unramified $E$, the Hecke algebra of $T_E(F)$ with respect to $T_E(\mathcal{O}) = T_E(F)$ consists of the constant functions, and the only unramified parameter of $T_E$ is the trivial one, which $\xi_E$ sends to the class of $n \times \mathrm{Frob}$. The element $n$ is conjugate in $PGL_2(\mathbb{C})$ to $s_0$. So the fundamental lemma for $\mathcal{H}(G, K)$ says that
$$f^E = \hat f(s_0) \, 1_{E^1} \quad \text{for } f \in \mathcal{H}(G, K),$$
where $\hat f$ is the Satake transform of $f$, viewed as a function on the semisimple classes of $PGL_2(\mathbb{C})$. Equivalently, $\hat f(s_0)$ is the trace of $f$ on the unramified principal series of $SL_2(F)$ induced from the unramified quadratic character of the diagonal torus, and only its $K$-spherical constituent contributes. For the split datum, the same principle gives the constant term of Proposition 7.4.8 for all $f$. For $SL_2$ these statements can be checked by hand, with the lattice counts above applied to the double cosets $K \, \mathrm{diag}(\varpi^m, \varpi^{-m}) K$. For general groups, Hales proved that the fundamental lemma for the unit element implies it for the whole Hecke algebra, in *On the fundamental lemma for standard endoscopy: reduction to unit elements* (Canadian Journal of Mathematics 47, 1995).

### The fundamental lemma for general groups

Let $G$ be an unramified group over a $p$-adic field $F$, that is, quasi-split and split over an unramified extension, and let $K$ be a hyperspecial maximal compact subgroup. Let $(H, s, \xi)$ be an elliptic endoscopic datum such that $H$ is also unramified and $\xi$ is unramified, and let $K_H$ be a hyperspecial maximal compact subgroup of $H(F)$. In this situation there is a canonical normalization of the transfer factor $\Delta$. The *fundamental lemma* is the identity
$$\sum_{\gamma} \Delta(\gamma_H, \gamma) \, O_\gamma(1_K) = SO_{\gamma_H}(1_{K_H})$$
for all $G$-regular semisimple $\gamma_H \in H(F)$, where $\gamma$ runs over the $G(F)$-classes of the elements that correspond to $\gamma_H$, and the measures are normalized by $\mathrm{vol}(K) = \mathrm{vol}(K_H) = 1$. Langlands and Shelstad formulated it in *On the definition of transfer factors* as a conjecture, and it is needed at almost all places in every stabilization of the trace formula. Theorem 7.4.1 and Propositions 7.4.8 and 7.4.9 are the case $G = SL_2$.

The general case took more than twenty years. Here is the order in which the pieces were put together.
1. Several groups of small rank were treated by explicit computation, along the lines of this section, by Kottwitz, Rogawski, Hales and others.
2. Hales reduced the fundamental lemma for the Hecke algebra to the unit element, as in Remark 7.4.10.
3. The group statement can be reduced to an analogous statement for Lie algebras, by the descent of Langlands and Shelstad and results of Hales and Waldspurger. Waldspurger proved in *Le lemme fondamental implique le transfert* (Compositio Mathematica 105, 1997) that the Lie algebra form of the fundamental lemma implies the existence of transfer, the analogue of Theorem 7.3.13 for all groups. In *Endoscopie et changement de caractéristique* (Journal of the Institute of Mathematics of Jussieu 5, 2006) he showed that the Lie algebra statement for local fields of characteristic $p$ implies the statement in characteristic $0$, and the converse, when $p$ is large.
4. Goresky, Kottwitz and MacPherson interpreted $\kappa$-orbital integrals as point counts on affine Springer fibers and proved the fundamental lemma for some elements by equivariant cohomology. Laumon and Ngô proved it for unitary groups in *Le lemme fondamental pour les groupes unitaires* (Annals of Mathematics 168, 2008).
5. Ngô proved the Lie algebra form for all groups over local fields of characteristic $p$, for $p$ large compared with the group, in *Le lemme fondamental pour les algèbres de Lie* [Ngo10]. The proof is geometric. Ngô counts points on the fibers of the Hitchin fibration, a global object whose fibers are products of affine Springer fibers, and proves a theorem on the supports of the perverse sheaves in the decomposition of its direct image. The $\kappa$-parts of this direct image correspond to the endoscopic groups.

Together with step 3 this gives the fundamental lemma for unramified groups over $p$-adic fields of characteristic $0$ when $p$ is large compared with the group. Cluckers, Hales and Loeser later gave another proof of the transfer from characteristic $p$ to characteristic $0$, by motivic integration. We do not discuss what is known for small $p$. Two variants are also needed for the stabilization of the full trace formula: the *weighted fundamental lemma*, for the weighted orbital integrals of the trace formula of Arthur, which Chaudouard and Laumon proved, and the *twisted fundamental lemma*, for twisted endoscopy, which follows from the work of Ngô and Waldspurger.

The Lean project states the fundamental lemma in the form of Laumon and Ngô.

**Theorem 7.4.11 (the fundamental lemma for unitary Lie algebras; Laumon and Ngô).** Let $E/F$ be the unramified quadratic extension of a nonarchimedean local field, let $n = n_1 + n_2$, and let $\chi = \chi_1 \chi_2$ with $\chi_i \in \mathcal{O}[X]$ monic of degree $n_i$ and $\chi$ separable. Let $O^\kappa_{\chi_1\chi_2}$ be the $\kappa$-orbital integral of the unit of the lattice $\mathfrak{u}(n)(\mathcal{O})$ at the stable class of hermitian matrices with characteristic polynomial $\chi$, for the endoscopic group $U(n_1) \times U(n_2)$, and let $SO_{\chi_i}$ be the stable orbital integral of the unit of $\mathfrak{u}(n_i)(\mathcal{O})$ at $\chi_i$, with the measures normalized by $\mathrm{vol}(K) = 1$ and $\mathrm{vol}(T_c) = 1$ for the maximal compact subgroup $T_c$ of each centralizer. If $p$ is larger than a bound that depends only on $n_1$ and $n_2$, then
$$O^\kappa_{\chi_1\chi_2}(1_{\mathfrak{u}(n)(\mathcal{O})}) = (-q)^{v(R)} \, SO_{\chi_1}(1_{\mathfrak{u}(n_1)(\mathcal{O})}) \, SO_{\chi_2}(1_{\mathfrak{u}(n_2)(\mathcal{O})}),$$
where $R$ is the resultant of $\chi_1$ and $\chi_2$.

Node: LGH8C75DFX · Lean: `Langlands.FundamentalLemma`

In the Lean statement the orbital integrals are finite sums over the classes of integral hermitian matrices, with the weights $[T_c : T_c \cap K]$ of Lemma 7.4.2. They are `Langlands.UnitaryLie.kappaOrbitalIntegral` and `Langlands.UnitaryLie.stableOrbitalIntegral`. The factor $(-q)^{v(R)} = \eta(R) |R|^{-1}$ is the transfer factor for the unnormalized integrals, and with the normalized integrals $|D|^{1/2} O$ it is the sign $\eta(R)$ alone. For $n = 2$ and $n_1 = n_2 = 1$ the stable orbital integrals on the right are $1$, and the theorem says that a $\kappa$-orbital integral on $\mathfrak{u}(2)$ is $(-q)^r$. For unramified $E$ the standard hermitian form in two variables is isotropic, since $-1$ is a norm from $E$. So the special unitary group of this form is isomorphic to $SL_2$ over $F$, and the case $n = 2$ is the Lie algebra analogue of Proposition 7.4.5, with the same answer and a lattice count of the same kind (Exercise 9).
