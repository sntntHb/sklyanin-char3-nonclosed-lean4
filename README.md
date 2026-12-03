# Three-Generator Sklyanin Algebras: Complete Classification in Characteristic 3 & Non-Closed Fields (`ORB-PHYS-69` / `ARXC-30110`)

[![Verify Lean 4](https://github.com/sntntHb/sklyanin-char3-nonclosed-lean4/actions/workflows/verify.yml/badge.svg)](https://github.com/sntntHb/sklyanin-char3-nonclosed-lean4/actions/workflows/verify.yml)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24697859.svg)](https://doi.org/10.5281/zenodo.24697859)

- **Zenodo Archive (v1.0.0):** [https://doi.org/10.5281/zenodo.24697859](https://doi.org/10.5281/zenodo.24697859) ([Record 24697859](https://zenodo.org/records/24697859))
- **Concept DOI (all versions):** [https://doi.org/10.5281/zenodo.24697858](https://doi.org/10.5281/zenodo.24697858)

A **self-contained pure Lean 4 (`v4.36.0`) core formalization** settling **ORB-PHYS-69** from **OpenProblemBench** (`ARXC-30110`, `arXiv:2610.11118v1`): complete explicit parameter-space classification of graded isomorphisms of three-generator Sklyanin algebras $`Q_{p,q,r}(K) = K\langle x,y,z\rangle/(r x^2 + p y z + q z y, \dots)`$ in both open regimes left by Iyudu and Shkarin (`arXiv:2108.06290`):

1. **Regime I:** $`\mathrm{char}\,K = 3`$
2. **Regime II:** $`\mathrm{char}\,K \neq 3`$ and $`K`$ contains no nontrivial cube root of unity (`NoCubeRoot1 K`, e.g. $`\mathbb{Q}`$, $`\mathbb{R}`$, $`\mathbb{F}_p`$ with $`p \equiv 2 \pmod{3}`$), including Galois descent / $`K`$-forms over $`K(\theta)/K`$.

---

## Main Theorems Verified in Lean 4

In [`SklyaninClassification.lean`](SklyaninClassification.lean) (6,392 lines, 823 audited declarations, zero external imports, zero `sorry`, standard axioms `[propext, Classical.choice, Quot.sound]` only):

- **Degenerate Locus & Extension Obstructions:** Pairwise $`K`$-separation of $`(0:0:1)`$, $`(1:0:0)`$, $`(1:1:1)`$, and $`(1:1:-2)`$ (`not_gradedIso_001_100`, `not_gradedIso_001_111`, `not_gradedIso_100_111`, `not_gradedIso_110_11m2`, `char3_intermediate_110_not_111`), contrasted with explicit $`K(\theta)`$-isomorphisms (`gradedIso_001_111_over_KTheta`, `gradedIso_110_11m2_over_KTheta`).
- **Regime I ($`\mathrm{char}\,K = 3`$):**
  - Complete separation of Main Stratum (`0` 1-dim reps), Stratum B (`1` rep), and Stratum A (`3` reps): `oneDimRep_main_none`, `not_gradedIso_r0_main_char3`, `not_gradedIso_sum0_main_char3`, `not_gradedIso_r0_sum0_char3`.
  - **Stratum A ($`r = 0`$):** $`Q_{1,q,0}(K) \cong Q_{1,q',0}(K) \iff q' = q \lor q q' = 1`$ (`quantumPoly_iso_iff`).
  - **Stratum B ($`p+q+r = 0, r \neq 0`$):** $`Q_{1,q,-1-q}(K) \cong Q_{1,q',-1-q'}(K) \iff q' = q \lor q q' = 1`$ (`char3_sum0_iso_iff`).
  - **Main Stratum:** $`Q_{a,b,1}(K) \cong Q_{a',b',1}(K) \iff (a'=a \land b'=b) \lor (a'=b \land b'=a)`$ (`char3_M1_iso_iff`).
- **Regime II ($`\mathrm{char}\,K \neq 3`$, `NoCubeRoot1 K`):**
  - **Rational Hesse Group Collapse (`hessian_rational_is_S3`):** The 216-element Hessian group over $`K(\theta)`$ collapses over $`K`$ to scalar multiples of $`S_3`$.
  - **Main Stratum Classification (`M1_rational_iso_iff`):** $`Q_{a,b,1}(K) \cong_K Q_{a',b',1}(K) \iff (a'=a \land b'=b) \lor (a'=b \land b'=a)`$.
  - **Nontrivial $`K`$-Forms (`gradedIso_diag_M1_over_KTheta`, `M1_diag_KForm`):** For $`a' = (1-a)/(2a+1)`$ with $`2a^2 + 2a - 1 \neq 0`$, $`Q_{a,a,1}`$ and $`Q_{a',a',1}`$ are isomorphic over $`K(\theta)`$ yet **non-isomorphic over $`K`$**.

---

## Repository Contents

- [`SklyaninClassification.lean`](SklyaninClassification.lean) — Pure Lean 4 (`v4.36.0`) formalization.
- [`verify_all_checks.py`](verify_all_checks.py) — Pure-stdlib Python checks across $`\mathbb{F}_3, \mathbb{F}_5, \mathbb{F}_9, \mathbb{F}_{11}, \mathbb{F}_{121}`$ and symbolic rings.
- [`paper/sklyanin_classification.tex`](paper/sklyanin_classification.tex) — Standalone LaTeX manuscript.
- [`lean-toolchain`](lean-toolchain), [`CITATION.cff`](CITATION.cff), [`.zenodo.json`](.zenodo.json), [`LICENSE`](LICENSE).

## Verification

```bash
lean SklyaninClassification.lean
python verify_all_checks.py
```

## License

MIT License — see [`LICENSE`](LICENSE).
