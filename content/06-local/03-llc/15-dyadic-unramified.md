---
title: Unramified pairs when p = 2
nodes: []
sources: [BH06, Ser79]
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## Unramified pairs when $p = 2$

Sections 3.9 to 3.15 assume $p \ne 2$. But the tame theory of [BH06] does not need all of this hypothesis. An admissible pair $(L/K, \xi)$ needs a tamely ramified extension $L/K$, by Definition 3.3.9. When $p = 2$, a ramified quadratic extension has $e(L|K) = 2 = p$, so it is wildly ramified. So when $p = 2$ the tame pairs are exactly the unramified pairs, and these are the subject of this section. The other supercuspidal representations at $p = 2$ come from wild pairs and from primitive parameters. Weil classified the primitive ones in 1974 in "Exercices dyadiques". They are out of reach of the methods here.

The hypothesis $p \ne 2$ enters the earlier proofs in three ways. First, the proofs divide by 2. Lemma 3.13.14 uses an element $y \in L \smallsetminus K$ with $y^2 \in K$, Proposition 3.13.17 divides by 2 in Steps 1 and 2, and Lemma 3.15.11 uses $c = \mathrm{tr}_{L/K}(\alpha)/2$. Second, Lemma 3.13.11 and Proposition 3.9.8 use the trace of a tamely ramified extension, through its different. Third, some statements, such as the rectifier of Definition 3.9.30 and the Iwahori order case of Theorem 3.15.16, are only stated for $p \ne 2$.

One idea removes most of these uses. In the proofs that divide by 2, the number $1/2$ serves as an element of trace 1, since $\mathrm{tr}_{L/K}(1/2) = 1$. When 2 is not a unit, we take an element of trace 1 in $\mathcal{O}_L$ in its place. Such an element exists exactly when $L/K$ is tame. The main new proof is the descent step from $U^{2j}_{\mathfrak{A}}$ to $U^j_{\mathfrak{A}}$ in Proposition 3.16.9. It uses an integer $\beta$ of $L$ for which $\beta - \sigma\beta$ is a unit, and it does not divide by 2.

We keep the notation of Section 3.15. In particular $\sigma$ is the nontrivial $K$-automorphism of $L$, $M_v(x)$ is the matrix of $x \in L$ in a basis $v$, a character $\psi$ of $K$ has *level one* if it is trivial on $\mathfrak{p}_K$ and not on $\mathcal{O}_K$, and $D = (\psi, \mathfrak{A}, v, \xi_0, \alpha, \Lambda_0, \chi)$ is a tame datum of odd level $n$ with $m = (n + 1)/2$ and $J = \iota_v(L^\times) U^m_{\mathfrak{A}}$. The Lean files write $F$ and $E$ for $K$ and $L$. The Lean files of this section are `Langlands/Local/AdaptedUnramified.lean`, `Langlands/Local/TypeCharAgree.lean`, `Langlands/Local/RectifierProof.lean`, `Langlands/Local/EvenLevelNormal.lean`, `Langlands/Local/EvenDatum.lean`, `Langlands/Local/LevelZeroUncovered.lean` and `Langlands/Local/LocalLanglandsGL2Dyadic.lean`.

### Tame quadratic extensions

**Definition 3.16.1 (tame quadratic extension).** A separable quadratic extension $L/K$ is *tame* if $p \ne 2$ or $L/K$ is unramified.

Lean: `Langlands.LocalGL2.IsTameQuadratic`, `Langlands.LocalGL2.IsUnramifiedExt`

This is the usual notion. The ramification index $e(L|K)$ is 1 or 2. If $p \ne 2$, it is prime to $p$. If $p = 2$, it is prime to $p$ exactly when it is 1. The library states the results of this section with the hypothesis `Langlands.LocalGL2.IsTameQuadratic` in place of $2 \ne 0$ in $k$.

**Lemma 3.16.2 (tame ramified extensions have $p \ne 2$).** Let $L/K$ be tame.
1. If $L/K$ is totally ramified, then $p \ne 2$.
2. If a basis $v$ of $L$ is adapted to $\mathfrak{J}$, then $L/K$ is totally ramified, and so $p \ne 2$.

Lean: `Langlands.LocalGL2.IsTotallyRamifiedExt.not_isUnramifiedExt`, `Langlands.LocalGL2.IsTameQuadratic.two_ne_zero_of_isTotallyRamifiedExt`, `Langlands.LocalGL2.IsAdapted.isTotallyRamifiedExt_of_iwahori`

*Proof.* Part 1. A totally ramified extension has $e(L|K) = 2$, so it is not unramified. By Definition 3.16.1, $p \ne 2$. Part 2. By Definition 3.9.6, $e(L|K) = e_{\mathfrak{J}} = 2$, so $L/K$ is totally ramified. Part 1 applies. $\square$

So a tame datum for an unramified pair at $p = 2$ always has the chain order $\mathfrak{M}$. The statements on $\mathfrak{J}$, such as Theorem 3.15.16, concern only ramified fields. For a tame field, part 2 gives $p \ne 2$ there.

### An integer of trace one

When $p \ne 2$, the element $\beta = 1$ has the unit trace 2. When $p = 2$ the trace of 1 is not a unit, and we need another element. The next lemma is the special fact of characteristic 2 that gives it.

**Lemma 3.16.3 (square roots in the residue field).** Let $p = 2$ and $b \in \mathcal{O}_K$. There is $a \in \mathcal{O}_K$ with $a^2 - b \in \mathfrak{p}_K$.

Lean: `Langlands.LocalGL2.exists_sq_sub_mem_ordBall_one`

*Proof.* In $k$ we have $x^2 - y^2 = (x - y)^2$, since $2 = 0$. So $x^2 = y^2$ gives $x = y$, and the map $x \mapsto x^2$ of $k$ is injective. Since $k$ is finite, it is onto. Take $a$ in $\mathcal{O}_K$ whose class is the square root of the class of $b$. $\square$

**Proposition 3.16.4 (an integer whose trace is a unit).** Let $L/K$ be separable quadratic.
1. If $L/K$ is tame, there is $\beta \in \mathcal{O}_L$ with $\mathrm{tr}_{L/K}(\beta) \in \mathcal{O}_K^\times$.
2. If $L/K$ is not tame, then $\mathrm{tr}_{L/K}(\mathcal{O}_L) \subseteq \mathfrak{p}_K$.

Lean: `Langlands.LocalGL2.unramUnit`, `Langlands.LocalGL2.unramUnit_sub_not_mem_ordBall_one`, `Langlands.LocalGL2.trace_mem_ordBall_one`, `Langlands.LocalGL2.exists_ord_trace_eq_zero`; part 2 is not formalized

*Proof.* Part 1. If $p \ne 2$, take $\beta = 1$, with trace 2. Let $p = 2$, so that $L/K$ is unramified. Then $\mathfrak{p}_K \mathcal{O}_L = \mathfrak{p}_L$, and $k_L$ has degree 2 over $k$. Take $u \in \mathcal{O}_L$ whose class is not in $k$. Then $u - a \notin \mathfrak{p}_L$ for each $a \in \mathcal{O}_K$. Put $t = \mathrm{tr}_{L/K}(u)$ and $n = N_{L/K}(u)$, both in $\mathcal{O}_K$. Suppose that $t \in \mathfrak{p}_K$. Lemma 3.16.3 gives $a \in \mathcal{O}_K$ with $a^2 - n \in \mathfrak{p}_K$. Since $u^2 = t u - n$,
$$(u - a)^2 = t u - 2 a u + (a^2 - n).$$
The three terms lie in $\mathfrak{p}_K \mathcal{O}_L = \mathfrak{p}_L$, since $t$, $2$ and $a^2 - n$ lie in $\mathfrak{p}_K$. So $(u - a)^2 \in \mathfrak{p}_L$. Since $\mathfrak{p}_L$ is a prime ideal, $u - a \in \mathfrak{p}_L$. This is a contradiction. So $t$ is a unit, and $\beta = u$ works.

Part 2. Now $p = 2$ and $L/K$ is ramified, so $k_L = k$. Let $\beta \in \mathcal{O}_L$. There is $a \in \mathcal{O}_K$ with $\beta - a \in \mathfrak{p}_L$. Then $\mathrm{tr}_{L/K}(\beta) = 2a + \mathrm{tr}_{L/K}(\beta - a)$. Here $2a \in \mathfrak{p}_K$. The element $\beta - a$ and its conjugate lie in $\mathfrak{p}_L$, so their sum lies in $\mathfrak{p}_L \cap K = \mathfrak{p}_K$. $\square$

So $\mathrm{tr}_{L/K}(\mathcal{O}_L) = \mathcal{O}_K$ exactly when $L/K$ is tame. This is the form of the classical fact that the trace of the integers is onto exactly when the extension is tamely ramified ([Ser79], Chapter III). The proof of part 1 is direct and does not use the different.

**Corollary 3.16.5 (an element of trace one, and a unit difference).**
1. Let $L/K$ be tame. There is $\gamma \in \mathcal{O}_L$ with $\gamma + \sigma\gamma = 1$.
2. Let $p = 2$ and let $L/K$ be unramified. There is $\beta \in \mathcal{O}_L$ such that $\delta = \beta - \sigma\beta$ is a unit of $\mathcal{O}_L$.
3. Let $L/K$ be ramified and let $p = 2$. Then $\beta - \sigma\beta \in \mathfrak{p}_L$ for each $\beta \in \mathcal{O}_L$.

Lean: part 1 for unramified $L/K$, `Langlands.LocalGL2.exists_integral_add_galConj_eq_one`; part 2, `Langlands.LocalGL2.exists_sub_galConj_inv_mem`; part 3 is not formalized

*Proof.* Part 1. Take $\beta$ as in Proposition 3.16.4 and put $\gamma = \beta / t$ with $t = \mathrm{tr}_{L/K}(\beta)$. Then $\gamma \in \mathcal{O}_L$, and $\gamma + \sigma\gamma = t/t = 1$. Part 2. Take $\beta$ as in Proposition 3.16.4. Then $\delta = \beta - \sigma\beta = 2\beta - t$. Here $2\beta \in \mathfrak{p}_L$ and $t$ is a unit, so $\delta$ is a unit. Part 3. Since $k_L = k$, there is $a \in \mathcal{O}_K$ with $\beta - a \in \mathfrak{p}_L$. Then $\beta - \sigma\beta = (\beta - a) - \sigma(\beta - a)$, and both terms lie in $\mathfrak{p}_L$. $\square$

When $p \ne 2$, the element of part 1 is $\gamma = 1/2$. Part 3 shows that the method of the next sections has no input for wild pairs.

### Trace duality and the element $\alpha$

**Proposition 3.16.6 (trace duality for tame extensions).** Let $L/K$ be tame, and let $\psi$ be a character of $K$ of level one. If $\delta \in L$ and $\psi(\mathrm{tr}_{L/K}(\delta y)) = 1$ for all $y \in \mathfrak{p}_L^k$, then $\delta \in \mathfrak{p}_L^{1-k}$.

Lean: `Langlands.LocalGL2.mem_ordBall_of_forall_psi_trace`

*Proof.* Suppose that $\delta \notin \mathfrak{p}_L^{1-k}$. Then $\delta \ne 0$ and $v_L(\delta) \le -k$, so $\delta^{-1} \in \mathfrak{p}_L^k$. Since $\psi$ has level one, there is $c \in \mathcal{O}_K$ with $\psi(c) \ne 1$. Proposition 3.16.4 gives $\beta \in \mathcal{O}_L$ with a unit trace $t$. Put $y = (c/t) \beta \delta^{-1}$. Then $y \in \mathfrak{p}_L^k$, since $c/t$ and $\beta$ are integers. And $\mathrm{tr}_{L/K}(\delta y) = (c/t) \mathrm{tr}_{L/K}(\beta) = c$. So $\psi(\mathrm{tr}_{L/K}(\delta y)) = \psi(c) \ne 1$. This is a contradiction. $\square$

This is Lemma 3.13.11 for tame $L/K$. The proof there also works for unramified $L/K$ at $p = 2$, since the different of an unramified extension is trivial. The proof here is shorter and uses only the element $\beta$. The proof of Proposition 3.13.12 uses $p \ne 2$ only through Lemma 3.13.11, so it holds for each tame $L/K$ by Proposition 3.16.6. The proof of Proposition 3.9.8 uses only this injectivity and a count of two finite groups. So Proposition 3.9.8 holds for each tame $L/K$: if $(L/K, \xi)$ is admissible of level $n \ge 1$, there is $\alpha \in L$ with $v_L(\alpha) = -n$ and $\xi(1 + y) = \psi(\mathrm{tr}_{L/K}(\alpha y))$ for $y \in \mathfrak{p}_L^m$. In the library this is `Langlands.LocalGL2.exists_eq_psi_trace` and `Langlands.LocalGL2.IsAdmissible.exists_alpha`, with the hypothesis `Langlands.LocalGL2.IsTameQuadratic`. The proof of Proposition 3.10.21 does not use $p \ne 2$ at all. So for an unramified minimal pair at $p = 2$ the element $\alpha$ is minimal of level $n$, by `Langlands.LocalGL2.IsMinimal.isMinimalElt_unram`, and $(\mathfrak{M}, n, \alpha)$ is a simple stratum, by `Langlands.LocalGL2.IsMinimal.exists_isSimpleStratum_unram`.

### Minimal elements

Lemma 3.15.11 shows that a minimal element is far from its conjugate. Its proof writes $\alpha - \mathrm{tr}(\alpha)/2 = (\alpha - \sigma\alpha)/2$. The next proposition uses $\beta$ in place of $1/2$.

**Proposition 3.16.7 (a minimal element is far from its conjugate).** Let $L/K$ be tame, and let $\alpha \in L$ be minimal of level $n$.
1. $\alpha - \sigma\alpha \notin \mathfrak{p}_L^{1-n}$.
2. Let $v$ be adapted to $\mathfrak{A}$. Then $\mathrm{disc}(M_v(\alpha)) \ne 0$ and $e_{\mathfrak{A}} \, v_K(\mathrm{disc}(M_v(\alpha))) \le -2n$.

Lean: `Langlands.LocalGL2.IsMinimalElt.sub_galConj_not_mem`, `Langlands.LocalGL2.algebraMap_disc_leftMulMatrix`, `Langlands.LocalGL2.disc_ne_zero_and_ord_le`

*Proof.* Part 1. Take $\beta \in \mathcal{O}_L$ with a unit trace $t$, by Proposition 3.16.4, and put $c = \mathrm{tr}_{L/K}(\alpha\beta)/t \in K$. Then
$$t \alpha - \mathrm{tr}_{L/K}(\alpha\beta) = \alpha\beta + \alpha\,\sigma\beta - \alpha\beta - \sigma\alpha\,\sigma\beta = (\alpha - \sigma\alpha)\,\sigma\beta,$$
so $\alpha - c = (\alpha - \sigma\alpha) \, \sigma\beta / t$. The factor $\sigma\beta/t$ is an integer. If $\alpha - \sigma\alpha \in \mathfrak{p}_L^{1-n}$, then $\alpha - c \in \mathfrak{p}_L^{1-n}$ and $\alpha \in K + \mathfrak{p}_L^{1-n}$. This contradicts Definition 3.9.9. Part 2. The proof of Lemma 3.15.11, part 3, uses only parts 1 and 2 of that lemma. Part 1 of Lemma 3.15.11 holds for each $L$, and part 1 here replaces part 2 there. $\square$

The proof of Proposition 3.15.12 uses $p \ne 2$ only through Lemma 3.15.11, part 2. So Proposition 3.15.12 holds for tame $L/K$, and the library states it so, as `Langlands.LocalGL2.sub_mem_or_sub_galConj_mem`.

The same element gives the converse of Proposition 3.10.21 in a strong form. A character $\xi$ of $L^\times$ is *compatible* with $\alpha$ if $\xi(y) = \psi(\mathrm{tr}_{L/K}(\alpha(y - 1)))$ for $y \in U^m_L$, as in Definition 3.9.12.

**Proposition 3.16.8 (compatible characters are minimal).** Let $L/K$ be tame, let $\psi$ have level one, let $\alpha \in L$ be minimal of level $n \ge 1$, and let $\xi$ be compatible with $\alpha$.
1. There is $y \in U^n_L$ with $N_{L/K}(y) = 1$ and $\xi(y) \ne 1$.
2. $\xi$ has level $n$, and $\xi|_{U^n_L}$ does not factor through $N_{L/K}$.

Lean: `Langlands.LocalGL2.IsCompatible.exists_norm_eq_one`, `Langlands.LocalGL2.IsCompatible.isMinimal`

*Proof.* For $x \in \mathfrak{p}_L^n$ we have $1 + x \in U^n_L \subseteq U^m_L$, so $\xi(1 + x) = \psi(\mathrm{tr}_{L/K}(\alpha x))$. For $x \in \mathfrak{p}_L^{n+1}$, $\alpha x \in \mathfrak{p}_L$. Its trace $\alpha x + \sigma(\alpha x)$ lies in $\mathfrak{p}_L \cap K = \mathfrak{p}_K$, where $\psi$ is trivial. So $\xi$ is trivial on $U^{n+1}_L$.

Part 1. Take $c \in \mathcal{O}_K$ with $\psi(c) \ne 1$, and $\beta \in \mathcal{O}_L$ with a unit trace $\tau$. By Proposition 3.16.7, $v_L(\alpha - \sigma\alpha) \le -n$, so $(\alpha - \sigma\alpha)^{-1} \in \mathfrak{p}_L^n$. Put
$$t' = (c/\tau) \, \beta \, (\alpha - \sigma\alpha)^{-1} \in \mathfrak{p}_L^n, \qquad w = 1 + t', \qquad y = w / \sigma(w).$$
Then $w$ and $\sigma(w) = 1 + \sigma t'$ lie in $U^n_L$, so $y \in U^n_L$, and $N_{L/K}(y) = w \sigma(w) / (\sigma(w) w) = 1$. By the first paragraph and $\mathrm{tr}_{L/K}(\alpha \, \sigma t') = \mathrm{tr}_{L/K}(\sigma\alpha \, t')$,
$$\xi(y) = \psi(\mathrm{tr}_{L/K}(\alpha t')) \, \psi(\mathrm{tr}_{L/K}(\sigma\alpha \, t'))^{-1} = \psi(\mathrm{tr}_{L/K}((\alpha - \sigma\alpha) t')) = \psi((c/\tau)\,\mathrm{tr}_{L/K}(\beta)) = \psi(c) \ne 1.$$
Part 2. By part 1, $\xi$ is not trivial on $U^n_L$, and by the first paragraph it is trivial on $U^{n+1}_L$. So $\xi$ has level $n$. If $\xi|_{U^n_L}$ were $\phi \circ N_{L/K}$, then $\xi(y) = \phi(1) = 1$, which contradicts part 1. $\square$

### The descent without division by 2

Section 3.13 proves that two data for one pair, with the same chain order and basis, have characters that agree on $U^m_{\mathfrak{A}}$. The core is Proposition 3.13.17, one step from $U^{2j}_{\mathfrak{A}}$ to $U^j_{\mathfrak{A}}$. It conjugates by $g = \iota_v(y)$ with $y^2 \in K$, and splits $u \in U^j_{\mathfrak{A}}$ into a part that commutes with $g$ and a part that anticommutes. For $p = 2$ both tools fail. In characteristic 2 there is no $y \in L \smallsetminus K$ with $y^2 \in K$, and in characteristic 0 such a $y$ exists, but the split divides by 2.

The new step conjugates by $\iota_v(\beta)$ for an integer $\beta$ with $\delta = \beta - \sigma\beta$ a unit. It splits a matrix $X$ into a part that commutes with $M_v(L)$ and a part $X_-$ with $X_- M_v(x) = M_v(\sigma x) X_-$ for $x \in L$. The projection to the first part is $X \mapsto (X B - B' X) D$, with the matrices $B$, $B'$ and $D$ of $\beta$, $\sigma\beta$ and $\delta^{-1}$. It has integral coefficients because $\delta$ is a unit.

**Proposition 3.16.9 (one step of the descent from a unit difference).** Let $v$ be adapted to $\mathfrak{A}$. Let $\beta \in \mathcal{O}_L$ be such that $\delta = \beta - \sigma\beta$ is a unit of $\mathcal{O}_L$. Let $H \le GL_2(K)$ be a subgroup that contains $\iota_v(L^\times)$ and the commutators $y b y^{-1} b^{-1}$ for $y \in \iota_v(L^\times)$ and $b \in U^m_{\mathfrak{A}}$. Let $j \ge 1$ with $j \ge m$. If $U^{2j}_{\mathfrak{A}} \le H$, then $U^j_{\mathfrak{A}} \le H$. There is no condition on $p$.

Lean: `Langlands.LocalGL2.unitsFilt_le_of_two_mul_le_of_sub_galConj`

*Proof.* Since $\delta \ne 0$, $\beta \notin K$ and $\beta \ne 0$. Put $B = M_v(\beta)$, $B' = M_v(\sigma\beta)$ and $D = M_v(\delta^{-1})$. These lie in $\mathfrak{A}$, by Proposition 3.9.7, part 1, since $\beta$, $\sigma\beta$ and $\delta^{-1}$ lie in $\mathcal{O}_L$. The matrices $B$, $B'$ and $D$ commute with each other, since $M_v$ is a homomorphism from the field $L$. Also $B + B' = T$ and $B B' = N$ are the scalar matrices of $\mathrm{tr}_{L/K}(\beta)$ and $N_{L/K}(\beta)$, so $B^2 = T B - N$, and $(B - B') D = M_v(\delta \delta^{-1}) = 1$. Let $u \in U^j_{\mathfrak{A}}$.

Step 1: the part that commutes with $B$. For a matrix $X$ put $\pi(X) = (X B - B' X) D$. We claim that $\pi(X)$ commutes with $B$. Indeed, $B (X B - B' X) = B X B - N X$, and
$$(X B - B' X) B = X (T B - N) - B' X B = (T - B') X B - N X = B X B - N X,$$
since $T$ is a scalar. So $X B - B' X$ commutes with $B$, and so does $\pi(X)$, since $D$ commutes with $B$. Next, $\pi$ is $K$-linear, $\pi(1) = (B - B') D = 1$, and $\pi(\mathfrak{P}^j_{\mathfrak{A}}) \subseteq \mathfrak{P}^j_{\mathfrak{A}}$, since $B$, $B'$ and $D$ lie in $\mathfrak{A}$. Put $u_+ = \pi(u) = 1 + \pi(u - 1)$. Then $u_+ \in 1 + \mathfrak{P}^j_{\mathfrak{A}} = U^j_{\mathfrak{A}}$, since $j \ge 1$. By Lemma 3.13.15, applied to $\beta \notin K$, $u_+ \in \iota_v(L^\times) \le H$.

Step 2: the rest. Since $u_+$ commutes with $B$, and $L = K[\beta]$, it commutes with $M_v(L)$, and in particular with $B - B'$ and $D$. Put $u_- = u - u_+ = (u - 1) - (u_+ - 1) \in \mathfrak{P}^j_{\mathfrak{A}}$. Then
$$u_- B - B' u_- = (u B - B' u) - (u_+ B - B' u_+) = (u B - B' u) - u_+ (B - B') = (u B - B' u) - (u B - B' u) D (B - B') = 0.$$
So $u_- B = B' u_-$. Since $B = T - B'$, this gives $B u_- = T u_- - B' u_- = u_- (T - B) = u_- B'$. Put $Z = u_+^{-1} u - 1 = u_+^{-1} u_-$. Then $Z \in \mathfrak{A} \mathfrak{P}^j_{\mathfrak{A}} = \mathfrak{P}^j_{\mathfrak{A}}$, and $B Z = u_+^{-1} B u_- = u_+^{-1} u_- B' = Z B'$.

Step 3: a commutator. Put $Z' = -Z B D \in \mathfrak{P}^j_{\mathfrak{A}}$ and $b = 1 + Z'$. Then $b \in U^j_{\mathfrak{A}} \subseteq U^m_{\mathfrak{A}}$, since $j \ge m$. Since $B$ commutes with $D$ and $B Z = Z B'$,
$$B b B^{-1} = 1 - B Z B D B^{-1} = 1 - Z B' D.$$
Now $B D - B' D = 1$, so $-B' D = 1 - B D$, and $B b B^{-1} = 1 + Z - Z B D = b + Z$. So the commutator $c = B b B^{-1} b^{-1}$ equals $1 + Z b^{-1}$. It lies in $H$, by the hypothesis with $y = \iota_v(\beta)$ and $b \in U^m_{\mathfrak{A}}$.

Step 4: the rest is deep. We have
$$c^{-1}(1 + Z) - 1 = c^{-1}(1 + Z - c) = c^{-1} Z (1 - b^{-1}) = c^{-1} Z Z' b^{-1}.$$
The factors $c^{-1}$ and $b^{-1}$ lie in $\mathfrak{A}$, and $Z Z' \in \mathfrak{P}^{2j}_{\mathfrak{A}}$. So $c^{-1}(1 + Z) \in U^{2j}_{\mathfrak{A}} \le H$. Finally $u = u_+ (1 + Z) = u_+ \cdot c \cdot c^{-1}(1 + Z)$ is a product of three elements of $H$. $\square$

**Remark 3.16.10 (comparison with the old step).** Identify $K^2$ with $L$ by $v$, so that $M_2(K) = \mathrm{End}_K(L)$. This algebra is the direct sum of $M_v(L)$ and the space $L^-$ of the $X$ with $X M_v(x) = M_v(\sigma x) X$ for $x \in L$. In the proof, $u_+ - 1$ is the part of $u - 1$ in $M_v(L)$, and $u_-$ is the part in $L^-$. On $L^-$, conjugation by $B$ is right multiplication by $M_v(\sigma\beta/\beta)$, so $\mathrm{Ad}(B) - 1$ is right multiplication by $M_v(-\delta/\beta)$. Step 3 inverts it: $Z' = -Z \, M_v(\gamma)$ with $\gamma = \beta/\delta$, and $(\mathrm{Ad}(B) - 1) Z' = Z$. The element $\gamma$ lies in $\mathcal{O}_L$, and $\gamma + \sigma\gamma = (\beta - \sigma\beta)/\delta = 1$, since $\sigma\delta = -\delta$. So $\gamma$ is an element of trace 1, as in Corollary 3.16.5. The old step is the case $\beta = y$ with $y^2 \in K$. Then $\sigma y = -y$, $\delta = 2y$, $\gamma = 1/2$, and $\pi(X) = (X + g X g^{-1})/2$ with $g = \iota_v(y)$. When $p = 2$, $\gamma = 1/2$ is not an integer, and Steps 1 and 2 of Proposition 3.13.17 leave $\mathfrak{P}^j_{\mathfrak{A}}$. Exercise 58 shows that no choice of $y$ helps.

**Corollary 3.16.11 (the descent for tame extensions).** Let $L/K$ be tame, let $v$ be adapted to $\mathfrak{A}$, let $m \ge 1$, and let $H$ be as in Proposition 3.16.9. If $U^N_{\mathfrak{A}} \le H$ for some $N$, then $U^m_{\mathfrak{A}} \le H$.

Lean: `Langlands.LocalGL2.exists_sub_galConj_inv_mem`, `Langlands.LocalGL2.unitsFilt_le_of_commutator_mem`

*Proof.* If $p \ne 2$, this is Corollary 3.13.18. If $p = 2$, then $L/K$ is unramified, and Corollary 3.16.5, part 2, gives $\beta$. The proof of Corollary 3.13.18 runs with Proposition 3.16.9 in place of Proposition 3.13.17. $\square$

The proof of Theorem 3.13.19 uses $p \ne 2$ only through Corollary 3.13.18, and Corollary 3.16.11 replaces it. So the conclusion of Theorem 3.13.19 holds for the data of each tame pair: the characters $\Lambda$ and $\Lambda'$ agree on $U^m_{\mathfrak{A}}$, and $\pi_D$ depends only on the isomorphism class of the pair. In the library, the statements `Langlands.LocalGL2.TypeCharUnitsAgree`, `Langlands.LocalGL2.TypeRepIndependent`, `Langlands.LocalGL2.TypeRepInjective`, `Langlands.LocalGL2.TypeIntertwiningIso` and `Langlands.LocalGL2.TypeNormalizerRamifiedField` take the hypothesis `Langlands.LocalGL2.IsTameQuadratic` for each pair in place of $2 \ne 0$ in $k$. Lemma 3.16.2, part 2, supplies $p \ne 2$ in the proofs on $\mathfrak{J}$. A minimal unramified pair of odd level has a tame datum for each $p$, by `Langlands.LocalGL2.nonempty_tameDatum_of_isMinimal`.

### Norms, the rectifier and the even level

The element of trace 1 also replaces $1/2$ in a lemma on norms of units. It is used for the supercuspidal representations of level zero.

**Lemma 3.16.12 (norms of units, unramified case).** Let $L/K$ be unramified.
1. Let $m \ge 1$ and $u \in U^m_K$. There is $b \in U^m_L$ with $u \, N_{L/K}(b)^{-1} \in U^{m+1}_K$.
2. Let $\phi$ be a smooth character of $K^\times$ with $\phi \circ N_{L/K}$ trivial on $U^1_L$. Then $\phi$ is trivial on $U^1_K$.

Lean: `Langlands.LocalGL2.exists_integral_add_galConj_eq_one`, `Langlands.LocalGL2.exists_mul_inv_normUnits_mem_unitFilt`, `Langlands.LocalGL2.trivial_unitFilt_one_of_comp_normUnits`

*Proof.* Part 1. Corollary 3.16.5, part 1, gives $\gamma \in \mathcal{O}_L$ with $\gamma + \sigma\gamma = 1$. Write $u = 1 + x$ with $x \in \mathfrak{p}_K^m$, and put $b = 1 + x\gamma \in U^m_L$. Then
$$N_{L/K}(b) = (1 + x\gamma)(1 + x\sigma\gamma) = 1 + x + x^2 N_{L/K}(\gamma) = u + x^2 N_{L/K}(\gamma).$$
So $u \, N_{L/K}(b)^{-1} - 1 = -x^2 N_{L/K}(\gamma) N_{L/K}(b)^{-1} \in \mathfrak{p}_K^{2m} \subseteq \mathfrak{p}_K^{m+1}$. Part 2. Since $\phi$ is smooth, it is trivial on $U^M_K$ for some $M \ge 1$. Suppose that $\phi$ is trivial on $U^{m+1}_K$ with $m \ge 1$, and let $u \in U^m_K$. Take $b$ as in part 1. Then $\phi(u) = \phi(u \, N_{L/K}(b)^{-1}) \, \phi(N_{L/K}(b)) = 1$. By downward induction, $\phi$ is trivial on $U^1_K$. $\square$

For $p \ne 2$ one can take $b = 1 + x/2$ in part 1, and the library first used that choice. With Lemma 3.16.12 the results on the pairs of level zero hold for all $p$, for example `Langlands.LocalGL2.TamePair.levelZeroClass_eq_iff` and `Langlands.LocalGL2.exists_isLevelZero_iso`. The library also builds the correspondence for all $p$ on the classes that are not supercuspidal and on the supercuspidal classes of level zero. This is in `Langlands/Local/LocalLanglandsGL2Dyadic.lean`.

The rectifier of Definition 3.9.30, input 4, is easy for unramified pairs, and the proof does not use $p$.

**Proposition 3.16.13 (the rectifier on unramified pairs, [BH06] 34.4).** Let $L/K$ be unramified, and let $\Delta$ be the character $x \mapsto i^{v_K(N_{L/K}(x))}$ of $L^\times$.
1. $\Delta(x) = (-1)^{v_L(x)}$. So $\Delta$ is trivial on $\mathcal{O}_L^\times$, $\Delta \circ \sigma = \Delta$ and $\Delta^{-1} = \Delta$.
2. $\Delta|_{K^\times} = \kappa_{L/K}$.
3. For each admissible $\xi$, $(L/K, \Delta\xi)$ is admissible, $\Delta(\xi\chi_L) = (\Delta\xi)\chi_L$ for each character $\chi$ of $K^\times$, and $\Delta\xi^{-1} = (\Delta\xi)^{-1}$.

Lean: `Langlands.LocalGL2.rectUnr`, `Langlands.LocalGL2.rect_ord_normUnits`, `Langlands.LocalGL2.rectChar`, `Langlands.LocalGL2.rectChar_of_unr`, `Langlands.LocalGL2.rectUnr_comp_galConj`, `Langlands.LocalGL2.rectUnr_normUnits_inv`, `Langlands.LocalGL2.rectChar_restrict`, `Langlands.LocalGL2.rectChar_comp_galConj`, `Langlands.LocalGL2.rectChar_inv`

*Proof.* Part 1. Since $L/K$ is unramified, a uniformizer $\varpi$ of $K$ is one of $L$, and $N_{L/K}(\varpi) = \varpi^2$. Each $x \in L^\times$ is $\varpi^{v_L(x)} w$ with $w \in \mathcal{O}_L^\times$, and $N_{L/K}(w)$ is a unit. So $v_K(N_{L/K}(x)) = 2 v_L(x)$ and $\Delta(x) = i^{2 v_L(x)} = (-1)^{v_L(x)}$. The other claims follow, since $v_L(\sigma x) = v_L(x)$. Part 2. For $a \in K^\times$, $\Delta(a) = (-1)^{v_K(a)}$. The norm group $N_{L/K}(L^\times)$ is the set of $a$ with $v_K(a)$ even, by the computation of part 1 and the surjectivity of the norm on units ([Ser79], Chapter V). So $(-1)^{v_K}$ is the character $\kappa_{L/K}$ with kernel the norm group. Part 3. $\Delta = \mu \circ N_{L/K}$ with $\mu = i^{v_K}$, so $\Delta\xi$ is the twist $\xi \mu_L$, which is admissible. Twists commute, and part 1 gives $\Delta^{-1} = \Delta$. $\square$

So input 4 of Definition 3.9.30 holds on the unramified pairs for all $p$. The library proves the full statement `Langlands.LocalGL2.rectifier_holds` only for $p \ne 2$, because the ramified part needs $p \ne 2$. When $p = 2$ the ramified pairs are wild, and the rectifier there is not tame: the character $\theta_\xi$ of [BH06], section 34, can have order 2, since Hensel's lemma for square roots fails.

For a pair of even level $n = 2l$, Remark 3.9.14 replaces the character $\Lambda$ by a representation of $J_\alpha$ of dimension $q$. [BH06], 19.3, fixes this representation by a condition on its determinant on $L^\times$. The proof uses that $p$ is prime to the exponent of the group $L^\times / K^\times U^1_L$.

**Lemma 3.16.14 (the exponent is prime to $p$).** Let $L/K$ be tame, and let $M$ be $q^2 - 1$ if $L/K$ is unramified and $2$ if $L/K$ is ramified.
1. $L^\times / K^\times U^1_L$ is killed by $M$.
2. $p$ does not divide $M$.

Lean: `Langlands.LocalGL2.cycExp`, `Langlands.LocalGL2.coprime_ringChar`

*Proof.* Part 1. If $L/K$ is unramified, $L^\times = \varpi^{\mathbb{Z}} \mu_{q^2 - 1} U^1_L$ with $\varpi \in K^\times$, so the quotient is a quotient of $\mu_{q^2 - 1}$. If $L/K$ is ramified with uniformizer $\varpi_L$, the quotient is generated by $\varpi_L$ and $\mu_{q-1} \subseteq K^\times$, and $\varpi_L^2 \in K^\times \mathcal{O}_L^\times = K^\times U^1_L$, since $\mathcal{O}_L^\times = \mu_{q-1} U^1_L$. Part 2. In the unramified case $q^2 - 1 \equiv -1$ modulo $p$. In the ramified case $p \ne 2$, by Lemma 3.16.2. $\square$

At $p = 2$ the representation of Remark 3.9.14 has dimension $q$, a power of 2, and the exponent $q^2 - 1$ is odd. So the determinant condition is still available. The library proves the existence and the uniqueness of these representations, `Langlands.LocalGL2.exists_evenType_detNormal` and `Langlands.LocalGL2.evenType_equiv_of_detNormal`, for tame $L/K$.

A pair of even level has an unramified field, for each $p$. Indeed, if $L/K$ is totally ramified, then a minimal element $\alpha$ of $L$ has $v_L(\alpha)$ odd, so the level of the pair is odd. The library proves this as `Langlands.LocalGL2.EvenDatum.isUnramifiedExt`. So the even level needs no hypothesis on $p$: an unramified pair of even level has an even datum (`Langlands.LocalGL2.TamePair.nonempty_evenDatum`), and its class determines the pair (`Langlands.LocalGL2.evenParam_eq_iff`).

### The example $K = \mathbb{Q}_2$

**Example 3.16.15 (the field $\mathbb{Q}_2(\zeta_3)$).** Let $K = \mathbb{Q}_2$ and $L = \mathbb{Q}_2(\zeta)$ with $\zeta$ a primitive cube root of 1. The polynomial $X^2 + X + 1$ is irreducible over $\mathbb{F}_2$, so $L/K$ is unramified and $k_L = \mathbb{F}_4$. Then $\sigma\zeta = \zeta^2 = -1 - \zeta$, $\mathrm{tr}_{L/K}(\zeta) = -1$ and $N_{L/K}(\zeta) = 1$. The element $\beta = 1$ has trace $2 \in \mathfrak{p}_K$. The element $\beta = \zeta$ has the unit trace $-1$, as in Proposition 3.16.4. The element of trace 1 of Corollary 3.16.5 is $\gamma = -\zeta$. The unit difference is
$$\delta = \zeta - \zeta^2 = 2\zeta + 1 = \sqrt{-3}, \qquad \delta^2 = -3,$$
a unit of $\mathcal{O}_L$. The basis $v = (1, \zeta)$ is adapted to $\mathfrak{M}$, by Proposition 3.9.7, part 2. In this basis
$$B = M_v(\zeta) = \begin{pmatrix} 0 & -1 \\ 1 & -1 \end{pmatrix}, \quad B' = -1 - B = \begin{pmatrix} -1 & 1 \\ -1 & 0 \end{pmatrix}, \quad M_v(\delta) = \begin{pmatrix} 1 & -2 \\ 2 & -1 \end{pmatrix}, \quad D = \frac{1}{3} \begin{pmatrix} -1 & 2 \\ -2 & 1 \end{pmatrix}.$$
The determinant of $M_v(\delta)$ is $3$, a unit of $\mathbb{Z}_2$, so $D \in M_2(\mathbb{Z}_2)$. The $K$-linear map $\sigma$ has the matrix $s = \begin{pmatrix} 1 & -1 \\ 0 & -1 \end{pmatrix}$, and $s B s^{-1} = B'$. The space $L^-$ of Remark 3.16.10 is $M_v(L) s$. For example, the projection of Step 1 is $\pi(E_{11}) = M_v((1 - \zeta)/3)$, and $E_{11} - \pi(E_{11})$ lies in $L^-$. Exercise 60 checks this. So Proposition 3.16.9 applies to every tame datum over $L$, and the descent of Section 3.13 holds there.

The other inputs are also explicit. The rectifier of Proposition 3.16.13 is $\Delta(x) = (-1)^{v_L(x)}$. Its value $\Delta(2) = -1$ equals $\kappa_{L/K}(2)$, since 2 is not a norm from $L$. The group $L^\times / K^\times U^1_L$ is cyclic of order 3, the image of $\mu_3 = \{1, \zeta, \zeta^2\}$, and its exponent 3 is odd, as in Lemma 3.16.14.

**Example 3.16.16 (a pair of level one over $\mathbb{Q}_2(\zeta_3)$).** Keep Example 3.16.15. Let $\psi(x) = e^{2\pi i \{x/2\}}$. It is trivial on $2\mathbb{Z}_2$, and $\psi(1) = -1$, so it has level one. Let $\alpha = \zeta/2$, so that $v_L(\alpha) = -1$ and $n = m = 1$. The element $\alpha$ is minimal of level 1. Indeed, if $\zeta/2 - a \in \mathcal{O}_L$ with $a \in \mathbb{Q}_2$, then $2a \in \mathbb{Z}_2$ and $\zeta - 2a \in 2\mathcal{O}_L$, so the class of $\zeta$ lies in $\mathbb{F}_2$, which is false. As in Proposition 3.16.7, $\alpha - \sigma\alpha = \sqrt{-3}/2$ has valuation $-1$. Let $\xi$ be a character of $L^\times$ with $\xi(1 + x) = \psi(\mathrm{tr}_{L/K}(\alpha x))$ for $x \in 2\mathcal{O}_L$. This formula is a character of $U^1_L$, since $\mathrm{tr}_{L/K}(\alpha x x') \in 2\mathbb{Z}_2$ for $x, x' \in 2\mathcal{O}_L$, and it extends to $L^\times$. Then $\xi$ is compatible with $\alpha$.

The witness of Proposition 3.16.8 uses $c = 1$, $\beta = \zeta$ and $\tau = -1$. Then
$$t' = -\frac{2\zeta}{\sqrt{-3}} = \frac{-4 - 2\zeta}{3}, \qquad w = 1 + t' = -\frac{1 + 2\zeta}{3} = \frac{1}{\sqrt{-3}}, \qquad y = \frac{w}{\sigma w} = -1.$$
So the witness is $y = -1 \in U^1_L$, with $N_{L/K}(-1) = 1$, and $\xi(-1) = \xi(1 + (-2)) = \psi(\mathrm{tr}_{L/K}(-\zeta)) = \psi(1) = -1$. So $\xi|_{U^1_L}$ does not factor through the norm, and $(L/K, \xi)$ is a minimal pair of level 1. Its type lives on $J = \iota_v(L^\times) U^1_{\mathfrak{M}}$, and the descent of Proposition 3.16.9 with $j = 1$ takes $U^2_{\mathfrak{M}}$ to $U^1_{\mathfrak{M}}$. Compare Exercise 41, where $-1 \in U^1_K$ also appears.

### What is open for $p = 2$

**Remark 3.16.17 (what is open for $p = 2$).** For unramified pairs at $p = 2$ this section gives trace duality, the element $\alpha$, the minimality of compatible characters, the descent, the norms of units, the rectifier and the coprimality of Lemma 3.16.14. So the types of unramified pairs, at odd and at even level, and the classes of level zero, are available for $p = 2$. The following is still open in the library.
1. The correspondence on the unramified dihedral classes of positive level, `Langlands.LocalLanglandsGL2DyadicUnramified`. It needs the Galois side for $p = 2$ and a proof that each such class comes from an unramified pair. The proof for $p \ne 2$ classifies the simple strata with a square root of the discriminant, so it does not apply.
2. The ramified dihedral classes, `Langlands.LocalLanglandsGL2DyadicRamified`. Here $L/K$ is wild, Proposition 3.16.4, part 2, and Corollary 3.16.5, part 3, show that the method of this section has no input, and the types are not tame.
3. The primitive classes, `Langlands.LocalLanglandsGL2DyadicPrimitive`, with Weil's classification and the work of Kutzko.

The statement `Langlands.localLanglandsGL2DyadicDihedral_of_unramified_ramified` joins items 1 and 2. Exercises 58 to 62 work through the main steps of this section.
