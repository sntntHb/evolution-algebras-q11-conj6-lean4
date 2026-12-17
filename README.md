# FORM-20857 (Part 3): Resolution of Question 11 (Dependence on $n$) and Conjecture 6 in Dimension 3

[![Verify Lean 4](https://github.com/sntntHb/evolution-algebras-q11-conj6-lean4/actions/workflows/verify.yml/badge.svg)](https://github.com/sntntHb/evolution-algebras-q11-conj6-lean4/actions/workflows/verify.yml) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25311550.svg)](https://doi.org/10.5281/zenodo.25311550)

[![Lean 4](https://img.shields.io/badge/Lean%204-v4.36.0%20%28Init--only%29-blue)](https://lean-lang.org/)
[![Axioms](https://img.shields.io/badge/Custom%20Axioms-0-brightgreen)](#verification)
[![unsolved-science PR](https://img.shields.io/badge/unsolved--science-PR%20%234978-purple)](https://github.com/Okidoki9903/unsolved-science/pull/4978)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

**Source**: I. Kaygorodov, C. Martín González, and A. Viruel, *Evolution algebras: a survey of results and a list of open problems*, `arXiv:2610.22248` (October 2026).

**Status**: `SOLVED_PART`
- **Question 11 (`q:fields`), second subquestion** ("Does the class of fields $`\mathcal{F}_n`$ over which every perfect $n$-dimensional evolution algebra has a non-zero idempotent depend on $n$?"): **Completely resolved (YES)** unconditionally in characteristic $0$ via an explicit field $`K_7 = \bigcup_{k \ge 0} \mathbb{C}((t^{1/6^k})) \in \mathcal{F}_2 \setminus \mathcal{F}_3`$, 100% formalized from first principles in standalone Lean 4.
- **Conjecture 6 (`c:uniqueidemp`) in dimension $n = 3$**: **Completely resolved** over $`\mathbb{C}`$ (and any field of characteristic $`\neq 2, 3`$ containing $`\omega`$ with $`\omega^2 + \omega + 1 = 0`$ and closed under square roots): for every $`m \in \{2, 3, 4, 5, 6, 7, 8\}`$, an explicit 3D perfect evolution algebra with exact idempotent count $m$ is constructed and verified in standalone Lean 4.
- **Remaining open parts**: Full field-theoretic characterization of $`\mathcal{F}_n`$ for $`n \ge 3`$ (first subquestion of Question 11) and Conjecture 6 for $`n \ge 4`$.

## Files

| File | Description |
| :--- | :--- |
| `Solution.lean` | Standalone pure Lean 4 (`v4.36.0`, `Init`-only, 6,869 lines) formalization constructing $`\mathbb{Q}`$, $`\mathbb{R}`$, $`\mathbb{C}`$, formal Laurent series, $`K_7 = \operatorname{Puiseux6}(\mathbb{C})`$, and proving all 10 main theorems with only standard axioms `[propext, Classical.choice, Quot.sound]`. |
| `lean-toolchain` | Pins `leanprover/lean4:v4.36.0`. |
| `verify_all.py` | Portable Python 3 stdlib-only verification script independently checking the $`\mathbb{Z}_3`$-circulant algebra $`A_3(t)`$, degree-7 elimination, valuation obstruction, all 7 algebras for Conjecture 6 ($n = 3$), the 3D Sylvester resultant identity, and the algebraic trisection cube-root identity. |
| `REPORT.md` | Full mathematical proof writeup, theorem inventory, axiom audit, and literature audit. |

## Verification

```bash
# Lean 4 verification (requires leanprover/lean4:v4.36.0)
lean Solution.lean

# Independent Python 3 verification (stdlib-only, zero external dependencies)
python3 verify_all.py
```

Both commands exit with code `0` and zero warnings.
