# Machine-verified Kerr geometry: hidden symmetries, curvature invariants and geodesics

**Author:** David S. Edgeley, Independent Researcher

## Summary

The paper reports four machine-checked results about the Kerr and Kerr–Newman metrics, proved in Lean 4 on
top of Mathlib in the library `PseudoRiemannian`. (1) Hidden symmetries: Carter's tensor is a Killing
tensor of Kerr, so Carter's constant, energy and angular momentum are conserved along geodesics. The
separation identities, the closed conformal Killing–Yano and Killing–Yano tower, and the Kerr–Newman
analogues, including the charged-particle constant, are proved as well. (2) Petrov type D: the Weyl tensor of
Kerr is type D, with Ψ₂ in closed form, and the invariants I and J are independent of the null tetrad up to
conjugation. (3) Curvature-gradient invariants: the Gram matrix of ∇K and ∇P is given in closed form and
detects the horizon and the ergosurface. (4) The ring: the equatorial principal null geodesic reaches Σ = 0
at finite affine parameter, the curvature-operator traces blow up there, and no C² extension exists along it.
The curvature itself is derived in the library from the metric, not assumed. The paper lists the
definitions that must be trusted (Appendix B) and makes no priority claims.

## Version 2 (2026-12-12)

Prior-art wording only; no theorem, proof or Lean statement changed. Version 1 is
[doi:10.5281/zenodo.25122912](https://doi.org/10.5281/zenodo.25122912). Changes:

- The abstract no longer says that no Petrov-type formalisation was found. A November 2026 preprint
  (Washburn, doi:10.5281/zenodo.24509808) reports Lean proofs of the Kerr and Kerr–Newman Weyl scalars
  in one null tetrad and of a principal null ray reaching the ring. Its Lean sources are not public,
  and the paper cites it as reported and not inspected.
- Lake (2003) is credited first for the point that the ring is not a directional singularity.
- Mateos Trujillo–Socolovsky (2024) is cited for the principal equatorial null geodesics.
- LightLike's Kruskal inextendibility is added to the related work and Table 1.
- The Introduction now names these formal precedents in place of the note that a search had not been done.

## Files in this record

| File | Content |
|---|---|
| `src/paper_B.pdf` | The paper. |
| `src/paper_B.tex`, `src/references.bib` | LaTeX source and bibliography (class `revtex4-2`). Compile with `pdflatex paper_B; bibtex paper_B; pdflatex paper_B; pdflatex paper_B`. |
| `src/trusted_definitions.md` | Verbatim Lean source of every definition that the theorems depend on (Appendix B of the paper), with file and line. |

The software record that holds the Lean library and the SymPy scripts is the companion record
[doi:10.5281/zenodo.25122818](https://doi.org/10.5281/zenodo.25122818) (GitHub `drdedge/pseudo-riemannian-lean`, release `v0.5.0-research.8c1eb6b`). All Lean file paths and script paths below are relative to the
root of that archive. Where a Lean file is written as `Solutions/X.lean`
the full path is `PseudoRiemannian/Solutions/X.lean`.

## Evidence levels

- **L**: Lean, kernel-checked.
- **S**: exact SymPy check, independent of the Lean proof.
- **N**: numerical. None is used in this paper.
- **P**: argument on paper only, at the location given.
- **C**: taken from the literature, as cited in the paper.

Script names used in the table: `B02` = `research/programmes/B/verification/B02_carter_canonical.py`;
`B04` = `research/programmes/B/verification/B04_kerr_separation.py`;
`Cg` = `research/programmes/C/verification/C_lean_forms_check.py`;
`Dg` = `research/programmes/D/verification/D_kerr_geodesics_check.py`;
`Dc` = `research/programmes/D/verification/D_cubic_invariant_check.py`;
`G` = `research/verification/G_np_conventions_check.py`;
`Z` = `research/verification/Z_zeta_calculus_check.py`.

## Claim → evidence table

Theorem numbers are those of the paper (one counter for definitions, theorems and corollaries). The same
declarations appear in Appendix A of the paper.

### 2. Setting

| # | Claim | Level | Lean declaration(s) and file | SymPy script |
|---|---|---|---|---|
| 1 | `kerrMetric` is Ricci-flat on `kerrDomain` | L | `kerr_ricci_zero` in `PseudoRiemannian/Solutions/Kerr.lean` | none |
| 2 | K = 48(I² − J²), P = −96 I J | L | `kerr_kretschmann_eq_curv`, `kerr_pontryagin` in `PseudoRiemannian/Solutions/KerrInvariants.lean` | `Cg` (starts from these forms) |
| 3 | `kerrMetric` is the Boyer–Lindquist line element | L | `kerrMetric_eq_boyerLindquist` in `PseudoRiemannian/Solutions/KerrSpecification.lean` | none |
| 4 | Kerr–Newman solves Einstein–Maxwell; Q = 0 gives Kerr | L | `kn_isEinsteinMaxwell` in `PseudoRiemannian/Solutions/KerrNewmanMaxwell.lean`; `knMetric_charge_zero` in `PseudoRiemannian/Solutions/KerrNewmanMetric.lean` | none |

### 3. Hidden symmetries and Carter's constant

| # | Claim | Level | Lean declaration(s) and file | SymPy script |
|---|---|---|---|---|
| 5 | Thm 2: d/ds K(γ′,γ′) is a cubic form in ∇K; a Killing tensor gives a constant on convex parameter sets | L | `MetricField.hasDerivAt_killingTensorInner_eq_cubic`, `MetricField.killingTensorInner_const` in `PseudoRiemannian/Symmetry/KillingTensor.lean` | none |
| 6 | The square of a Killing–Yano form is a Killing tensor; a closed CKY form gives a Killing tensor; symmetrised products of Killing vectors are Killing tensors | L | `IsKillingYanoAt.isKillingTensorAt_kySquare`, `IsClosedCKYAt.isKillingTensorAt_cckyKillingTensor`, `IsKillingAt.isKillingTensorAt_symmProd` in `PseudoRiemannian/Symmetry/KillingYanoTheorems.lean` | none |
| 7 | ∇ of a (0,2) tensor without the inverse metric | L | `MetricField.covDerivTensor02_eq_lower` in `PseudoRiemannian/Symmetry/LowerCovDeriv.lean` | none |
| 8 | Thm 3: Carter's tensor is a Killing tensor of `kerrMetric M a` for all M, a; Carter's constant, E and L are conserved | L | `kerr_isKillingTensorAt_carter`, `kerr_carterConstant_const`, `kerr_energy_const`, `kerr_angularMomentum_const` in `PseudoRiemannian/Solutions/CarterMetricKerr.lean` | `B04` |
| 9 | Thm 4: momentum form of 𝒦, radial and polar separation, 𝒦 ≥ 0, the Jacobian | L | `kerrCarterTensor_quadratic_eq` in `PseudoRiemannian/Solutions/CarterMetricKerr.lean`; `kerr_radial_separation`, `kerr_polar_separation`, `kerr_t_separation`, `kerr_phi_separation`, `kerrCarterQuad_nonneg`, `kerrIntegralJacobian_det` in `PseudoRiemannian/Solutions/CarterMetricKerrSeparation.lean` | `B04` |
| 10 | Photon radial potential; Bardeen double roots | L | `kerr_photon_radial_potential`, `bardeen_critical` in `PseudoRiemannian/Solutions/CarterMetricKerrSeparation.lean` | `B04` |
| 11 | Radial and polar equations along geodesics | L | `kerr_radial_equation`, `kerr_polar_equation` in `PseudoRiemannian/Solutions/CarterMetricKerrRadial.lean` | `B04` |
| 12 | Non-vacuity witness: a C² geodesic exists on which the constant is evaluated | L | `kerrEquatorialPN_contDiffAt`, `kerr_carterConstant_equatorialPN` in `PseudoRiemannian/Solutions/CarterMetricKerrWitness.lean` | none |
| 13 | 𝒦 = 0 along the witness | P (hand computation, Sec. 3.2) | none | none |
| 14 | Thm 5: on the canonical Carter chart, h is a closed CKY 2-form, f is Killing–Yano, K = f g⁻¹ fᵀ = h g⁻¹ hᵀ − (y² − r²) g, and det(g⁻¹h) is given | L | `carterMetric_isClosedCKYAt_principal`, `carterMetric_isKillingYanoAt`, `carterKilling_eq_kySquare`, `carterMetric_isKillingTensorAt`, `carterKilling_eq_kySquare_principal`, `carterMetric_principal_det` in `PseudoRiemannian/Solutions/CarterMetricHiddenSymmetry.lean` | `B02` |
| 15 | f = ⋆h; cross-check of the canonical identities | S | none | `B02` |
| 16 | Cross-check of the Kerr separation identities | S | none | `B04` |
| 17 | Thm 6: pullback covariance of ∇ and of the Killing, Killing–Yano and closed CKY conditions | L | `MetricField.covDerivTensor02_pullback`, `MetricField.IsKillingTensorAt.pullback`, `MetricField.IsKillingYanoAt.pullback`, `MetricField.IsClosedCKYAt.pullback` in `PseudoRiemannian/Symmetry/Pullback.lean`; `MetricField.kySquare_pullback` in `PseudoRiemannian/Solutions/CarterMetricKerrTower.lean` | none |
| 18 | Cor. 7: Φ\*g_can = `kerrMetric`; Φ\*K is Carter's tensor; the tower holds on BL Kerr for a ≠ 0 | L | `carterKerrPullback_val`, `pullback_carterKilling_eq` in `PseudoRiemannian/Solutions/CarterMetricKerrPullback.lean`; `kerr_isClosedCKYAt_principal`, `kerr_isKillingYanoAt`, `kerrCarterTensor_eq_kySquare`, `kerr_isKillingTensorAt_carter_of_pullback`, `kerr_isKillingTensorAt_carter_of_killingYano` in `PseudoRiemannian/Solutions/CarterMetricKerrTower.lean` | `B02` |
| 19 | Thm 8: Kerr–Newman pullback, tower and geodesic conservation (a ≠ 0) | L | `carterKerrNewmanPullback_val`, `pullback_carterKilling_kn_eq` in `PseudoRiemannian/Solutions/CarterMetricKerrNewmanPullback.lean`; `kn_isKillingTensorAt_carter`, `kn_carterConstant_const`, `kn_isClosedCKYAt_principal`, `kn_isKillingYanoAt`, `knCarterTensor_eq_kySquare`, `kerr_carterConstant_const_of_kn` in `PseudoRiemannian/Solutions/CarterMetricKerrNewmanTower.lean` | none |
| 20 | Thm 9: first integral for Lorentz-force curves; alignment criterion | L | `MetricField.killingTensorInner_const_lorentz`, `MetricField.lorentz_alignment_of_mixed` in `PseudoRiemannian/Symmetry/LorentzForce.lean` | none |
| 21 | Thm 10: Kerr–Newman alignment; Carter constant for charged particles | L | `CarterKN.sum_knGT_mul_lT`, `lT_knFaraday_symm`, `kn_lorentz_alignment`, `kn_carterConstant_const_charged` in `PseudoRiemannian/Solutions/CarterMetricKerrNewmanCharged.lean` | none |
| 22 | Existence of charged trajectories | P (Picard–Lindelöf, Sec. 3.4) | none | none |
| 23 | Equivalence with the form K^{ab}(π − eA)(π − eA), and priority of the Killing-tensor statement | P and C (Sec. 3.4; Hughston–Penrose–Sommers–Walker 1972 and Frolov–Krtouš–Kubizňák 2017 as cited) | none | none |

### 4. Petrov type D

| # | Claim | Level | Lean declaration(s) and file | SymPy script |
|---|---|---|---|---|
| 24 | Thm 11: Ψ₀ = Ψ₁ = Ψ₃ = Ψ₄ = 0; Ψ₂ in closed form; Kerr is type D (M ≠ 0) | L | `kerr_psi0`, `kerr_psi1`, `kerr_psi2`, `kerr_psi3`, `kerr_psi4`, `kerr_psi2_closed`, `kerr_psi2_normSq`, `kerr_isPetrovD` in `PseudoRiemannian/NP/Kerr.lean` | `G` (sign conventions) |
| 25 | K − iP = 48Ψ₂² = 16I; J = −Ψ₂³; I³ = 27J² | L | `kerr_kretschmann_sub_I_pontryagin`, `kerr_invI_eq`, `kerr_invJ`, `kerr_invI_cube` in `PseudoRiemannian/NP/Kerr.lean` | `G` |
| 26 | Dictionary: Mζ⁻³ = I − iJ, Ψ₂ = −M/ζ̄³, F = 48Ψ̄₂² | L | `kerr_psi2_eq_neg_conj_zeta`, `kerrF_eq_conj_psi2_sq` in `PseudoRiemannian/NP/KerrLinks.lean`; `kerr_curv_complex` in `PseudoRiemannian/Solutions/KerrGradientInvariants.lean` | `Z` |
| 27 | tr O² = 16 Re I, tr O³ = 96 Re J for Kerr | P (algebra on the Lean statements in rows 25 and 46; the value of J is cited from Baker–Campanelli 2000) | `kerr_riemannTracePow_two`, `kerr_riemannTracePow_three` in `PseudoRiemannian/Solutions/KerrGeodesicsRing.lean`; `kerr_invI_eq`, `kerr_invJ` in `PseudoRiemannian/NP/Kerr.lean` | none |
| 28 | Thm 12: I and J are tetrad independent up to conjugation; orientation fixes the branch; the same branch for I and J; Kerr in any tetrad | L | `MetricField.invI_eq_or_eq_conj` in `PseudoRiemannian/NP/Invariance.lean`; `NullTetrad.invI_eq_of_frame_det_eq` in `PseudoRiemannian/NP/Invariance.lean`; `kerr_invI_any_tetrad` in `PseudoRiemannian/NP/WeylBridge.lean`; `MetricField.invJ_eq_or_eq_conj`, `NullTetrad.invI_invJ_eq_or_eq_conj`, `NullTetrad.invJ_eq_of_frame_det_eq`, `stdTetrad_invJ_eq_cubic`, `framePairOp_dual` in `PseudoRiemannian/NP/InvariantJ.lean` | none |
| 29 | Cor. 13: I³ = 27J² in every null tetrad at a type D point; Kerr in any tetrad | L | `MetricField.IsPetrovD.invI_cube_eq`, `kerr_invI_cube_any_tetrad` in `PseudoRiemannian/NP/InvariantJ.lean` | none |
| 30 | Cor. 13: types D, N and III are pairwise exclusive; D and N each exclude O; III versus O is not formalised | L | `MetricField.IsPetrovD.not_petrovN` in `PseudoRiemannian/NP/WeylBridge.lean`; `MetricField.IsPetrovD.not_typeIII` in `PseudoRiemannian/NP/Invariance.lean`; `MetricField.IsPetrovN.not_typeIII`, `IsTypeN.not_typeIII`, `framePairOp_pull_sq_eq_zero_iff` in `PseudoRiemannian/NP/InvariantJ.lean`; `IsTypeD.not_typeO`, `IsTypeN.not_typeO` in `PseudoRiemannian/NP/Basic.lean` | none |
| 31 | Converse: I³ = 27J² implies an algebraically special Weyl tensor | not proved (stated as a limitation in the paper) | none | none |
| 32 | Weyl normal form; first Bianchi identity for Weyl-like tensors | L | `IsWeylLike.eq_weylOfParams` in `PseudoRiemannian/NP/Invariance.lean`; `MetricField.weyl_first_bianchi` in `PseudoRiemannian/NP/WeylBridge.lean` | none |
| 33 | Examples: Schwarzschild is type D; pp-wave is N or O; FLRW is O | L | `schwarzschild_isPetrovD` in `PseudoRiemannian/NP/Kerr.lean`; `ppWave_isPetrovN_or_isPetrovO` in `PseudoRiemannian/NP/WeylBridge.lean`; `flrw_isPetrovO` in `PseudoRiemannian/NP/FLRW.lean` | none |
| 34 | NP sign conventions | S | none | `G` |
| 35 | General identities for holomorphic functions of ζ used in the complex-curvature route | S and P | none | `Z` |

### 5. Gradient invariants

| # | Claim | Level | Lean declaration(s) and file | SymPy script |
|---|---|---|---|---|
| 36 | K + iP = 48M²ζ⁻⁶; Cauchy–Riemann form of the partial derivatives | L | `kerr_curv_complex`, `kerr_kretschmann_eq_re`, `kerr_pontryagin_eq_im`, `partialDeriv_zero_kretschmann`, `partialDeriv_one_kretschmann`, `partialDeriv_two_kretschmann`, `partialDeriv_three_kretschmann`, `partialDeriv_zero_pontryagin`, `partialDeriv_one_pontryagin`, `partialDeriv_two_pontryagin`, `partialDeriv_three_pontryagin` in `PseudoRiemannian/Solutions/KerrGradientInvariants.lean` | `Cg` |
| 37 | Thm 14: closed forms of ⟨∇K,∇K⟩, ⟨∇P,∇P⟩, ⟨∇K,∇P⟩; ⟨∇F,∇F⟩ = −g_tt F′²; the Gram determinant H | L | `kerr_gradInner_kretschmann_self`, `kerr_gradInner_pontryagin_self`, `kerr_gradInner_kretschmann_pontryagin`, `kerr_gradInner_complex`, `kerr_gradGram` in `PseudoRiemannian/Solutions/KerrGradientInvariants.lean` | `Cg` |
| 38 | Cor. 15: H > 0 if Ma ≠ 0; H ≡ 0 iff Ma = 0; ∇F is null exactly on the ergosurface | L | `kerr_gradGram_pos`, `kerr_gradGram_eq_zero_iff`, `kerr_gradNull_iff_ergosurface`, `kerr_ergosurface_witness` in `PseudoRiemannian/Solutions/KerrGradientInvariants.lean` | `Cg` |
| 39 | Thm 16: limit at the horizon and order of vanishing (including the extremal case) | L | `kerr_gradGram_detects_horizon`, `kerr_gradGram_div_delta_tendsto`, `kerr_gradGram_div_sub_rPlus_tendsto`, `kerr_gradGram_div_sq_extremal_tendsto` in `PseudoRiemannian/Solutions/KerrGradientInvariants.lean` | `Cg` |
| 40 | Chart invariance of ⟨∇F,∇F⟩ and of the Gram determinant | L | `ChartTransition.gradInner_eq`, `ChartTransition.gradGram_eq` in `PseudoRiemannian/Solutions/KerrGradientInvariants.lean` | none |
| 41 | The closed forms are independent of the ζ-route of the Lean proofs (full 4×4 inverse) | S | none | `Cg` |
| 42 | The closed form of the gradient invariants is known | C (Abdelqader–Lake 2015; Page–Shoom 2015) | none | none |

### 6. The ring

| # | Claim | Level | Lean declaration(s) and file | SymPy script |
|---|---|---|---|---|
| 43 | Thm 17: principal null geodesics; the equatorial ingoing curve reaches Σ = 0 at finite affine parameter; K → ∞ | L | `kerr_principalNull_isGeodesicAt`, `kerr_equatorial_principal_null_geodesic`, `kerrEquatorialPN_sigma_tendsto_zero`, `kerrEquatorialPN_kretschmann_tendsto_atTop`, `kerrDelta_pos_of_lt` in `PseudoRiemannian/Solutions/KerrGeodesics.lean` | `Dg` |
| 44 | Def. 18: C² endpoint and cluster extension; the abstract lemma that a scalar invariant blowing up excludes a cluster extension | L | `C2EndpointExtension` in `PseudoRiemannian/Analysis/Inextendibility.lean`; `C2ClusterExtension`, `ScalarInvariant.isEmpty_clusterExtension_of_tendsto_abs_add_abs` in `PseudoRiemannian/Analysis/InextendibilityCurvatureOperator.lean` | none |
| 45 | tr Oᵏ is chart-invariant, continuous, and computed in a frame | L | `ChartTransition.riemannTracePow_eq`, `MetricField.continuousOn_riemannTracePow`, `OrthonormalCoframe.riemannTracePow_eq_frame`, `trace_pow_mul_mul_of_mul_eq_one` in `PseudoRiemannian/Analysis/InextendibilityCurvatureOperator.lean` | none |
| 46 | Thm 19: tr O² and tr O³ of Kerr; joint blow-up; no C² cluster extension along any curve with Σ → 0; no endpoint extension; for a ≠ 0 the same under hypotheses on the BL approach | L | `kerr_riemannTracePow_two`, `kerr_riemannTracePow_three`, `ring_invariants_lower_bound`, `kerr_traceInvariants_tendsto_atTop`, `kerr_ring_no_C2_cluster_extension`, `kerr_ring_no_C2_extension`, `kerr_ring_no_C2_cluster_extension_of_ring_approach` in `PseudoRiemannian/Solutions/KerrGeodesicsRing.lean` | `Dc` |
| 47 | The packaged non-vacuous statement; Schwarzschild calibration (the horizon is a C² endpoint extension) | L | `kerr_ring_reached_at_finite_affine_parameter` in `PseudoRiemannian/Solutions/KerrGeodesics.lean`; `InextendibilityExamples.schwarzschild_horizon_C2EndpointExtension` in `PseudoRiemannian/Analysis/InextendibilityExamples.lean` | none |
| 48 | t and φ converge along the curve; relation of the chart statements to extensions of the maximal manifold | P (Sec. 6) | none | none |
| 49 | Geodesic equations and tr O², tr O³ at exact rational points | S | none | `Dg`, `Dc` |
| 50 | The mathematics of the ring obstruction | C (Chruściel–Maliborski–Yunes 2020) | none | none |

### 7. Verification (the table's last block)

| # | Item | Level | How to reproduce |
|---|---|---|---|
| 51 | Axiom audit of the selected declarations; audit of every constant; kernel replay; hygiene (no `sorry`, `admit`, `native_decide`, added axioms or raised heartbeat limits) | L | See Reproduce below |
| 52 | Independent SymPy checks | S | See Reproduce below |

Counts: 52 rows, of which 37 carry at least one Lean declaration. Every Lean declaration listed above was
found in the archive at the path given. The paper makes no novelty claim for Sec. 6.

## Reproduce

**Lean.** The toolchain is the one in `lean-toolchain` at the archive root (`leanprover/lean4:v4.36.0`),
with Mathlib as pinned in `lake-manifest.json`. From the archive root:

```
lake build PseudoRiemannian PseudoRiemannian.Test.Audit PseudoRiemannian.Test.FullAudit
python scripts/kernel_replay.py
```

`Test/Audit.lean` runs `#print axioms` on the selected declarations, including every theorem named in this
paper, and fails on any axiom other than the three listed below. `Test/FullAudit.lean` enumerates every
constant of every library module, including private and compiler-generated auxiliaries, and checks the
axioms twice (by Lean's tables and by an independent closure walk). `scripts/kernel_replay.py` runs the
toolchain's `leanchecker` on every leaf module, one module per process (`--list` prints the plan, `--jobs N`
runs `N` in parallel).

**SymPy scripts.** They need Python 3 with SymPy 1.14. From the archive root, run each script named in the
tables with `python <path>`, for example:

```
python research/programmes/B/verification/B02_carter_canonical.py
python research/programmes/B/verification/B04_kerr_separation.py
python research/programmes/C/verification/C_lean_forms_check.py
python research/programmes/D/verification/D_kerr_geodesics_check.py
python research/programmes/D/verification/D_cubic_invariant_check.py
python research/verification/G_np_conventions_check.py
python research/verification/Z_zeta_calculus_check.py
```

Each prints a pass/fail summary. If SymPy is installed in the user site-packages, do not use `python -I`.
`D_kerr_geodesics_check.py` takes several minutes. These scripts guard against a correctly proved but
mis-stated theorem. They are not part of the trust base.

**Companion software record:** [doi:10.5281/zenodo.25122818](https://doi.org/10.5281/zenodo.25122818)

## Trust base

Every Lean theorem listed here depends only on the axioms `propext`, `Classical.choice` and `Quot.sound`,
and on no `sorryAx`. The library contains no `sorry`, no added axioms and no `native_decide`.

Beyond Lean's kernel and Mathlib, a reader must trust the definitions that the statements are written in:
the metric record, the Christoffel symbols and ∇, `IsGeodesicAt`, the Killing, Killing–Yano and closed CKY
predicates, `IsLorentzCurve`, the Boyer–Lindquist metric tables, `NullTetrad` and the Ψₖ, the Petrov type
predicates, `gradInner` and `gradGram`, `ChartTransition`, `ScalarInvariant`, the extension predicates,
`curvatureOperator` and `riemannTracePow`, and the Kerr–Newman potential and Faraday tensor. **Appendix B of
the paper** lists each one with its file and line, and **`src/trusted_definitions.md`** reproduces their Lean
source verbatim. `kerrMetric` is checked against the Boyer–Lindquist line element by
`kerrMetric_eq_boyerLindquist`; the Ricci-flatness of Kerr and the Einstein–Maxwell property of
Kerr–Newman are theorems, not assumptions. The line numbers in `trusted_definitions.md` refer to the
library at the commit named in that file and may differ by a few lines in the archive.

All results are chart-level statements on the open domains `kerrDomain` and `knDomain`; none is a
statement on a manifold.

## Use of AI systems

See the AI-use statement in the paper (Disclosure of AI assistance).

## Licence

The paper, its LaTeX sources and the files in this repository are released under the Creative Commons Attribution 4.0 International licence (CC BY 4.0); see `LICENSE`.
