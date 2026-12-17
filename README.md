# FORM-20857 (Part 2): Complete Resolution of the 3-Dimensional Case of Question 9 (`q:idfree`)

[![Verify Lean 4](https://github.com/sntntHb/evolution-algebras-q9-dim3-lean4/actions/workflows/verify.yml/badge.svg)](https://github.com/sntntHb/evolution-algebras-q9-dim3-lean4/actions/workflows/verify.yml) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25311574.svg)](https://doi.org/10.5281/zenodo.25311574)

[![Lean 4](https://img.shields.io/badge/Lean%204-v4.36.0%20%28Init--only%29-blue)](https://lean-lang.org/)
[![Axioms](https://img.shields.io/badge/Custom%20Axioms-0-brightgreen)](#verification)
[![Unsolved Science PR](https://img.shields.io/badge/unsolved--science-PR%20%234970-purple)](https://github.com/Okidoki9903/unsolved-science/pull/4970)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## Target Problem

- **Source paper**: I. Kaygorodov, C. Martín González, A. Viruel, *"Evolution algebras: a survey of results and a list of open problems"*, `arXiv:2610.22248` (`https://doi.org/10.48550/arxiv.2610.22248`).
- **Question 9 (`q:idfree`)**:
  > "Classify the idempotent-free non-solvable evolution algebras of dimension $3$ and $4$ over $\mathbb{C}$. In dimension $3$, is $A^{(\infty)}$ always isomorphic to the algebra $`W_0`$ of Section 2.1, and do these algebras form a two-parameter family?"

## Status: `SOLVED_PART` (3-Dimensional Case Completely Resolved; Dimension 4 Remains Open)

We completely resolve the **entire 3-dimensional part** of Question 9 over any algebraically closed field $K$ of characteristic $\neq 2$ (in particular $K = \mathbb{C}$), and formalize every step from first principles in standalone pure Lean 4 (`v4.36.0`, `Init`-only, zero external imports).

### Summary of Main Results (Dimension 3)

Let $A$ be a 3-dimensional evolution algebra over an algebraically closed field $K$ with $\operatorname{char} K \neq 2$.

1. **Yes to $`A^{(\infty)} \cong W_0`$** (`q9_dim3_A2_iso_W0`, `derived_eq_A2_of_A2IsoW0`, `idempotentFree_of_A2IsoW0`, `not_solvable_of_A2IsoW0`):
   $A$ is idempotent-free and non-solvable if and only if $\dim A^2 = 2$ and $`A^2 \cong W_0`$, where $`W_0 = \operatorname{span}\{v, w\}`$ has multiplication table
   $$v^2 = 0, \qquad vw = wv = \tfrac{1}{2} v, \qquad w^2 = v + w.$$
   In particular, $`A^{(k)} = A^2 \cong W_0`$ for all $k \ge 1$, so $`A^{(\infty)} \cong W_0`$.
   The key non-trivial prerequisite — that every 3-dimensional evolution algebra with $\det(A) \neq 0$ has a non-zero idempotent (`exists_nonzero_idemp_of_det_ne_zero`) — is proved 100% from first principles via a degree-7 Sylvester resultant elimination (without invoking Bézout's theorem).

2. **Complete Classification in Dimension 3: A Two-Parameter Family Plus One Isolated Exceptional Algebra** (`q9_dim3_classification_exhaustive`, `algFamily_not_iso_exceptional`, `algExceptional_iso_HuWen`):
   Up to algebra isomorphism, the idempotent-free non-solvable 3-dimensional evolution algebras over $K$ partition into **two disjoint pieces**:
   - **Generic two-parameter family** `algFamily z0 z1 z2` for pairwise distinct $`z_0, z_1, z_2 \in K`$, with natural basis $`e_0, e_1, e_2`$ and structure matrix entries
     $$e_j^2 = a_j (e_0 + e_1 + e_2) + b_j (z_0 e_0 + z_1 e_1 + z_2 e_2),$$
     where for $\{j, r, s\} = \{0, 1, 2\}$,
     $$b_j = \frac{1}{(z_j - z_r)(z_j - z_s)}, \qquad a_j = -\frac{z_r + z_s - 2}{2 (z_j - z_r)(z_j - z_s)}.$$
   - **One isolated exceptional isomorphism class** `algExceptional`, with natural basis $`e_0, e_1, e_2`$ and multiplication
     $$e_0^2 = \tfrac{1}{4}(e_0 + e_1), \qquad e_1^2 = -\tfrac{1}{4}(e_0 + e_1), \qquad e_2^2 = 2 e_0 + e_2,$$
     which is explicitly isomorphic to Hu–Wen's algebra $`E_2`$ (`algHuWen`: $`e_0^2 = -e_0 - e_2`$, $`e_1^2 = -2 e_0 + 2 e_1`$, $`e_2^2 = e_0 + e_2`$) and is **not** isomorphic to any member of `algFamily`.

3. **Exact Isomorphism Criterion and Two-Parameter Moduli Space** (`algFamily_iso_iff`, `algFamily_depressed_moduli`):
   - `algFamily z0 z1 z2 ≅ algFamily z0' z1' z2'` if and only if there exists $\tau \in K$ such that $`(z_0 + \tau, z_1 + \tau, z_2 + \tau)`$ is a permutation of $`(z_0', z_1', z_2')`$.
   - When $\operatorname{char} K \neq 3$ (e.g. $K = \mathbb{C}$), every isomorphism class in the generic family has a unique depressed-cubic normal form $`u_0 + u_1 + u_2 = 0`$, and the isomorphism classes are in exact bijection with pairs $(p, q) \in K^2$ satisfying $4 p^3 + 27 q^2 \neq 0$ via $`p = u_0 u_1 + u_0 u_2 + u_1 u_2`$ and $`q = u_0 u_1 u_2`$.

   Thus the answer to *"do these algebras form a two-parameter family?"* is **nearly yes, with a sharp correction**: they form a genuine two-parameter family parametrized by $\{(p, q) \in \mathbb{C}^2 : 4p^3 + 27q^2 \neq 0\}$, **plus exactly one isolated exceptional algebra** ($`E_2`$).

4. **Remaining Open Part**: The 4-dimensional classification in Question 9 remains open.

## Files

- `lean-toolchain`: Pins Lean `v4.36.0` (`leanprover/lean4:v4.36.0`).
- `Solution.lean`: Standalone pure Lean 4 (`Init`-only, zero external imports, 4,580 lines) formalizing all theorems above from first principles.
- `verify_all.py`: Portable Python 3 stdlib-only verification script checking exact rational-arithmetic identities, file hygiene, Lean compilation, and standard-only dependency footprints.
- `REPORT.md`: Detailed technical report including literature audit, proof architecture, and theorem inventory.

## Verification

Run the standalone verifier:

```bash
python verify_all.py
```

Or compile `Solution.lean` directly with Lean `v4.36.0`:

```bash
lean Solution.lean
```
