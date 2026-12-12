# Paper B: trusted definitions (verbatim)

Extracted mechanically from the Lean sources at commit `c891c6a`. Each block runs from the start of the declaration to the first blank line, capped at 45 lines; for the full context open the file at the given line. These are the definitions a reader must trust beyond Lean's kernel and Mathlib: every theorem in Paper B is stated in terms of them.

## `PseudoRiemannian/Basic/MetricField.lean`:23
```lean
/-- A pseudo-Riemannian metric field in a coordinate chart `domain ⊆ (Fin n → ℝ)`:
a symmetric, pointwise non-degenerate `n × n` matrix of real-valued functions. -/
structure MetricField (n : ℕ) where
  /-- The open coordinate domain on which the metric is defined and non-degenerate. -/
  domain : Set (Fin n → ℝ)
  /-- Openness of the coordinate domain. -/
  isOpen_domain : IsOpen domain
  /-- The metric tensor components `g_{μν}(x)`. -/
  val : (Fin n → ℝ) → Matrix (Fin n) (Fin n) ℝ
  /-- Symmetry of the metric tensor on `domain`. -/
  symm : ∀ x ∈ domain, (val x).IsSymm
  /-- Non-degeneracy (`det g(x) ≠ 0`) on `domain`. -/
  det_ne_zero : ∀ x ∈ domain, (val x).det ≠ 0
```

## `PseudoRiemannian/Basic/Christoffel.lean`:36
```lean
/-- Christoffel symbol of the second kind (Levi-Civita connection coefficients):
`Γ^ρ_{μν}(x) = ∑ σ, g^{ρσ}(x) Γ_{σ, μν}(x)`. -/
noncomputable def christoffel (ρ μ ν : Fin n) (x : Fin n → ℝ) : ℝ :=
  ∑ σ : Fin n, g.inv x ρ σ * g.christoffelLower σ μ ν x
```

## `PseudoRiemannian/Basic/CovariantDeriv.lean`:40
```lean
/-- Covariant derivative of a `(0, 2)` tensor field:
`∇_λ T_{μν} = ∂_λ T_{μν} - ∑ ρ, Γ^ρ_{λμ} T_{ρν} - ∑ ρ, Γ^ρ_{λν} T_{μρ}`. -/
noncomputable def covDerivTensor02 (T : (Fin n → ℝ) → Fin n → Fin n → ℝ)
    (lam μ ν : Fin n) (x : Fin n → ℝ) : ℝ :=
  partialDeriv lam (fun y => T y μ ν) x -
    ∑ ρ : Fin n, g.christoffel ρ lam μ x * T x ρ ν -
    ∑ ρ : Fin n, g.christoffel ρ lam ν x * T x μ ρ
```

## `PseudoRiemannian/Basic/Geodesic.lean`:42
```lean
/-- A curve `γ : ℝ → Fin n → ℝ` satisfies the geodesic equation at parameter `s`:
`γ''^λ(s) + ∑_{μ,ν} Γ^λ_{μν}(γ s) γ'^μ(s) γ'^ν(s) = 0` for all `λ : Fin n`. -/
def IsGeodesicAt (γ : ℝ → Fin n → ℝ) (s : ℝ) : Prop :=
  ∀ lam : Fin n,
    curveAcc γ lam s +
      ∑ μ : Fin n, ∑ ν : Fin n,
        g.christoffel lam μ ν (γ s) * curveVel γ μ s * curveVel γ ν s = 0
```

## `PseudoRiemannian/Basic/Geodesic.lean`:300
```lean
`(∑ α, g_{να} ∇_μ K^α) + (∑ α, g_{μα} ∇_ν K^α) = 0`. -/
def IsKillingAt (K : (Fin n → ℝ) → (Fin n → ℝ)) (x : Fin n → ℝ) : Prop :=
  ∀ μ ν : Fin n,
    (∑ α : Fin n, g.val x ν α * g.covDerivVector K μ α x) +
    (∑ α : Fin n, g.val x μ α * g.covDerivVector K ν α x) = 0
```

## `PseudoRiemannian/Symmetry/KillingTensor.lean`:34
```lean
standard condition `∇_(a K_{bc}) = 0`. -/
def IsKillingTensorAt (K : (Fin n → ℝ) → Fin n → Fin n → ℝ) (x : Fin n → ℝ) : Prop :=
  ∀ a b c : Fin n,
    g.covDerivTensor02 K a b c x + g.covDerivTensor02 K b c a x +
      g.covDerivTensor02 K c a b x = 0
```

## `PseudoRiemannian/Symmetry/KillingTensor.lean`:40
```lean
/-- The quadratic quantity `K_{ab}(γ s) γ'^a(s) γ'^b(s)` along a coordinate curve `γ`. -/
noncomputable def killingTensorInner (K : (Fin n → ℝ) → Fin n → Fin n → ℝ)
    (γ : ℝ → Fin n → ℝ) (s : ℝ) : ℝ :=
  ∑ a : Fin n, ∑ b : Fin n, K (γ s) a b * curveVel γ a s * curveVel γ b s
```

## `PseudoRiemannian/Symmetry/KillingYano.lean`:33
```lean
/-- Killing–Yano equation for a 2-form `f` at `x`: `∇_a f_{bc} + ∇_b f_{ac} = 0`. -/
def IsKillingYanoAt (f : (Fin n → ℝ) → Fin n → Fin n → ℝ) (x : Fin n → ℝ) : Prop :=
  ∀ a b c : Fin n, g.covDerivTensor02 f a b c x + g.covDerivTensor02 f b a c x = 0
```

## `PseudoRiemannian/Symmetry/KillingYano.lean`:38
```lean
/-- Closed conformal Killing–Yano equation for a 2-form `h` with associated 1-form `ξ` at `x`:
`∇_c h_{ab} = g_{ca} ξ_b - g_{cb} ξ_a`. -/
def IsClosedCKYAt (h : (Fin n → ℝ) → Fin n → Fin n → ℝ) (ξ : (Fin n → ℝ) → Fin n → ℝ)
    (x : Fin n → ℝ) : Prop :=
  ∀ c a b : Fin n, g.covDerivTensor02 h c a b x = g.val x c a * ξ x b - g.val x c b * ξ x a
```

## `PseudoRiemannian/Symmetry/LorentzForce.lean`:36
```lean
/-- The Lorentz-force equation with charge-to-mass ratio `e` at parameter `s`:
`γ''^ρ + Γ^ρ_{μν} γ'^μ γ'^ν = e g^{ρc} F_{cd} γ'^d`. -/
def IsLorentzForceAt (F : (Fin n → ℝ) → Fin n → Fin n → ℝ) (e : ℝ) (γ : ℝ → Fin n → ℝ)
    (s : ℝ) : Prop :=
  ∀ ρ : Fin n, curveAcc γ ρ s +
    ∑ μ : Fin n, ∑ ν : Fin n, g.christoffel ρ μ ν (γ s) * curveVel γ μ s * curveVel γ ν s =
      e * ∑ c : Fin n, ∑ d : Fin n, g.inv (γ s) ρ c * F (γ s) c d * curveVel γ d s
```

## `PseudoRiemannian/Symmetry/LorentzForce.lean`:43
```lean
/-- A charged-particle trajectory on the parameter set `I`, staying in the chart. -/
def IsLorentzCurve (F : (Fin n → ℝ) → Fin n → Fin n → ℝ) (e : ℝ) (γ : ℝ → Fin n → ℝ)
    (I : Set ℝ) : Prop :=
  ∀ s ∈ I, γ s ∈ g.domain ∧ g.IsLorentzForceAt F e γ s
```

## `PseudoRiemannian/Maxwell/Basic.lean`:44
```lean
/-- The Faraday tensor of a gauge potential `A`: `F_{μν} = ∂_μ A_ν - ∂_ν A_μ`. -/
noncomputable def faraday (A : (Fin n → ℝ) → Fin n → ℝ) (x : Fin n → ℝ) (μ ν : Fin n) : ℝ :=
  partialDeriv μ (fun y => A y ν) x - partialDeriv ν (fun y => A y μ) x
```

## `PseudoRiemannian/Solutions/KerrTetrad.lean`:100
```lean
Kerr. We also exclude the ring `Σ = 0` and polar axis `sin θ = 0`. -/
def kerrDomain (M a : ℝ) : Set (Fin 4 → ℝ) :=
  {x : Fin 4 → ℝ | 0 < kerrSigma a (x 1) (x 2) ∧ 0 < kerrDelta M a (x 1) ∧ Real.sin (x 2) ≠ 0}
```

## `PseudoRiemannian/Solutions/KerrTetrad.lean`:166
```lean
/-- The 4D Lorentzian Kerr metric `g = eᵀ η e` in Boyer–Lindquist coordinates `(t, r, θ, φ)`. -/
noncomputable def kerrMetric (M a : ℝ) : MetricField 4 where
  domain := kerrDomain M a
  isOpen_domain := isOpen_kerrDomain M a
  val x := Matrix.of fun μ ν =>
    ∑ c : Fin 4, sigDiag 3 (-1) c *
      kerrCoframeMatrix M a x c μ * kerrCoframeMatrix M a x c ν
  symm x _ := by
    ext μ ν
    simp only [Matrix.transpose_apply, Matrix.of_apply]
    refine Finset.sum_congr rfl fun c _ => by ring
  det_ne_zero x hx := by
    have hmat : Matrix.of (fun μ ν : Fin 4 =>
        ∑ c : Fin 4, sigDiag 3 (-1) c *
          kerrCoframeMatrix M a x c μ * kerrCoframeMatrix M a x c ν) =
        (kerrCoframeMatrix M a x)ᵀ * etaMatrix 3 (-1) * kerrCoframeMatrix M a x := by
      ext μ ν
      simp only [Matrix.of_apply, Matrix.mul_apply, Matrix.transpose_apply, etaMatrix,
        Matrix.diagonal_apply]
      refine Finset.sum_congr rfl fun c _ => ?_
      rw [Finset.sum_mul]
      have : ∑ b : Fin 4,
          kerrCoframeMatrix M a x b μ * (if b = c then sigDiag 3 (-1) b else 0) *
            kerrCoframeMatrix M a x c ν =
          kerrCoframeMatrix M a x c μ * sigDiag 3 (-1) c * kerrCoframeMatrix M a x c ν := by
        simp
      rw [this]
      ring
    rw [hmat, Matrix.det_mul, Matrix.det_mul, Matrix.det_transpose]
    have heta : (etaMatrix 3 (-1)).det ≠ 0 := by
      simp [etaMatrix, Matrix.det_diagonal, Fin.prod_univ_succ]
    have he : (kerrCoframeMatrix M a x).det ≠ 0 := kerrCoframeMatrix_det_ne_zero M a hx
    exact mul_ne_zero (mul_ne_zero he heta) he
```

## `PseudoRiemannian/Solutions/CarterMetricKerr.lean`:38
```lean
/-- **Carter's Killing tensor** of the Kerr metric in Boyer–Lindquist coordinates `(t, r, θ, φ)`:
`K = r² g + Δ (dt - a sin²θ dφ) ⊗ (dt - a sin²θ dφ) - (Σ² / Δ) dr ⊗ dr`. -/
noncomputable def kerrCarterTensor (M a : ℝ) (y : Fin 4 → ℝ) (i j : Fin 4) : ℝ :=
  kT M a (y 1) (Real.cos (y 2)) i j
```

## `PseudoRiemannian/Solutions/KerrInvariants.lean`:93
```lean
/-- Chern–Pontryagin scalar in the orientation defined by the Carter frame. -/
noncomputable def kerrPontryagin (M a : ℝ) (x : Fin 4 → ℝ) : ℝ :=
  framePontryagin ((kerrCoframe M a).frameRiemannLower x)
```

## `PseudoRiemannian/Solutions/KerrNewmanMetric.lean`:29
```lean
Kerr. We also exclude the ring `Σ = 0` and polar axis `sin θ = 0`. -/
def knDomain (M a Q : ℝ) : Set (Fin 4 → ℝ) :=
  {x : Fin 4 → ℝ | 0 < kerrSigma a (x 1) (x 2) ∧ 0 < knDelta M a Q (x 1) ∧ Real.sin (x 2) ≠ 0}
```

## `PseudoRiemannian/Solutions/KerrNewmanMaxwell.lean`:32
```lean
/-- The Kerr–Newman potential `A = -(Q r / Σ) (dt - a sin²θ dφ)` in Boyer–Lindquist
coordinates `(t, r, θ, φ)`. -/
noncomputable def knPotential (a Q : ℝ) (y : Fin 4 → ℝ) (μ : Fin 4) : ℝ :=
  if μ = 0 then -Q * y 1 / kerrSigma a (y 1) (y 2)
  else if μ = 3 then Q * a * y 1 * Real.sin (y 2) ^ 2 / kerrSigma a (y 1) (y 2) else 0
```

## `PseudoRiemannian/NP/Basic.lean`:73
```lean
/-- A Newman–Penrose null tetrad for the bilinear form `G` (signature `(-, +, +, +)`):
`l, n` real null, `m` complex null, `g(l, n) = -1`, `g(m, m̄) = 1`, and `l, n ⟂ m`. -/
structure NullTetrad (G : Matrix (Fin 4) (Fin 4) ℝ) where
  /-- First real null leg. -/
  l : Fin 4 → ℝ
  /-- Second real null leg. -/
  n : Fin 4 → ℝ
  /-- Complex null leg (`m̄ = conj m`). -/
  m : Fin 4 → ℂ
  l_null : bilin G (toC l) (toC l) = 0
  n_null : bilin G (toC n) (toC n) = 0
  l_n : bilin G (toC l) (toC n) = -1
  m_null : bilin G m m = 0
  m_mbar : bilin G m (cconj m) = 1
  l_m : bilin G (toC l) m = 0
  n_m : bilin G (toC n) m = 0
```

## `PseudoRiemannian/NP/Basic.lean`:102
```lean
/-- `Ψ₂ = W(l, m, m̄, n)`. -/
noncomputable def psi2 : ℂ := eval4 W (toC T.l) T.m T.mbar (toC T.n)
```

## `PseudoRiemannian/NP/Basic.lean`:111
```lean
/-- The quadratic complex invariant `I = Ψ₀Ψ₄ - 4Ψ₁Ψ₃ + 3Ψ₂²`. -/
noncomputable def invI : ℂ :=
  T.psi0 W * T.psi4 W - 4 * T.psi1 W * T.psi3 W + 3 * T.psi2 W ^ 2
```

## `PseudoRiemannian/NP/Basic.lean`:116
```lean
/-- The cubic complex invariant `J = det [[Ψ₄, Ψ₃, Ψ₂], [Ψ₃, Ψ₂, Ψ₁], [Ψ₂, Ψ₁, Ψ₀]]`,
written out. -/
noncomputable def invJ : ℂ :=
  T.psi0 W * T.psi2 W * T.psi4 W + 2 * T.psi1 W * T.psi2 W * T.psi3 W - T.psi2 W ^ 3 -
    T.psi0 W * T.psi3 W ^ 2 - T.psi1 W ^ 2 * T.psi4 W
```

## `PseudoRiemannian/NP/Basic.lean`:140
```lean
/-- Petrov type D: some null tetrad has only `Ψ₂ ≠ 0`. -/
def IsTypeD (G : Matrix (Fin 4) (Fin 4) ℝ) (W : Tensor4) : Prop :=
  ∃ T : NullTetrad G, T.psi0 W = 0 ∧ T.psi1 W = 0 ∧ T.psi3 W = 0 ∧ T.psi4 W = 0 ∧
    T.psi2 W ≠ 0
```

## `PseudoRiemannian/NP/Metric.lean`:27
```lean
/-- The Weyl tensor of `g` at `x` as a pointwise `(0, 4)` tensor. -/
noncomputable def weylT (x : Fin 4 → ℝ) : Tensor4 := fun a b c d => g.weyl a b c d x
```

## `PseudoRiemannian/NP/Metric.lean`:44
```lean
/-- Petrov type D at `x` (canonical form of the Weyl tensor in some null tetrad of `g.val x`). -/
def IsPetrovD (x : Fin 4 → ℝ) : Prop := IsTypeD (g.val x) (g.weylT x)
```

## `PseudoRiemannian/Solutions/KerrGradientInvariants.lean`:80
```lean
/-- The gradient inner product `g^{ab} ∂_a f ∂_b h` of two scalar functions. -/
noncomputable def gradInner (f h : (Fin n → ℝ) → ℝ) (x : Fin n → ℝ) : ℝ :=
  ∑ α : Fin n, ∑ β : Fin n, g.inv x α β * partialDeriv α f x * partialDeriv β h x
```

## `PseudoRiemannian/Solutions/KerrGradientInvariants.lean`:97
```lean
/-- The Gram combination `(∇f)² (∇h)² − (∇f·∇h)²` of two scalar functions. -/
noncomputable def gradGram (f h : (Fin n → ℝ) → ℝ) (x : Fin n → ℝ) : ℝ :=
  g.gradInner f f x * g.gradInner h h x - g.gradInner f h x ^ 2
```

## `PseudoRiemannian/Basic/Atlas.lean`:527
```lean
/-- A smooth `C^3` coordinate transition between two coordinate-chart metrics `g₁` and `g₂` on
an open overlap `overlap ⊆ g₁.domain`. -/
structure ChartTransition {n : ℕ} (g₁ g₂ : MetricField n) where
  /-- The coordinate transition map `Φ : (Fin n → ℝ) → (Fin n → ℝ)`. -/
  toFun : (Fin n → ℝ) → (Fin n → ℝ)
  /-- Open overlap domain in the source chart `g₁`. -/
  overlap : Set (Fin n → ℝ)
  /-- The overlap is open. -/
  isOpen_overlap : IsOpen overlap
  /-- The overlap lies inside `g₁.domain`. -/
  subset_domain : overlap ⊆ g₁.domain
  /-- The transition map sends `overlap` into `g₂.domain`. -/
  mapsTo : Set.MapsTo toFun overlap g₂.domain
  /-- The transition map is `C^3` on `overlap`. -/
  smooth : ContDiffOn ℝ 3 toFun overlap
  /-- The Jacobian determinant is non-vanishing on `overlap`. -/
  det_ne_zero : ∀ x ∈ overlap, (jacobian toFun x).det ≠ 0
  /-- Metric compatibility (isometry) on `overlap`: `g₁ = Φ^* g₂`. -/
  isometry : ∀ x ∈ overlap,
    g₁.val x = (jacobian toFun x)ᵀ * g₂.val (toFun x) * jacobian toFun x
```

## `PseudoRiemannian/Analysis/Inextendibility.lean`:115
```lean
/-- A `C²` endpoint extension of the chart metric `g` along the curve `γ`, as the parameter tends
along the filter `l`. See the module docstring for how this encodes the usual manifold notion. -/
structure C2EndpointExtension {ι : Type*} (g : MetricField n) (γ : ι → Fin n → ℝ)
    (l : Filter ι) where
  /-- The chart metric of the extension near the endpoint. -/
  target : MetricField n
  /-- The extension metric is `C²` on its domain. -/
  target_smooth : target.IsSmooth 2
  /-- An isometric `C³` coordinate change from part of `g.domain` into the extension chart. -/
  chart : ChartTransition g target
  /-- The tail of the curve lies in the overlap where the isometry is defined. -/
  eventually_mem : ∀ᶠ s in l, γ s ∈ chart.overlap
  /-- The endpoint of the curve in the extension. -/
  endpoint : Fin n → ℝ
  /-- The endpoint is an interior point of the extension chart. -/
  endpoint_mem : endpoint ∈ target.domain
  /-- The image of the curve converges to the endpoint. -/
  tendsto_endpoint : Tendsto (fun s => chart.toFun (γ s)) l (𝓝 endpoint)
```

## `PseudoRiemannian/Analysis/Inextendibility.lean`:135
```lean
transport axiom (an inclusion of open sets is a chart transition). -/
structure ScalarInvariant (n : ℕ) where
  /-- The value of the invariant of the chart metric `g` at the coordinate point `x`. -/
  eval : MetricField n → (Fin n → ℝ) → ℝ
  /-- Invariance under isometric `C³` changes of chart into a `C²` chart. -/
  transport : ∀ {g₁ g₂ : MetricField n} (τ : ChartTransition g₁ g₂) {x : Fin n → ℝ},
    x ∈ τ.overlap → g₂.IsSmooth 2 → eval g₁ x = eval g₂ (τ.toFun x)
  /-- Continuity on the domain of a `C²` chart metric. -/
  continuousOn : ∀ {g : MetricField n}, g.IsSmooth 2 → ContinuousOn (eval g) g.domain
```

## `PseudoRiemannian/Analysis/InextendibilityCurvatureOperator.lean`:81
```lean
/-- The curvature operator on index pairs, `O^{αβ}{}_{μν} = g^{αp} g^{βq} R_{pqμν}`. -/
noncomputable def curvatureOperator (x : Fin n → ℝ) : Matrix (Fin n × Fin n) (Fin n × Fin n) ℝ :=
  (g.inv x ⊗ₖ g.inv x) * g.riemannPairMatrix x
```

## `PseudoRiemannian/Analysis/InextendibilityCurvatureOperator.lean`:86
```lean
/-- The parity-even curvature invariant `tr (O^k)`. For `k = 3` this is
`R^{ab}{}_{cd} R^{cd}{}_{ef} R^{ef}{}_{ab}`. -/
noncomputable def riemannTracePow (k : ℕ) (x : Fin n → ℝ) : ℝ :=
  (g.curvatureOperator x ^ k).trace
```

## `PseudoRiemannian/Analysis/InextendibilityCurvatureOperator.lean`:246
```lean
`C2EndpointExtension` gives one (`C2EndpointExtension.toClusterExtension`, for `l ≠ ⊥`). -/
structure C2ClusterExtension {n : ℕ} {ι : Type*} (g : MetricField n) (γ : ι → Fin n → ℝ)
    (l : Filter ι) where
  /-- The chart metric of the extension near the cluster point. -/
  target : MetricField n
  /-- The extension metric is `C²` on its domain. -/
  target_smooth : target.IsSmooth 2
  /-- An isometric `C³` coordinate change from part of `g.domain` into the extension chart. -/
  chart : ChartTransition g target
  /-- The cluster point in the extension. -/
  point : Fin n → ℝ
  /-- The cluster point is an interior point of the extension chart. -/
  point_mem : point ∈ target.domain
  /-- The curve accumulates at the cluster point, inside the overlap. -/
  frequently_near : ∀ U ∈ 𝓝 point, ∃ᶠ s in l, γ s ∈ chart.overlap ∧ chart.toFun (γ s) ∈ U
```

