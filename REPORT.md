# Technical Report: FORM-20857 (Part 2) — Question 9 (`q:idfree`), Dimension 3

## 1. Problem Selection & Literature Audit (Through December 2026)

Target survey: I. Kaygorodov, C. Martín González, A. Viruel, *"Evolution algebras: a survey of results and a list of open problems"*, `arXiv:2610.22248`.

### Excluded / Previously Resolved Problems Audited
- Conjecture 3 (`c:maxperfect`) & Conjecture 4 (`c:maxsimple`): Resolved in Part 1.
- Conjecture 5 (`c:so`), Conjecture 8 (`c:porc`), Question 10 (`q:idempnp`), Question 31 (`q:realization`), and the two yes/no subquestions in `sec:questions`: Excluded (existing solutions/PRs).
- Conjecture 7 (`c:hasse`), Conjecture 9 (`c:nilindex`), Question 26 (`q:rw`): Confirmed via literature search to have existing resolutions on Zenodo through December 2026.

### Selected Open Problem
**Question 9 (`q:idfree`)**:
> "Classify the idempotent-free non-solvable evolution algebras of dimension $3$ and $4$ over $\mathbb{C}$. In dimension $3$, is $A^{(\infty)}$ always isomorphic to the algebra $`W_0`$ of Section 2.1, and do these algebras form a two-parameter family?"

Literature audit through December 2026 confirmed that no classification of 3-dimensional (or 4-dimensional) idempotent-free non-solvable evolution algebras over $\mathbb{C}$ exists in the literature; only Hu–Wen's single 3-dimensional example $`E_2`$ and a 1-parameter family were previously known.

**Outcome**: `SOLVED_PART` — Complete resolution and first-principles Lean 4 formalization of the **entire 3-dimensional part** of Question 9 over any algebraically closed field $K$ of characteristic $\neq 2$ (including $\mathbb{C}$). Dimension 4 remains explicitly open.

---

## 2. Mathematical Proof Architecture

### Step 1: Invertible 3D Evolution Algebras Always Have Non-Zero Idempotents
(`exists_nonzero_idemp_of_det_ne_zero`)

For a 3-dimensional evolution algebra $A$ over an algebraically closed field $K$ ($\operatorname{char} K \neq 2$) with $\det(A) \neq 0$, an element $`x = (x_0, x_1, x_2)`$ is an idempotent iff $`A (x_0^2, x_1^2, x_2^2)^T = (x_0, x_1, x_2)^T`$, equivalently $`M (x_0, x_1, x_2)^T = (x_0^2, x_1^2, x_2^2)^T`$ where $M = A^{-1}$.

Instead of invoking Bézout's theorem, we give a completely elementary first-principles proof using Sylvester resultants:
1. If any diagonal-off-diagonal structure allows a 2D reduction ($`m_{02} = 0`$, etc.), we reduce to the 2D quadratic system (`exists_nonzero_sol_2d`) solved by a single resultant cubic/quartic.
2. In the generic case $`m_{02} \neq 0`$ (`exists_nonzero_sol_3d_of_m02_ne_zero`), eliminating $`x_2`$ from the first equation gives two polynomials $`P(x_0, x_1)`$ and $`Q(x_0, x_1)`$ of degree $\le 4$ in $`x_1`$; after factoring out the trivial root $`x_0 = x_1 = 0`$, their Sylvester resultant in $`x_1`$ is a homogeneous/univariate polynomial of degree $\le 7$ whose root over $K$ lifts to a non-zero solution $`(x_0, x_1, x_2) \neq 0`$ via `quad_common_root_of_res_zero`.

### Step 2: Structural Reduction to $`A^2 \cong W_0`$
(`q9_dim3_A2_iso_W0`, `derived_eq_A2_of_A2IsoW0`, `idempotentFree_of_A2IsoW0`, `not_solvable_of_A2IsoW0`)

If $A$ is 3-dimensional, idempotent-free, and non-solvable:
- By Step 1, $\det(A) = 0$, so $\dim A^2 \le 2$.
- If $\dim A^2 \le 1$, then $A^2$ is spanned by a single vector $u$; either $u^2 = 0$ (so $A^{(2)} = 0$, solvable) or $u^2 = \lambda u$ ($\lambda \neq 0$, giving the non-zero idempotent $\lambda^{-1} u$). Contradiction.
- Hence $\dim A^2 = 2$, and $A^2$ is a 2-dimensional commutative non-solvable idempotent-free algebra over $K$.
- Every 2-dimensional commutative algebra over an algebraically closed field $K$ ($\operatorname{char} K \neq 2$) with no non-zero idempotent and non-solvable derived series has a unique nilpotent line $K v$ ($v^2 = 0$) and a complementary vector $w$ with $vw = \tfrac{1}{2} v$ and $w^2 = v + w$, i.e., $`A^2 \cong W_0`$.
- Conversely, $`A^2 \cong W_0`$ implies $A^{(k)} = A^2$ for all $k \ge 1$ (so $A$ is non-solvable and $`A^{(\infty)} \cong W_0`$) and $A$ is idempotent-free (since any idempotent lies in $`A^2 \cong W_0`$, which has no non-zero idempotents).

### Step 3: Exhaustive Classification in Dimension 3
(`q9_dim3_classification_exhaustive`)

Given $`A^2 = \operatorname{span}\{v, w\} \cong W_0`$ in the natural basis $`e_0, e_1, e_2`$ of $A$:
- Because $v^2 = 0$ and $vw = \tfrac{1}{2} v$, the vector $v$ cannot have two zero coordinates (otherwise $A^2$ would have rank $\le 1$ or a non-zero idempotent). Up to permuting and rescaling the natural basis (diagonal scalings and $`S_3`$ permutations are evolution algebra isomorphisms), there are exactly two cases for the support of $v$:
  - **Case 1 (Generic, full support)**: $v = (1, 1, 1)$ and $`w = (z_0, z_1, z_2)`$. Pairwise linear independence of $`(1, z_i)`$ forces $`z_0, z_1, z_2`$ to be pairwise distinct (`pair_det_ne_zero_of_W0`). Expanding $`e_j^2 = a_j v + b_j w`$ into the $`W_0`$ table yields two $3 \times 3$ Vandermonde systems for $`(a_0, a_1, a_2)`$ and $`(b_0, b_1, b_2)`$, whose unique solution (`vandermonde3_unique`) is `algFamily z0 z1 z2`.
  - **Case 2 (Degenerate, 2-element support)**: $v = (1, 1, 0)$ and $`w = (z_0, z_1, 1)`$ with $`z_0 \neq z_1`$. The $`W_0`$ table forces $`b_0 = b_1 = 0`$, $`b_2 = 1`$, $`a_0 = -a_1 = \frac{1}{2(z_0 - z_1)}`$, and $`a_2 = 1 - \frac{z_0 + z_1}{2}`$. Crucially, this entire 2-parameter family of matrices collapses to a **single** isomorphism class `algExceptional` via the explicit orthogonal-type basis change
    $$Q = \begin{pmatrix} p & m & 0 \\ m & p & 0 \\ 0 & 0 & 1 \end{pmatrix}, \qquad p = \frac{1 + d}{2}, \quad m = \frac{1 - d}{2}, \quad d = \frac{z_0 - z_1}{2} \neq 0.$$
  - Moreover, `algExceptional` is explicitly isomorphic to Hu–Wen's algebra $`E_2`$ (`algHuWen`: $`e_0^2 = -e_0 - e_2`$, $`e_1^2 = -2 e_0 + 2 e_1`$, $`e_2^2 = e_0 + e_2`$) via the monomial matrix $P$ sending $`(e_0, e_1, e_2) \mapsto (-\tfrac{1}{4} e_0, -\tfrac{1}{4} e_2, \tfrac{1}{2} e_1)`$ (`algExceptional_iso_HuWen`).

### Step 4: Disjointness, Automorphisms of $`W_0`$, and Exact Moduli Space
(`aut_W0_form`, `algFamily_not_iso_exceptional`, `algFamily_iso_iff`, `algFamily_depressed_moduli`)

1. **Automorphisms of $`W_0`$** (`aut_W0_form`): Any isomorphism $P : A \to B$ between algebras with $`W_0`$ squares acts on canonical $`W_0`$ bases as $P v = v'$ and $P w = \tau v' + w'$ for a unique $\tau \in K$.
2. **Disjointness** (`algFamily_not_iso_exceptional`): In `algExceptional`, $`e_0 \cdot y \in K v`$ for all $y \in A$, whereas in `algFamily z0 z1 z2` every $u \neq 0$ has $`u \cdot e_i \notin K v'`$ for some $i$ (since $`b_0, b_1, b_2 \neq 0`$). Since $P(K v) = K v'$, no isomorphism can exist between `algFamily z0 z1 z2` and `algExceptional`.
3. **Exact Isomorphism Criterion** (`algFamily_iso_iff`):
   - **Sufficiency**: Shifting $`(z_0, z_1, z_2) \mapsto (z_0 + \tau, z_1 + \tau, z_2 + \tau)`$ leaves the structure matrix literally unchanged (`algFamily_translate`), and permuting $`(z_0, z_1, z_2)`$ conjugates the structure matrix by the corresponding permutation matrix (`algFamily_swap12`, `algFamily_swap02`).
   - **Necessity**: Testing the bilinear homomorphism identity $P(x \cdot y) = (Px) \cdot (Py)$ on $`x = Q e_j`$, $`y = e_i`$ yields
     $$P_{ji} a'_j = Q_{ij} (a_i + \tau b_i), \qquad P_{ji} b'_j = Q_{ij} b_i.$$
     Hence $`P_{ji} \neq 0 \implies \frac{a'_j}{b'_j} = \frac{a_i}{b_i} + \tau`$. Because the three ratios $`\lambda'_j = \frac{a'_j}{b'_j} = -\frac{z'_r + z'_s - 2}{2}`$ are pairwise distinct, each column of $P$ has at most one non-zero entry; since $P$ is invertible, $P$ is a monomial matrix, and $P(1,1,1)^T = (1,1,1)^T$ forces $P$ to be an exact permutation matrix, giving $`(z_0 - \tau, z_1 - \tau, z_2 - \tau) \sim_{S_3} (z_0', z_1', z_2')`$.
4. **Two-Parameter Depressed-Cubic Moduli** (`algFamily_depressed_moduli`): When $\operatorname{char} K \neq 3$, setting $`\tau = -\frac{z_0 + z_1 + z_2}{3}`$ normalizes $`u_0 + u_1 + u_2 = 0`$, and two depressed triples yield isomorphic algebras iff they have the same elementary symmetric invariants $`(p, q) = (u_0 u_1 + u_0 u_2 + u_1 u_2,\; u_0 u_1 u_2)`$.

---

## 3. Lean 4 Formalization Audit

- **Toolchain**: `leanprover/lean4:v4.36.0`
- **File**: `Solution.lean` (4,580 lines, standalone `Init`-only, zero external imports, zero warnings, zero errors)
- **Dependency Audit** (`#print axioms`):

| Theorem | Dependencies |
| :--- | :--- |
| `EvolutionQ9Dim3.exists_nonzero_idemp_of_det_ne_zero` | `[propext, Classical.choice, Quot.sound]` |
| `EvolutionQ9Dim3.q9_dim3_A2_iso_W0` | `[propext, Classical.choice, Quot.sound]` |
| `EvolutionQ9Dim3.derived_eq_A2_of_A2IsoW0` | `[propext]` |
| `EvolutionQ9Dim3.q9_dim3_classification_exhaustive` | `[propext, Classical.choice, Quot.sound]` |
| `EvolutionQ9Dim3.algExceptional_iso_HuWen` | `[propext, Classical.choice, Quot.sound]` |
| `EvolutionQ9Dim3.algFamily_not_iso_exceptional` | `[propext, Classical.choice, Quot.sound]` |
| `EvolutionQ9Dim3.algFamily_iso_iff` | `[propext, Classical.choice, Quot.sound]` |
| `EvolutionQ9Dim3.algFamily_depressed_moduli` | `[propext, Classical.choice, Quot.sound]` |

All 8 main theorems depend solely on Lean's standard logical foundations.
