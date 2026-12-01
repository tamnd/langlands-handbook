---
title: Endoscopic groups and transfer
nodes: []
sources: [LL79, Lan70]
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## Endoscopic groups and transfer

The end of Section 7.2 found a torus hidden in the difference of two characters of $SL_2(\mathbb{R})$. This section explains where it comes from. Langlands observed that the $\kappa$ of a $\kappa$-orbital integral is an element of the dual group $\hat G$, and that its centralizer in $\hat G$ is the dual group of a smaller group $H$, the *endoscopic group*. For $SL_2$ the element is the image of $\mathrm{diag}(1, -1)$ in $PGL_2(\mathbb{C})$, its centralizer is the normalizer of the diagonal torus, and the endoscopic groups are the norm-one tori $T_E$. We classify the elliptic endoscopic data of $SL_2$, define the correspondence of elements between $T_E$ and $SL_2$, define the transfer factor, and state the theorems of Labesse and Langlands and of Shelstad on the transfer of functions and on the local character identities. In this section $F$ is a local field of characteristic $0$, except in the global remarks.

### The L-group of SL(2)

The group $SL_2$ is split, so its L-group is the direct product ${}^L G = PGL_2(\mathbb{C}) \times W_F$, by Volume 2, Example 5.2.8 and Section 5.4. We write $\hat T$ for the image in $PGL_2(\mathbb{C})$ of the diagonal torus of $GL_2(\mathbb{C})$, and
$$s_0 = \text{the image of } \begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix}, \qquad n = \text{the image of } \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}.$$
Then $n^2 = 1$ in $PGL_2(\mathbb{C})$, $n$ normalizes $\hat T$, and $n \, \mathrm{diag}(z, 1) \, n^{-1} = \mathrm{diag}(1, z) = \mathrm{diag}(z^{-1}, 1)$ in $PGL_2(\mathbb{C})$. So $n$ acts on $\hat T \cong \mathbb{C}^\times$ by $z \mapsto z^{-1}$, and the normalizer $N(\hat T)$ of $\hat T$ is $\hat T \cup \hat T n$. The center of $PGL_2(\mathbb{C})$ is trivial.

**Lemma 7.3.1 (centralizers in PGL(2, C)).** Let $s \in PGL_2(\mathbb{C})$ be semisimple and not $1$.
1. $s$ is conjugate to the image of $\mathrm{diag}(z, 1)$ for some $z \ne 1$, and the identity component of its centralizer is conjugate to $\hat T$.
2. The centralizer of $s$ is connected unless $s$ is conjugate to $s_0$. The centralizer of $s_0$ is $N(\hat T)$, which has two components.

Lean: not stated yet

*Proof.* A semisimple element of $GL_2(\mathbb{C})$ is diagonalizable, so $s$ is the image of some $\mathrm{diag}(a, b)$, which is the image of $\mathrm{diag}(z, 1)$ with $z = a/b \ne 1$. An element $g$ of $PGL_2(\mathbb{C})$ commutes with $s$ if and only if a lift $\tilde g$ satisfies $\tilde g \, \mathrm{diag}(z, 1) \, \tilde g^{-1} = c \, \mathrm{diag}(z, 1)$ for a scalar $c$. Comparing eigenvalues, $\{cz, c\} = \{z, 1\}$, so either $c = 1$ and $\tilde g$ is diagonal, or $cz = 1$ and $c = z$, which forces $z^2 = 1$, that is, $z = -1$, and then $\tilde g$ is antidiagonal. $\square$

The connected centralizers in $GL_2(\mathbb{C})$ are the reason why $GL_2$ has no endoscopy. For $SL_2$ the dual group has a trivial center, and $s_0$ has a disconnected centralizer. This is the dual form of the fact that $H^1(F, T_E)$ is not trivial.

### Endoscopic data

**Definition 7.3.2 (endoscopic datum of SL(2)).** An *endoscopic datum* for $SL_2$ over $F$ is a triple $(H, s, \xi)$, where $H$ is a quasi-split connected reductive group over $F$, $s \in PGL_2(\mathbb{C})$ is semisimple, and $\xi : {}^L H \to {}^L G$ is an L-homomorphism, in the sense of Volume 2, Definition 5.4.6, such that:
1. $\xi$ restricts to an isomorphism of $\hat H$ onto the identity component of the centralizer of $s$;
2. $\xi({}^L H)$ commutes with $s$.

The datum is *elliptic* if $Z(\hat H)^\Gamma$ is finite. Two data $(H, s, \xi)$ and $(H', s', \xi')$ are *isomorphic* if there is $g \in PGL_2(\mathbb{C})$ with $g \xi({}^L H) g^{-1} = \xi'({}^L H')$ and $g s g^{-1} \in s' \, \xi'(\hat H')$. The *outer automorphism group* $\mathrm{Out}(H, s, \xi)$ is the group of the self-isomorphisms modulo $\xi(\hat H)$.

Lean: not stated yet

This is the definition of Langlands and Shelstad, *On the definition of transfer factors*, Section 1.2, in the special case of $SL_2$, where the center of $\hat G$ is trivial and $\xi$ can be taken to be an L-embedding. For a general group the condition on $s$ holds modulo the center and a cocycle, and ${}^L H$ is replaced by a subgroup $\mathcal{H}$ of ${}^L G$. For an elliptic datum the image of $Z(\hat H)^\Gamma$ in $\hat G$ is contained in $Z(\hat G)$ up to a finite group. Since $Z(\hat G) = 1$ here, this is the finiteness above.

**Definition 7.3.3 (the data attached to quadratic extensions).** Let $E/F$ be a quadratic extension. Let $c_E : W_F \to N(\hat T)$ be the homomorphism with $c_E(w) = 1$ for $w \in W_E$ and $c_E(w) = n$ for $w \notin W_E$. The L-group of $T_E$ is $\mathbb{C}^\times \rtimes W_F$, where $W_F$ acts through $\mathrm{Gal}(E/F)$ by $z \mapsto z^{-1}$ (Volume 2, Example 5.4.4). Put
$$\xi_E(z, w) = \big( \mathrm{diag}(z, 1) \, c_E(w), \; w \big).$$
The triple $(T_E, s_0, \xi_E)$ is the *endoscopic datum attached to $E$*, and we write $H_E = T_E$.

Lean: not stated yet

The map $\xi_E$ is a homomorphism because $c_E$ is one, since $n^2 = 1$, and because $c_E(w) \, \mathrm{diag}(z,1) \, c_E(w)^{-1} = \mathrm{diag}(w(z), 1)$, where $w(z) = z^{-1}$ for $w \notin W_E$. Its image commutes with $s_0$, because $n s_0 n^{-1} = s_0$ in $PGL_2(\mathbb{C})$.

**Proposition 7.3.4 (the elliptic endoscopic data of SL(2)).** Let $F$ be a local field with $F \ne \mathbb{C}$.
1. Up to isomorphism, the elliptic endoscopic data for $SL_2$ are $(SL_2, 1, \mathrm{id})$ and the data $(T_E, s_0, \xi_E)$, one for each quadratic extension $E$ of $F$ in $\bar F$. These are pairwise not isomorphic.
2. $\mathrm{Out}(SL_2, 1, \mathrm{id}) = 1$, and $\mathrm{Out}(T_E, s_0, \xi_E) \cong \mathbb{Z}/2\mathbb{Z}$. The nontrivial element acts on $T_E$ by $x \mapsto x^{-1} = \bar x$.
3. The other endoscopic data, which are not elliptic, have $H \cong \mathbb{G}_m$ split.

Lean: not stated yet

*Proof.* Let $(H, s, \xi)$ be a datum. If $s = 1$, then $\hat H \cong PGL_2(\mathbb{C})$, so $H$ is a quasi-split form of $SL_2$. Since $SL_2$ has no outer automorphisms, its only quasi-split form is $SL_2$ itself, and $\xi$ is conjugate to the identity. Now let $s \ne 1$. By Lemma 7.3.1 we may assume that the identity component of the centralizer of $s$ is $\hat T$, so $\hat H \cong \mathbb{C}^\times$ and $H$ is a torus of dimension $1$. Write $\xi(1, w) = (c(w), w)$. Since $\xi({}^L H)$ normalizes $\xi(\hat H) = \hat T$, $c(w)$ lies in $N(\hat T)$, and the action of $W_F$ on $\hat H$ is $z \mapsto c(w) z c(w)^{-1}$. So the action factors through the homomorphism $W_F \to N(\hat T)/\hat T = \mathbb{Z}/2\mathbb{Z}$ induced by $c$.

If this homomorphism is trivial, $\Gamma$ acts trivially on $\hat H$, so $H = \mathbb{G}_m$ is split and $Z(\hat H)^\Gamma = \mathbb{C}^\times$ is infinite. This is part 3. Otherwise its kernel is $W_E$ for a quadratic extension $E$, and the elements $c(w)$ with $w \notin W_E$ lie in $\hat T n$ and commute with $s$. By Lemma 7.3.1 this forces $s$ to be conjugate to $s_0$ under $N(\hat T)$. Then $X^*(H) = \mathbb{Z}$ with $\mathrm{Gal}(E/F)$ acting by $-1$, so $H \cong T_E$, and $Z(\hat H)^\Gamma = \{\pm 1\}$ is finite. The image $\xi({}^L H) = \{ (t \, c(w), w) : t \in \hat T \}$ is determined by the coset map $w \mapsto c(w) \hat T$, which is the same as for $c_E$. So $\xi({}^L H) = \xi_E({}^L T_E)$, and the datum is isomorphic to $(T_E, s_0, \xi_E)$. The field $E$ is recovered from the datum as the fixed field of the kernel of $W_F \to N(\hat T)/\hat T$, so different $E$ give non-isomorphic data.

For part 2, a self-isomorphism of $(T_E, s_0, \xi_E)$ is a $g$ that centralizes $s_0$ and normalizes $\xi_E({}^L T_E)$. By Lemma 7.3.1, $g \in N(\hat T)$, and every element of $N(\hat T)$ normalizes $\hat T \cdot c_E(W_F)$, because $\hat T \cup \hat T n$ is a group. So $\mathrm{Out} = N(\hat T)/\hat T$, of order $2$. The element $n$ acts on $\hat T$ by inversion, and so on $T_E$ by $x \mapsto x^{-1}$. For $H = SL_2$, the self-isomorphisms are all of $PGL_2(\mathbb{C}) = \xi(\hat H)$. $\square$

Two remarks on the proof. First, the map $\xi$ is not determined by its image. Another L-homomorphism with the same image is $\xi_E$ times a $1$-cocycle of $W_F$ in $\hat T$, and by the Langlands correspondence for tori (Volume 2, Theorem 5.6.5) such a cocycle is a character of $E^1$. Changing $\xi_E$ in this way multiplies the transfer below by this character. We fix $\xi_E$ once and for all. Second, for $F = \mathbb{R}$ there is one datum $T_\mathbb{C}$ with $T_\mathbb{C}(\mathbb{R}) = SO(2)$, and for $p$-adic $F$ with $p$ odd there are three, one for each of the three quadratic extensions. Over a number field $F$, the same argument gives the elliptic endoscopic data $(SL_2, 1, \mathrm{id})$ and $(T_E, s_0, \xi_E)$, one for each quadratic extension $E$ of $F$, now infinitely many. At a place $v$ the global datum attached to $E$ gives the local datum attached to $E_v$ if $E_v$ is a field, and a datum that is not elliptic, with $H = \mathbb{G}_m$ over $F_v$, if $E_v$ is split.

**Remark 7.3.5 (endoscopic groups of GL(2)).** For $GL_2$ the dual group is $GL_2(\mathbb{C})$, and the centralizer of every semisimple $s$ is connected: it is $GL_2(\mathbb{C})$ or a maximal torus. If $s$ is not central, the image of $W_F$ lies in the connected group $\hat T$, which acts trivially on $\hat H = \hat T$, so $Z(\hat H)^\Gamma = \hat T$ is not finite modulo the center $\mathbb{C}^\times$ of $GL_2(\mathbb{C})$. So $GL_2$ has no elliptic endoscopic data other than itself. On the group side, for an elliptic torus $T = R_{E/F}\mathbb{G}_m$ of $GL_2$ we have $H^1(F, T) = 1$, so stable conjugacy is conjugacy. This is why Chapters 2 and 3 did not need any of this.

### Correspondence of elements

**Definition 7.3.6 (G-regular elements and norms).** Let $E/F$ be a quadratic extension. An element $x \in T_E(F) = E^1$ is *$G$-regular* if $x \ne \pm 1$, that is, $x \ne \bar x$. For such $x$ let $\mathcal{A}(x)$ be the set of $\gamma \in SL_2(F)$ with $\mathrm{tr}\,\gamma = x + \bar x$. We say that $x$ and the elements of $\mathcal{A}(x)$ *correspond*. For the split datum, an element $x \in F^\times = \mathbb{G}_m(F)$ with $x \ne \pm 1$ corresponds to the elements of trace $x + x^{-1}$.

Lean: not stated yet

**Lemma 7.3.7 (the norm correspondence).** Let $E/F$ be a quadratic extension and $x \in E^1$ be $G$-regular. Then $\mathcal{A}(x)$ is a regular elliptic stable class with splitting field $E$. The map $x \mapsto \mathcal{A}(x)$ is a surjection from the $G$-regular elements of $E^1$ onto the set of regular elliptic stable classes of $SL_2(F)$ with splitting field $E$, and its fibers are the pairs $\{x, \bar x\}$, which are the orbits of $\mathrm{Out}(T_E, s_0, \xi_E)$.

Lean: not stated yet

*Proof.* Write $E = F(\sqrt d)$ and $x = a + b\sqrt d$. Then $x + \bar x = 2a$, $(x + \bar x)^2 - 4 = 4(a^2 - 1) = 4 d b^2$, and $b \ne 0$ because $x \ne \bar x$. So $(x + \bar x)^2 - 4$ is $d$ times a nonzero square, not a square in $F$, and $\gamma_d(x) \in \mathcal{A}(x)$ by Section 7.1. By Lemma 7.1.4, $\mathcal{A}(x)$ is a single stable class. Conversely, a regular elliptic $\gamma$ with splitting field $E$ has eigenvalues $x, \bar x$ in $E$ with $x \bar x = \det \gamma = 1$, so $\gamma \in \mathcal{A}(x)$. Two elements $x, y$ of $E^1$ have the same trace if and only if $y \in \{x, \bar x\}$. $\square$

In the general theory, $x$ and $\gamma$ correspond if there is an *admissible embedding* of the centralizer of $x$ in $H$ as a maximal torus of $G$ that sends $x$ to a stable conjugate of $\gamma$. For $SL_2$ this reduces to the lemma.

### The transfer factor

**Definition 7.3.8 (transfer factor).** Let $E/F$ be a quadratic extension. For $G$-regular $x \in E^1$ and $\gamma \in SL_2(F)$ put
$$\Delta_E(x, \gamma) = \eta_E(\gamma_{21}) \, |D(\gamma)|^{1/2} \quad \text{if } \gamma \in \mathcal{A}(x),$$
and $\Delta_E(x, \gamma) = 0$ otherwise. Here $|\cdot|$ is the normalized absolute value of $F$, the usual one for $F = \mathbb{R}$. For the split datum, put $\Delta(x, \gamma) = |D(\gamma)|^{1/2}$ if $\gamma$ has trace $x + x^{-1}$ and $\Delta(x, \gamma) = 0$ otherwise.

Lean: not stated yet

The factor $|D(\gamma)|^{1/2}$ is the ratio of the Weyl discriminants of $G$ and $H$, since $D_H = 1$ for a torus. It is the term that Langlands and Shelstad call $\Delta_{IV}$. The sign $\eta_E(\gamma_{21})$ is a choice of a base point in each stable class: it is the function on the classes in $\mathcal{A}(x)$ that is $+1$ on the classes with $\gamma_{21} \in N E^\times$.

**Proposition 7.3.9 (properties of the transfer factor).** Let $E/F$ be a quadratic extension and let $x \in E^1$ be $G$-regular.
1. For $\gamma, \gamma' \in \mathcal{A}(x)$, $\Delta_E(x, \gamma') = \eta_E(\mathrm{inv}(\gamma, \gamma')) \, \Delta_E(x, \gamma)$. In particular $\Delta_E(x, \gamma)$ depends only on the $SL_2(F)$-class of $\gamma$.
2. $\Delta_E(\bar x, \gamma) = \Delta_E(x, \gamma)$.
3. If $E = F(\sqrt d)$ and $x = a + b\sqrt d$, then $\Delta_E(x, \gamma_d(x)) = \eta_E(b) \, |4 d b^2|^{1/2}$ with $b = (x - \bar x)/(2\sqrt d)$.
4. For $F = \mathbb{R}$, $E = \mathbb{C}$ and $x = e^{i\theta}$ with $\theta \notin \pi\mathbb{Z}$, $\Delta(x, k_\theta) = 2\sin\theta$.

Lean: not stated yet

*Proof.* Part 1 is Definition 7.1.7, part 2 holds because $\mathcal{A}(\bar x) = \mathcal{A}(x)$ and the formula does not involve $x$, and part 3 is the computation in the proof of Lemma 7.3.7. For part 4, $k_\theta = \gamma_{-1}(x)$ with $\sqrt{-1} = i$, $b = \sin\theta$, $\eta_{\mathbb{C}}(\sin\theta) = \mathrm{sign}(\sin\theta)$ and $|D(k_\theta)|^{1/2} = 2|\sin\theta|$. $\square$

**Proposition 7.3.10 (the product formula).** Let $F$ be a number field, $E/F$ a quadratic extension, $x \in E^1$ with $x \ne \pm 1$, and $\gamma \in SL_2(F)$ with trace $x + \bar x$. For each place $v$ of $F$ let $\Delta_v$ be the transfer factor of $E_v/F_v$ if $E_v$ is a field, and the factor of the split datum if $E_v$ is split, where $x$ is viewed in $E_v^1 \cong F_v^\times$. Then $\Delta_v(x, \gamma) = 1$ for almost all $v$, and
$$\prod_v \Delta_v(x, \gamma) = 1.$$

Lean: not stated yet

*Proof.* The entry $\gamma_{21}$ and the discriminant $D(\gamma)$ lie in $F^\times$. For almost all $v$, $E_v/F_v$ is unramified or split and $\gamma_{21}$ and $D(\gamma)$ are units, so $\Delta_v(x, \gamma) = 1$. The product is $\eta_E(\gamma_{21}) \prod_v |D(\gamma)|_v^{1/2}$, with $\eta_{E_v} = 1$ at the split places. The first factor is $1$ because the Hecke character $\eta_E$ is trivial on $F^\times$, and the second is $1$ by the product formula for the absolute values. $\square$

The product formula is the property that makes the global argument of Section 7.5 work. Without it the local choices of base points would not fit together.

**Remark 7.3.11 (comparison with Langlands and Shelstad).** Langlands and Shelstad, in *On the definition of transfer factors*, defined a transfer factor for every endoscopic datum of every quasi-split group, as a product $\Delta_I \Delta_{II} \Delta_{III_1} \Delta_{III_2} \Delta_{IV}$ of terms built from Galois cohomology, $\chi$-data and $a$-data. They proved that it has the transformation property of part 1 of Proposition 7.3.9, with $\eta_E(\mathrm{inv})$ replaced by the pairing of $\mathrm{inv}(\gamma, \gamma') \in H^1(F, T)$ with $s$, and that the product formula holds globally. Their factor is determined by these properties only up to a constant, and one fixes the constant by a Whittaker normalization. For $SL_2$ the factor of Definition 7.3.8 has the same transformation property, the same $\Delta_{IV}$ and the product formula. We have not checked the exact constant by which it differs from the Whittaker-normalized factor, and the arguments of this chapter do not need it: Section 7.4 proves the fundamental lemma for Definition 7.3.8 directly.

### Transfer of functions

Fix a Haar measure $dx$ on $E^1$. For $\gamma \in \mathcal{A}(x)$, the torus $T_\gamma(F)$ is identified with $E^1$ by an isomorphism $F[\gamma] \cong E$. There are two such isomorphisms, which differ by $\sigma$, and $\sigma$ preserves $dx$ because $E^1$ is compact. So $dx$ gives a well defined measure on each $T_\gamma(F)$, compatible in the sense of Section 7.2. We use these measures in the orbital integrals.

**Definition 7.3.12 (transfer).** Let $E/F$ be a quadratic extension and $f \in C_c^\infty(SL_2(F))$. For $G$-regular $x \in E^1$ put
$$f^{E}(x) = \sum_{\gamma} \Delta_E(x, \gamma) \, O_\gamma(f),$$
where $\gamma$ runs over representatives of the $SL_2(F)$-classes in $\mathcal{A}(x)$. For the split datum and $x \in F^\times$ with $x \ne \pm 1$ put $f^{H}(x) = |D(\gamma)|^{1/2} O_\gamma(f)$ with $\gamma = \mathrm{diag}(x, x^{-1})$. A function $h$ on $H(F)$ is a *transfer* of $f$ if $h(x) = f^H(x)$ for all $G$-regular $x$.

Lean: not stated yet

By Proposition 7.3.9 and Lemma 7.2.4, for any $\gamma \in \mathcal{A}(x)$,
$$f^E(x) = \Delta_E(x, \gamma) \, O^\kappa_\gamma(f), \qquad (7.3.1)$$
where $O^\kappa_\gamma$ is taken with base point $\gamma$. Indeed, replacing $\gamma$ by $\gamma_b$ multiplies both factors by $\eta_E(b)$. So $f^E$ packages the $\kappa$-orbital integrals of $f$ into a function on $E^1$, and $f^E(\bar x) = f^E(x)$. If $f$ is invariant under conjugation by $GL_2(F)$, then $O^\kappa_\gamma(f) = 0$ and $f^E = 0$.

**Theorem 7.3.13 (existence of transfer; Labesse and Langlands, Shelstad).** Let $E/F$ be a quadratic extension and $f \in C_c^\infty(SL_2(F))$. Then the function $f^E$ on the $G$-regular elements of $E^1$ extends to a smooth function on $E^1$. For the split datum, $f^H$ extends to a function in $C_c^\infty(F^\times)$.

Lean: not stated yet

The split case is elementary. With an Iwasawa decomposition $G(F) = N(F) A(F) K$, the function $|D(\gamma)|^{1/2} O_\gamma(f)$ is, up to a constant, $\int_K \int_{N(F)} f(k^{-1} \gamma n k) \, dn \, dk$ times $|x|$ for $\gamma = \mathrm{diag}(x, x^{-1})$, which is a smooth function of compact support on all of $A(F) \cong F^\times$. This is the constant term of Harish-Chandra, and the computation is the one for $GL_2$ in Chapter 2. The elliptic case is a statement about the behavior of $O^\kappa_\gamma(f)$ as $x$ tends to $\pm 1$. Both $O_\gamma(f)$ and $O_{\gamma'}(f)$ are unbounded there, but $|D(\gamma)|^{1/2}$ times their difference, with the sign $\eta_E(\gamma_{21})$, stays smooth. Labesse and Langlands proved this for $p$-adic $F$ in [LL79], with the germ expansion of the orbital integrals near the center, and Shelstad proved it for $F = \mathbb{R}$ in *Notes on L-indistinguishability* and *L-indistinguishability for real groups* (Mathematische Annalen 259, 1982), with the theory of Harish-Chandra of the functions $\theta \mapsto |D(k_\theta)|^{1/2} O_{k_\theta}(f)$. For $F = \mathbb{R}$ one can also see it from Section 7.2: the Fourier coefficient of $f^{\mathbb{C}}$ at the character $e^{i\theta} \mapsto e^{i(k-1)\theta}$ is $-i(\Theta_{D_k^+}(f) - \Theta_{D_k^-}(f))$, and these differences decrease faster than any power of $k$. This follows from the action of the Casimir operator, whose eigenvalue on $D_k^\pm$ grows like $k^2$, and it gives the smoothness of $f^{\mathbb{C}}$ again.

The theorem says that the space of functions $f^E$, for $f \in C_c^\infty(SL_2(F))$, is a space of smooth functions on $E^1$ that are invariant under $x \mapsto \bar x$. One can show that it is the whole space of such functions, but we do not need this.

### Packets attached to characters of the tori

The L-parameters of $T_E$ are the characters of $E^1$, by the Langlands correspondence for tori. The map $\xi_E$ turns a parameter of $T_E$ into a parameter of $SL_2$, and so a character of $E^1$ should give an L-packet of $SL_2(F)$. We describe it.

**Definition 7.3.14 (the packet of a character of E^1).** Let $\theta$ be a character of $E^1$. Choose a character $\tilde\theta$ of $E^\times$ that restricts to $\theta$ on $E^1$. Let $\pi(\tilde\theta)$ be the irreducible representation of $GL_2(F)$ whose Langlands parameter is $\mathrm{Ind}_{W_E}^{W_F} \tilde\theta$, where $\tilde\theta$ is viewed as a character of $W_E$ by class field theory (Volume 6, Theorem 3.3.1 and Proposition 3.3.6 for $p$-adic $F$). Put $\Pi_\theta = \Pi(\pi(\tilde\theta))$.

Lean: not stated yet

**Lemma 7.3.15 (the packets of the tori).** Let $\theta$ be a character of $E^1$.
1. $\Pi_\theta$ does not depend on the choice of $\tilde\theta$, and $\Pi_\theta = \Pi_{\theta^{-1}}$.
2. The projective parameter of $\Pi_\theta$, the image of $\mathrm{Ind}_{W_E}^{W_F}\tilde\theta$ in $PGL_2(\mathbb{C})$, is $\xi_E \circ \varphi_\theta$, where $\varphi_\theta$ is the parameter of $\theta$.
3. Let $F$ be $p$-adic. If $\theta \ne 1$ and $\theta^2 \ne 1$, then $|\Pi_\theta| = 2$. If $\theta^2 = 1$ and $\theta \ne 1$, then $|\Pi_\theta| = 4$. If $\theta = 1$, then $\pi(\tilde\theta)$ is a principal series representation and $|\Pi_\theta| = 2$.

Lean: not stated yet

*Proof.* Two extensions of $\theta$ differ by a character of $E^\times$ that is trivial on $E^1$. Such a character factors through $N : E^\times \to N E^\times \subset F^\times$, so it is $\chi \circ N$ for a character $\chi$ of $F^\times$, since characters of the subgroup $N E^\times$ extend to $F^\times$. And $\mathrm{Ind}(\tilde\theta \cdot \chi \circ N) = \mathrm{Ind}(\tilde\theta) \otimes \chi$, so the representation of $GL_2(F)$ changes by a twist, which does not change the restriction to $SL_2(F)$ (Volume 6, Proposition 3.4.4). The character $\tilde\theta \circ \sigma$ extends $\theta^{-1}$, because $\tilde\theta(\bar x) = \theta(x^{-1})$ for $x \in E^1$, and $\mathrm{Ind}(\tilde\theta \circ \sigma) \cong \mathrm{Ind}(\tilde\theta)$. This proves part 1.

For part 2 we sketch the check. On $W_E$, the parameter $\varphi_\theta$ restricts to the parameter of the character $\theta \circ N_{T}$ of $T_E(E) \cong E^\times$, where $N_T : T_E(E) \to T_E(F)$ is the norm of tori, which under this isomorphism is $z \mapsto z / \bar z$. So $\xi_E \circ \varphi_\theta$ sends $w \in W_E$ to $\mathrm{diag}(\theta(z/\bar z), 1)$, where $z$ corresponds to $w$. The image of $\mathrm{Ind}\,\tilde\theta$ sends it to $\mathrm{diag}(\tilde\theta(z), \tilde\theta(\bar z))$, which equals $\mathrm{diag}(\tilde\theta(z/\bar z), 1) = \mathrm{diag}(\theta(z/\bar z), 1)$ in $PGL_2(\mathbb{C})$. An element of $W_F \smallsetminus W_E$ goes to an element of $\hat T n$ in both cases. In the basis $f, w_0 f$ of the induced representation, with $w_0 \notin W_E$, the element $w_0$ acts by a matrix in $\hat T n$. Two homomorphisms $W_F \to N(\hat T)$ that agree on $W_E$ and send $w_0$ to $t n$ and to $t' n$ are conjugate by an element $u \in \hat T$ with $u^2 = t'/t$, because $u \, t n \, u^{-1} = u^2 t n$ and $\hat T$ is commutative.

For part 3, by Volume 6, Proposition 3.4.3, $|\Pi_\theta| = |X(\pi)|$, the number of characters $\chi$ with $\pi \otimes \chi \cong \pi$, and by the twist property of the correspondence this is the number of $\chi$ with $\mathrm{Ind}\,\tilde\theta \otimes \chi \cong \mathrm{Ind}\,\tilde\theta$. If $\theta = 1$, we can take $\tilde\theta = 1$, and $\mathrm{Ind}\,1 = 1 \oplus \eta_E$ is the parameter of the irreducible principal series $1 \times \eta_E$, whose group $X$ is $\{1, \eta_E\}$ by Volume 6, Example 3.4.9. Let $\theta \ne 1$. Then $\tilde\theta \ne \tilde\theta \circ \sigma$, because $\tilde\theta(z/\bar z) = \theta(z/\bar z)$ and $z \mapsto z/\bar z$ maps $E^\times$ onto $E^1$ by Hilbert's Theorem 90. So $\mathrm{Ind}\,\tilde\theta$ is irreducible. The characters $1$ and $\eta_E$ are in $X$. Let $\chi \notin \{1, \eta_E\}$ be in $X$. Restricting to $W_E$, $\tilde\theta \cdot \chi \circ N$ is $\tilde\theta$ or $\tilde\theta \circ \sigma$. The first case gives $\chi \circ N = 1$, so $\chi \in \{1, \eta_E\}$. So $\tilde\theta^{-1} \cdot \tilde\theta \circ \sigma = \chi \circ N$, which is $\sigma$-invariant. That is, $\mu(z) = \theta(\bar z / z)$ satisfies $\mu(\bar z) = \mu(z)$, so $\theta(z/\bar z)^2 = 1$ for all $z$, and $\theta^2 = 1$. Conversely, if $\theta^2 = 1$ and $\theta \ne 1$, the character $\mu(z) = \theta(\bar z / z)$ of $E^\times$ is $\sigma$-invariant, so it is trivial on $\{ \bar z / z \} = E^1$ and has the form $\chi \circ N$. Then $\chi \notin \{1, \eta_E\}$ because $\mu \ne 1$, and $\mathrm{Ind}\,\tilde\theta \otimes \chi = \mathrm{Ind}(\tilde\theta \mu) = \mathrm{Ind}(\tilde\theta \circ \sigma) \cong \mathrm{Ind}\,\tilde\theta$. So $X$ contains $1, \eta_E, \chi, \chi\eta_E$. It contains nothing else: the argument above shows that every $\chi' \in X$ outside $\{1, \eta_E\}$ has $\chi' \circ N = \tilde\theta^{-1} \cdot \tilde\theta \circ \sigma = \chi \circ N$, so $\chi'/\chi \in \{1, \eta_E\}$. The same argument shows that $X = \{1, \eta_E\}$ when $\theta^2 \ne 1$. $\square$

For $F = \mathbb{R}$ and $\theta(e^{i\theta'}) = e^{im\theta'}$ with $m \ne 0$, $\pi(\tilde\theta)$ is the discrete series $D_{|m|+1}$ of $GL_2(\mathbb{R})$, and $\Pi_\theta = \{ D_{|m|+1}^+, D_{|m|+1}^- \}$. For $m = 0$ the packet consists of the two limits of discrete series, the summands of the principal series of $SL_2(\mathbb{R})$ induced from the sign character.

### Local character identities

The following is the local theorem of Labesse and Langlands and of Shelstad. It says that the difference of characters found for $SL_2(\mathbb{R})$ in Section 7.2 exists for every packet and every local field, and that it is the character of the torus evaluated at the transfer.

**Theorem 7.3.16 (local character identities).** Let $E/F$ be a quadratic extension of local fields, and let $\theta$ be a character of $E^1$. There are a constant $c \ne 0$ and a function $\epsilon : \Pi_\theta \to \{\pm 1\}$ with $\epsilon(\sigma^{t_a}) = \eta_E(a) \, \epsilon(\sigma)$ for $a \in F^\times$, such that for all $f \in C_c^\infty(SL_2(F))$
$$\sum_{\sigma \in \Pi_\theta} \epsilon(\sigma) \, \Theta_\sigma(f) = c \int_{E^1} \theta(x) \, f^E(x) \, dx.$$
The constant depends on the normalization of the measures and of the transfer factor, and on the choice of $\epsilon$, which is unique up to a sign.

Lean: not stated yet

For $F = \mathbb{R}$, Proposition 7.2.10 is the explicit form. With $\theta(e^{i\varphi}) = e^{i(k-1)\varphi}$, $\epsilon(D_k^\pm) = \pm 1$ and the normalization of Proposition 7.3.9, the constant is $c = i$, for the labelling of Proposition 7.2.10 and the measure $d\varphi$ of (7.2.1). For $p$-adic $F$ the theorem is in [LL79]. The function $\epsilon$ is well defined: if $\sigma^{t_a} \cong \sigma$ then $\eta_E(a) = 1$, by the description of the stabilizers in Section 7.6. The right side does not change if $\theta$ is replaced by $\theta^{-1}$, since $f^E(\bar x) = f^E(x)$, in agreement with $\Pi_\theta = \Pi_{\theta^{-1}}$.

Together with Theorem 7.2.8 the identities show that the stable distributions and the transfers to the tori see all the characters. If $|\Pi_\theta| = 2$, the sum of the two characters is stable and the difference is the transfer of a character of $E^1$. If $|\Pi_\theta| = 4$, the packet comes from three tori $T_E$, $T_{E'}$, $T_{E''}$, and the four combinations $\sum_\sigma \epsilon_i(\sigma) \Theta_\sigma$, with $\epsilon_0 = 1$ and $\epsilon_1, \epsilon_2, \epsilon_3$ the functions for the three tori, are the four characters of the group $F^\times / F^{\times 2}$ acting on the packet. They can be inverted to give each $\Theta_\sigma$.

**Remark 7.3.17 (the general form).** For a tempered L-parameter $\varphi$ of a quasi-split group $G$, let $S_\varphi$ be the centralizer of the image of $\varphi$ in $\hat G$. A semisimple $s \in S_\varphi$ gives an endoscopic datum $(H, s, \xi)$ through which $\varphi$ factors, $\varphi = \xi \circ \varphi_H$. The general local character identity says that
$$\sum_{\sigma \in \Pi_\varphi} \langle s, \sigma \rangle \, \Theta_\sigma(f) = S\Theta_{\varphi_H}(f^H),$$
where $\sigma \mapsto \langle s, \sigma \rangle$ is a function determined by the image of $s$ in the component group, and $S\Theta_{\varphi_H}$ is the stable character of the packet of $\varphi_H$. For $SL_2$ and $\varphi = \xi_E \circ \varphi_\theta$, the element $s_0$ lies in $S_\varphi$, the group $H$ is $T_E$, and the stable character of $\varphi_\theta$ is the character $\theta$ itself, which is Theorem 7.3.16. Shelstad proved the general identity for real groups, and Arthur proved it for quasi-split classical groups, as Volume 9 explains.
