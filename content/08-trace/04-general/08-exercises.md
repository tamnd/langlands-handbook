---
title: Exercises and notes
nodes: []
sources: [AC89]
status: drafted
drafted_by: writer@claude-opus-5-5
reviewed_by: []
---
## Exercises

1. Let $G$ be split of type $B_2$, with simple roots $\alpha_1 = e_1 - e_2$ and $\alpha_2 = e_2$ in $\mathbb{R}^2$ and the standard inner product. Show that the simple coroots are $\alpha_1^\vee = e_1 - e_2$ and $\alpha_2^\vee = 2 e_2$, that their Gram matrix has a negative off-diagonal entry, and that the dual basis has a Gram matrix with positive entries, as Lemma 4.2.1 says. Do the same for $G_2$, with $\alpha_1 = e_1 - e_2$ and $\alpha_2 = -2e_1 + e_2 + e_3$ in the plane $x_1 + x_2 + x_3 = 0$.

2. Show that the dual of an acute basis need not be obtuse. Let $V = \mathbb{R}^3$ and let $e_1, e_2, e_3$ be a basis with the Gram matrix
$$\begin{pmatrix} 1 & a & a \\ a & 1 & 0 \\ a & 0 & 1 \end{pmatrix}, \qquad 0 < a < 1/\sqrt2.$$
Show that the basis is acute, that the dual basis has the Gram matrix given by the inverse, and that the entry of the inverse in the position $(2, 3)$ is $a^2 / (1 - 2a^2) > 0$. Where does the proof of Lemma 4.2.1 use that the basis is obtuse?

3. Let $G = GL_3$ and $Q = P_0$. Compute $p_{P_0}(X)$ with the formula at the end of the proof of Theorem 4.2.15, for a vector $\mu$ of your choice in the cone $\Lambda$. Check the answer against Example 4.2.17. Then check that the formula gives the same polynomial for $X$ outside the closed chamber, where Proposition 4.2.14 does not apply.

4. Let $G = GL_3$ and $X$ in the closed positive chamber. Draw the support of $\Gamma_Q(\cdot, X)$ for the three standard parabolic subgroups $Q \ne G$ in the coordinates of Example 4.1.6. For $X$ not in the chamber, for example $X_1 > 0 > X_2$, compute $\Gamma_{P_0}(\cdot, X)$ and show that it takes both signs.

5. Let $G = PGL_2$. Write out part 1 of Lemma 4.6.2 for $G$. Show that it says
$$k^{T + X}(x) - k^T(x) = -\sum_{\delta \in B(F) \backslash G(F)} K_B(\delta x, \delta x) \big( \hat\tau(H(\delta x) - T - X) - \hat\tau(H(\delta x) - T) \big),$$
and that integrating it gives Example 4.6.4. Show that this is the same computation as the one that gives the term $T f_B(1)$ in Theorem 3.4.6 of Chapter 3.

6. Let $K' = m K m^{-1}$ with $m \in M_0(\mathbb{A})$. Show that $K'$ is admissible, that the map $H_0'$ defined with $K'$ satisfies $H_0'(x) = H_0(x m) - H_0(m)$, and that the point $T_0'$ of Lemma 4.6.8 for $K'$ is the projection of $T_0 - H_0(m)$ to $\mathfrak{a}_0^G$. Deduce that for $GL_n$ and every $m \in M_0(\mathbb{A})$, the point $T_0$ for $m K m^{-1}$ is the projection of $-H_0(m)$.

7. Let $G = GL_3$ and $T = (t_1, t_2, t_3)$ with $t_1 > t_2 > t_3$ and $t_1 + t_2 + t_3 = 0$. Compute the area of the hexagon with the vertices $(t_{\sigma(1)}, t_{\sigma(2)}, t_{\sigma(3)})$ directly, by cutting it into triangles. Express $\varpi_1(T)$ and $\varpi_2(T)$ in terms of the $t_i$, and check the formula of Example 4.7.9.

8. Let $M$ be a maximal Levi subgroup, $P \in \mathcal{P}(M)$ and $\bar P$ the opposite parabolic subgroup, and let $\varpi$ be the weight of $\hat\Delta_P$. Show that
$$v_M(x) = \frac{\varpi(H_{\bar P}(x) - H_P(x))}{|\varpi|}.$$
For $G = GL_3$ and $M = GL_2 \times GL_1$, compute $v_M(x)$ for $x = n(u)$ at the archimedean place, where $n(u)$ is the unipotent matrix with the single entry $u$ in the position $(2, 3)$.

9. Let $G = GL_2$ and $\gamma = n(1)$ the unipotent matrix with the entry $1$ above the diagonal. Show that the $G(F)$-conjugacy class $C$ of $\gamma$ meets $B(F)$ in the set of $n(u)$ with $u \ne 0$, and that $C \cap M_B(F)$ is empty. Deduce that the analogue of Lemma 4.4.3 for conjugacy classes in place of the classes $\mathfrak{o}$ is false. What is the class $\mathfrak{o}$ that contains $\gamma$?

10. Let $G = SL_2$ and $t \in F$ with $t^2 - 4$ not a square in $F$. Put $E = F(\sqrt{t^2 - 4})$. Show that the elements of $SL_2(F)$ with trace $t$ form one class $\mathfrak{o}$, and that its $SL_2(F)$-conjugacy classes are in bijection with $F^\times / N_{E/F} E^\times$. Show that each of these conjugacy classes contributes an orbital integral to $J_\mathfrak{o}(f)$, and that $\mathfrak{o}$ meets no proper parabolic subgroup.

11. Let $G = GL_3$. Compute the coefficients of the discrete part in Remark 4.5.12. Show that for $L = M_0$ the set $W(\mathfrak{a}_L)_{\mathrm{reg}}$ consists of the two cyclic permutations of order three, and that $|\det(s - 1)_{\mathfrak{a}_0^G}| = 3$ for both. Show that for $L = GL_2 \times GL_1$ the set $W(\mathfrak{a}_L)_{\mathrm{reg}}$ is empty. Compare with Example 4.5.11, which says that the residual spectrum of $GL_3$ consists of the characters $\mu \circ \det$.

12. Prove the fact used in the proof of Theorem 4.6.11: the points $j = (j_1, \ldots, j_d)$ of $\mathbb{Z}_{\ge 0}^d$ with $j_1 + \dots + j_d \le N$ are unisolvent for the polynomials of degree at most $N$ in $d$ variables. Use induction on $d$ and on $N$, and the factorization of a polynomial that vanishes on the hyperplane $j_d = 0$.

13. Let $c_P(\lambda) = e^{\lambda(Y_P)}$ for the positive orthogonal set of Example 4.7.9. Compute $c_{M_0}(\lambda)$ for $\lambda$ on a line $\lambda = z \mu$ with $\mu$ generic, and verify the limit as $z \to 0$ for $T = (1, 0, -1)$ by expanding the six exponentials to second order. Explain why the terms of order $z^{-2}$ and $z^{-1}$ cancel.

## Notes and history

The combinatorial lemma of Proposition 4.2.5 is due to Langlands, who used it in his work on Eisenstein series; see Langlands, *On the functional equations satisfied by Eisenstein series*, Lecture Notes in Mathematics 544 (1976), and the account in Arthur's notes, Section 8. The functions $\sigma_1^2$ and $\Gamma_Q$, and the proof that the integral of $\Gamma_Q$ is a polynomial, are due to Arthur. The facts about obtuse and acute bases in Lemmas 4.2.1 and 4.2.2 are standard in the theory of root systems; our proof of Theorem 4.2.15 through Laplace transforms is close to Arthur's argument with Fourier transforms.

The modified kernel, the partition of Proposition 4.3.7 and the coarse geometric expansion are from Arthur, *A trace formula for reductive groups I. Terms associated to classes in G(Q)*, Duke Mathematical Journal 45 (1978). That paper also computes the terms of the unramified classes, which include Theorem 4.7.17. The truncation operator and the coarse spectral expansion are from Arthur, *A trace formula for reductive groups II. Applications of a truncation operator*, Compositio Mathematica 40 (1980). The polynomial dependence on $T$, the point $T_0$ and the $(G, M)$-families are from Arthur, *The trace formula in invariant form*, Annals of Mathematics 114 (1981). The fine spectral expansion is in Arthur, *On a family of distributions obtained from Eisenstein series I and II*, American Journal of Mathematics 104 (1982), and the fine geometric expansion in Arthur, *On a family of distributions obtained from orbits*, Canadian Journal of Mathematics 38 (1986), with the local theory in Arthur, *The local behaviour of weighted orbital integrals*, Duke Mathematical Journal 56 (1988). The weight $v_M(x)$ as the volume of a convex hull first appeared in Arthur's work on the characters of discrete series, *The characters of discrete series as orbital integrals*, Inventiones Mathematicae 32 (1976).

Arthur's notes, *An introduction to the trace formula*, in Harmonic analysis, the trace formula, and Shimura varieties, Clay Mathematics Proceedings 4 (2005), give a full account of the material of this chapter, with proofs of the convergence theorems in outline. Labesse and Waldspurger, *La formule des traces tordue d'après le Friday Morning Seminar*, CRM Monograph Series 31 (2013), give complete proofs in the more general twisted setting, including the convergence theorems. Getz and Hahn, *An introduction to automorphic representations*, Graduate Texts in Mathematics 300, treat reduction theory and the theory of Eisenstein series. The spectral decomposition along cuspidal data is in Moeglin and Waldspurger, *Spectral decomposition and Eisenstein series*, Cambridge Tracts in Mathematics 113 (1995). The residual spectrum of $GL_n$ of Example 4.5.11 is in Moeglin and Waldspurger, *Le spectre résiduel de GL(n)*, Annales Scientifiques de l'École Normale Supérieure 22 (1989).

The absolute convergence of the fine spectral expansion was open for a long time. It was proved for $GL_n$ by Finis, Lapid and Müller, *On the spectral side of Arthur's trace formula: absolute convergence*, Annals of Mathematics 174 (2011). Our convergence statements in Sections 4.4 and 4.5 concern the coarse expansions, which Arthur proved in general.

The measures in this chapter are the Euclidean measures on the spaces $\mathfrak{a}_P^Q$ defined by a fixed $W_0$-invariant inner product. Arthur normalizes some of them with lattices of coroots or of characters. The two choices differ by constants that depend only on $G$ and $P$, and they change the polynomials $p_Q$ and the weights $v_M$ by these constants. The formulas of this chapter are correct with our normalization.

The Lean project has no parabolic subgroups of a general reductive group, no spaces $\mathfrak{a}_P$, no truncation, no Eisenstein series for groups of higher rank and no $(G, M)$-families. Every theorem, proposition, lemma and corollary of this chapter carries the line "Lean: not stated yet". The combinatorics of Section 4.2 is elementary linear algebra and could be formalized first: Lemmas 4.2.1 and 4.2.2, Proposition 4.2.5 and Theorem 4.2.15 need only finite dimensional real inner product spaces.
