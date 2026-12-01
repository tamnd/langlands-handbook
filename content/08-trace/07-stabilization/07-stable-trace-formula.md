---
title: Towards the stable trace formula
nodes: []
sources: [LL79, Ngo10]
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## Towards the stable trace formula

For $SL_2$ every step of the stabilization was explicit. For a general group each step becomes a theory. This section describes, without proofs, the general form of the objects of Sections 7.1 to 7.5, the stabilization of the elliptic terms by Langlands and Kottwitz, and the stable trace formula of Arthur. It ends with the multiplicity formula of Arthur, which generalizes Theorem 7.6.8 and is the subject of Volume 9. We state the results in a simplified form and refer to the original papers for the precise hypotheses.

### Stable conjugacy in general

Let $G$ be a connected reductive group over a field $F$ of characteristic $0$, with $\Gamma = \mathrm{Gal}(\bar F / F)$. For a semisimple $\gamma \in G(F)$ let $G_\gamma$ be its centralizer and $G_\gamma^0$ the identity component.

**Definition 7.7.1 (stable conjugacy, Kottwitz).** Semisimple elements $\gamma, \gamma' \in G(F)$ are *stably conjugate* if there is $g \in G(\bar F)$ with $\gamma' = g \gamma g^{-1}$ and $g^{-1} \tau(g) \in G_\gamma^0(\bar F)$ for all $\tau \in \Gamma$.

Lean: not stated yet

If the derived group of $G$ is simply connected, then $G_\gamma$ is connected by a theorem of Steinberg, and stable conjugacy is conjugacy over $\bar F$. For regular semisimple $\gamma$ the centralizer is a maximal torus $T$, and as in Section 7.1 the $G(F)$-classes in the stable class of $\gamma$ are in bijection with
$$\mathfrak{D}(T/F) = \ker\big( H^1(F, T) \to H^1(F, G) \big).$$
For $SL_2$ and an elliptic torus $T_E$, $H^1(F, SL_2) = 1$ and $\mathfrak{D}(T_E/F) = H^1(F, T_E) = F^\times / N E^\times$, which is Proposition 7.1.11. In general $\mathfrak{D}(T/F)$ is a subset of $H^1(F, T)$, not always a subgroup. For a $p$-adic field the group $H^1(F, T)$ is finite and abelian, and the Tate-Nakayama duality, in the form of Kottwitz, identifies it with the group of characters of $\pi_0(\hat T^\Gamma)$. So each $\kappa \in \pi_0(\hat T^\Gamma)$ gives a character of $H^1(F, T)$, and with it the $\kappa$-orbital integral
$$O^\kappa_\gamma(f) = \sum_{\gamma'} \kappa(\mathrm{inv}(\gamma, \gamma')) \, e(G_{\gamma'}) \, O_{\gamma'}(f),$$
where $\gamma'$ runs over the $G(F)$-classes in the stable class of $\gamma$, and $e(G_{\gamma'}) = \pm 1$ is the sign of Kottwitz, which is $1$ for regular $\gamma'$. The stable orbital integral is the term $\kappa = 1$.

Over a number field, Kottwitz defined a finite abelian group $\mathfrak{K}(T/F)$ that measures the failure of the Hasse principle for conjugacy, in *Stable trace formula: cuspidal tempered terms* (Duke Mathematical Journal 51, 1984) and in *Stable trace formula: elliptic singular terms* (Mathematische Annalen 275, 1986). Its characters play the role of the character $\eta$ of Proposition 7.5.3: the indicator function of the set of families of local classes that come from global classes is the average of the characters of $\mathfrak{K}(T/F)$, up to a factor that counts the global classes in each adelic class. For $SL_2$ and $T_E$, $\mathfrak{K}(T_E/F)$ has order $2$, and its nontrivial character is $\prod_v \eta_{E_v}$.

### Endoscopic data and transfer

**Definition 7.7.2 (endoscopic data).** An *endoscopic datum* for $G$ is a triple $(H, s, \xi)$, where $H$ is a quasi-split group over $F$, $s$ is a semisimple element of $\hat G$, and $\xi : {}^L H \to {}^L G$ is an L-homomorphism, such that $\xi$ restricts to an isomorphism of $\hat H$ onto the identity component of the centralizer of $s$ in $\hat G$, and such that the class of $s$ modulo $Z(\hat G)$ satisfies a condition of invariance under the image of $\xi$. The datum is *elliptic* if $\xi(Z(\hat H)^\Gamma)^0 \subset Z(\hat G)$.

Lean: not stated yet

Here we simplify. Langlands and Shelstad, in *On the definition of transfer factors* (Mathematische Annalen 278, 1987), use a subgroup $\mathcal{H}$ of ${}^L G$ in place of ${}^L H$, because in general the map $\xi$ need not be defined on the L-group of $H$; one then replaces $H$ by a central extension. For $SL_2$ this issue does not arise, and Definition 7.3.2 and Proposition 7.3.4 give the elliptic data: $G$ itself and the tori $T_E$. The quasi-split inner form of $G$ is always an endoscopic group, with $s = 1$. Its contribution is the stable part.

For each endoscopic datum Langlands and Shelstad define the transfer factor $\Delta(\gamma_H, \gamma)$, for $G$-regular $\gamma_H \in H(F)$ and $\gamma \in G(F)$, as a product of terms built from Galois cohomology and from auxiliary data, and they prove its properties: the transformation rule of Proposition 7.3.9, part 1, with $\kappa$ in place of $\eta_E$, and the product formula of Proposition 7.3.10 for a global datum. The *transfer conjecture* says that for each $f \in C_c^\infty(G(F))$ there is $f^H \in C_c^\infty(H(F))$ with
$$SO_{\gamma_H}(f^H) = \sum_\gamma \Delta(\gamma_H, \gamma) \, O_\gamma(f)$$
for all $G$-regular semisimple $\gamma_H$. For $H$ a torus the left side is $f^H(\gamma_H)$ and this is Theorem 7.3.13. For real groups the transfer was proved by Shelstad. For $p$-adic groups it follows from the fundamental lemma by the theorem of Waldspurger cited in Section 7.4. The *fundamental lemma* is the case of the units of the spherical Hecke algebras at unramified places, as in Section 7.4.

### The elliptic part

Let now $F$ be a number field and assume that the derived group of $G$ is simply connected. Kottwitz writes the elliptic part of the geometric side as
$$T^G_e(f) = \sum_{\{\gamma\}} \tau(G_\gamma) \, O_\gamma(f),$$
where $\gamma$ runs over the $G(F)$-classes of elliptic semisimple elements, $\tau(G_\gamma)$ is the Tamagawa number of the centralizer, and the orbital integrals use the Tamagawa measures. The stable elliptic part of a quasi-split group $H$ is
$$ST^H_e(h) = \tau(H) \sum_{\{\gamma_H\}} SO_{\gamma_H}(h),$$
summed over the stable classes of elliptic semisimple elements, with suitable conventions at the singular classes.

**Theorem 7.7.3 (stabilization of the elliptic terms; Langlands, Kottwitz).** Let $G$ be a connected reductive group over a number field $F$ with simply connected derived group, and assume the transfer conjecture and the fundamental lemma for $G$ and its elliptic endoscopic data. For $f = \otimes_v f_v \in C_c^\infty(G(\mathbb{A}))$,
$$T^G_e(f) = \sum_{(H, s, \xi)} \iota(G, H) \, ST^H_e(f^H), \qquad \iota(G, H) = \tau(G) \, \tau(H)^{-1} \, |\mathrm{Out}(H, s, \xi)|^{-1},$$
where the sum runs over the isomorphism classes of elliptic endoscopic data for $G$, and $ST^H_e(f^H)$ is restricted to the $G$-regular classes when only the regular terms are considered.

Lean: not stated yet

Langlands proved the identity for the regular elliptic terms in *Les débuts d'une formule des traces stable* (Publications Mathématiques de l'Université Paris VII 13, 1983), and Kottwitz extended it to all elliptic terms, including the singular ones, in *Stable trace formula: elliptic singular terms*. Theorem 7.5.6 is the regular part of the case $G = SL_2$: the datum $G$ gives $S^G_{\mathrm{ell}}$, with $\iota(G, G) = 1$, and the datum $T_E$ gives the coefficient $\iota(G, T_E) = \frac14$, as in Remark 7.5.8.

The proof has the same structure as for $SL_2$. One groups the classes into stable classes, writes the indicator function of the global classes as an average of characters $\kappa$ of $\mathfrak{K}(T/F)$, and identifies each $\kappa$ with an endoscopic datum $(H, s, \xi)$ and a stable class of $H$. The product of the local $\kappa$-orbital integrals is the product of the local transfers, by the product formula for $\Delta$. Two global facts are needed that were simple for $SL_2$. The first is a formula for Tamagawa numbers.

**Theorem 7.7.4 (Tamagawa numbers; Kottwitz).** Let $G$ be a connected reductive group over a number field $F$. Then
$$\tau(G) = \frac{|\pi_0(Z(\hat G)^\Gamma)|}{|\ker^1(F, Z(\hat G))|}.$$

Lean: not stated yet

For a torus $T$ this is the theorem of Ono used in Proposition 7.1.13, rewritten by duality, and for $T_E$ it gives $\tau(T_E) = |\{\pm 1\}| = 2$. For semisimple simply connected $G$ the formula says $\tau(G) = 1$, which is the conjecture of Weil. Kottwitz proved it in *Tamagawa numbers* (Annals of Mathematics 127, 1988), building on work of Langlands and Lai on the quasi-split case and assuming the Hasse principle for $H^1$ of simply connected groups, which Chernousov completed for groups of type $E_8$. The formula explains the coefficient $\iota(G, H)$: the ratio $\tau(G) / \tau(H)$ compares the sizes of the groups of characters $\kappa$ for $G$ and for $H$. The second fact is the comparison of the global classes in an adelic stable class with the group $\mathfrak{K}(T/F)$, which for $SL_2$ was the Hasse norm theorem.

### The stable trace formula

The elliptic terms are a small part of the trace formula. The other terms come from the Levi subgroups $M$ of $G$ and involve weighted orbital integrals on the geometric side, as in Theorem 2.3.8 for $GL_2$ and in the general trace formula of Arthur described earlier in this volume, and the weighted characters of induced representations on the spectral side. Arthur stabilized the whole invariant trace formula. Write $I^G(f)$ for the invariant trace formula, a distribution with a geometric expansion and a spectral expansion.

**Theorem 7.7.5 (the stable trace formula; Arthur).** Let $G$ be a connected reductive group over a number field. There are stable distributions $S^{H}$ on the quasi-split groups $H$ that occur in elliptic endoscopic data, defined by induction on the dimension, such that for every $f \in C_c^\infty(G(\mathbb{A}))$
$$I^G(f) = \sum_{(H, s, \xi)} \iota(G, H) \, \hat S^{H}(f^H),$$
where the sum runs over the elliptic endoscopic data, and $\hat S^H$ is $S^H$ viewed as a distribution on the space of stable orbital integrals of $H$. If $G$ is quasi-split, the term for $H = G$ is the definition of $S^G$. The identity holds term by term: separately for the geometric and the spectral expansions, and separately for the terms attached to each Levi subgroup.

Lean: not stated yet

Arthur proved this in the series *A stable trace formula I. General expansions*, *A stable trace formula II. Global descent*, and *A stable trace formula III. Proof of the main theorems*. The proof is conditional on the fundamental lemma and on its weighted analogue, and it uses an induction in which the stabilization of the terms for proper Levi subgroups is assumed, and a global descent for the terms that remain. The fundamental lemma is the theorem of Ngô [Ngo10], with the reductions described in Section 7.4. The *weighted fundamental lemma*, which concerns the weighted orbital integrals of the unit element, was proved by Chaudouard and Laumon, by an extension of the method of Ngô to a truncated Hitchin fibration, together with the reductions of Waldspurger. With these results the stable trace formula holds without conditions.

For applications to classical groups one also needs the *twisted* trace formula, for $GL_n$ with the automorphism $g \mapsto {}^t g^{-1}$, and its stabilization. Moeglin and Waldspurger stabilized the twisted trace formula in a long series of papers, collected as *Stabilisation de la formule des traces tordue* in two volumes. The twisted fundamental lemma follows from the work of Ngô by results of Waldspurger.

The stable trace formula is the tool for comparing groups that are not inner forms of $GL_n$. Its stable part $S^G$ depends only on the quasi-split inner form of $G$, so the comparison of Chapter 2, between $GL_2$ and the multiplicative group of a quaternion algebra, generalizes: two inner forms have the same stable distributions, and their trace formulas differ only by endoscopic terms. For $SL_2$ and the inner forms $SL_1(D)$, where $D$ is a quaternion algebra, Labesse and Langlands carried out this comparison in [LL79], with the same tori as endoscopic groups.

### The multiplicity formula of Arthur

The spectral side of the stable trace formula leads to the classification of the automorphic representations of the quasi-split classical groups, in Arthur's book *The endoscopic classification of representations: orthogonal and symplectic groups* (American Mathematical Society Colloquium Publications 61, 2013). We describe the shape of the answer.

For a quasi-split symplectic or special orthogonal group $G$ over a number field, Arthur defines global parameters $\psi$ as formal sums of cuspidal automorphic representations of general linear groups, tensored with representations of $SL_2(\mathbb{C})$, subject to a self-duality condition. For each $\psi$ he defines a global packet $\Pi_\psi$ of representations $\sigma = \otimes_v \sigma_v$ of $G(\mathbb{A})$, a finite group $\mathcal{S}_\psi$, the group of components of the centralizer of $\psi$ in $\hat G$ modulo the center, a character $\epsilon_\psi$ of $\mathcal{S}_\psi$, and a pairing $\langle x, \sigma \rangle$ for $x \in \mathcal{S}_\psi$. The multiplicity formula says that the multiplicity of $\sigma \in \Pi_\psi$ in the discrete spectrum, for the part attached to $\psi$, is
$$m_\psi(\sigma) = \frac{1}{|\mathcal{S}_\psi|} \sum_{x \in \mathcal{S}_\psi} \epsilon_\psi(x) \, \langle x, \sigma \rangle,$$
up to a factor $1$ or $2$ that occurs for even orthogonal groups. The local pairings are normalized by a Whittaker datum, and the local packets are defined by character identities of the form of Theorem 7.3.16 and Remark 7.3.17, for all endoscopic groups at once.

Since $SL_2 = Sp_2$, the case of a symplectic group of rank $1$ is the setting of Section 7.6. The dual group is $PGL_2(\mathbb{C}) \cong SO_3(\mathbb{C})$, and the parameter of a cuspidal $\pi$ of $GL_2(\mathbb{A})$ is its adjoint lift to $GL_3$, the lift of Gelbart and Jacquet. The group $\mathcal{S}_\psi$ is the group of components of the centralizer of the projective parameter, which is $X(\pi)$ in the dihedral cases and trivial otherwise, and the character $\epsilon_\psi$ is trivial for these generic parameters. So the formula of Arthur takes the form of Theorem 7.6.8 for $SL_2$. The parameters with a nontrivial factor $SL_2(\mathbb{C})$ are the nontempered ones. For $SL_2$ the only one is the parameter of the trivial representation, in agreement with the end of Section 7.6. For larger groups the character $\epsilon_\psi$ can be nontrivial, and it is defined by symplectic root numbers. This is the content of Volume 9.

### What remains for Volume 9

The argument for $SL_2$ in this chapter used the full trace formula for $SL_2$ and the trace formulas of the tori. For a general classical group $G$ the plan of Arthur is the following, and Volume 9 follows it.
1. Stabilize the trace formula of $G$ and of its endoscopic groups (Theorem 7.7.5), and the twisted trace formula of $GL_N$.
2. Compare the stable trace formula of $G$ with the twisted trace formula of $GL_N$, where $N$ is the dimension of the standard representation of $\hat G$, to attach parameters to the automorphic representations of $G$.
3. Define the local packets by the twisted character identities with $GL_N$, and prove the local character identities for the endoscopic groups.
4. Prove the multiplicity formula by an induction on the dimension, with a comparison of the spectral sides of all the stabilized formulas at once.

Each step uses the fundamental lemma at almost all places, as in Section 7.5, and the transfer at the other places, as in Section 7.3. The case of $SL_2$ shows every feature in its simplest form: the packets, the pairing, the signs and the averages over a finite group. It does not show the character $\epsilon_\psi$, which needs parameters of higher dimension.
