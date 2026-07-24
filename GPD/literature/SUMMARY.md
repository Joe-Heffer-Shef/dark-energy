# Research Summary

**Project:** Precision Gravimetry Reach for Screened Dark-Energy Fields
**Domain:** Screened modified gravity / dynamical dark energy (scalar-tensor); precision atom-interferometric fifth-force metrology
**Researched:** 2026-07-24
**Confidence:** MEDIUM-HIGH (theory framework, methods, and software HIGH; specific published exclusion numbers MEDIUM — cross-checked against reviews, not re-derived from primary PDFs)

## Executive Summary

This is a sensitivity-forecast project in screened-dark-energy phenomenology: forecast what region of screened scalar parameter space atom-interferometric gravimetry can exclude, validated by first recovering a published Berkeley exclusion curve. The physics is mature and the literature is convergent. A light, matter-coupled scalar (chameleon, symmetron, or dilaton) evades classical fifth-force tests by *screening* in dense matter — a bulk test mass develops a "thin shell" that suppresses its scalar charge. The founding insight (Burrage, Copeland & Hinds 2015) is that a single atom is too light to self-screen, so it probes the near-full scalar gradient; atom interferometry converts the induced anomalous acceleration $a_\phi$ into a phase shift $\Phi = k_{\rm eff} a T^2$. The forward model is well established: solve the nonlinear static field equation $\nabla^2\phi = V'_{\rm eff}(\phi)$ on the real chamber geometry, differentiate to get $a_\phi$ on the atom trajectory, then threshold against the interferometer's acceleration sensitivity.

The recommended path is unambiguous and all four research files agree on it. **Compute the field profile with a validated finite-element solver (SELCIE, benchmarked sub-percent), post-process to acceleration, and scan parameter space in an embarrassingly-parallel outer loop.** For final published-bound recovery use geometry-faithful FEM/relaxation matching Elder et al. 2016; use the 1D spherical shooting/thin-shell approximation only for fast scans and intuition. The decisive validation gate — recovering the Hamilton 2015 / Jaffe 2017 / Sabulsky 2019 exclusion curves with one pipeline — must pass before any new reach is claimed. This is both the project's correctness gate and a natural phase boundary.

The principal risk is conceptual, not computational, and it coincides with the project's own headline goal: **"model-independent" reach is physically well-defined only in the *unscreened* regime.** Screening is intrinsically nonlinear and potential-shape-dependent (chameleons screen by growing mass; symmetrons by driving the coupling to zero), so a single-axis coupling-vs-range reach curve cannot faithfully represent both models across the screened regime. METHODS.md endorses a Burrage–Sakstein-style parametrization as the headline method; PITFALLS.md (Pitfall 1) warns that extrapolating it into the screened regime is meaningless. These are reconcilable: the parametrization is valid where nothing screens, and per-model native planes are required elsewhere. This tension is the highest-priority item for the theory-framework phase and directly implements the project's "model-limit honesty" constraint and stated stop condition. Secondary risks — the blackbody-radiation force that mimics a fifth force, shot-noise-only forecasts that overstate reach, mistreating the atom as screened, and ignoring chamber-wall boundary conditions — are all documented with concrete mitigations.

## Unified Notation

All four files already use one convention baseline; conflicts are minor and reconciled below. **Unit system:** particle-physics natural units ($\hbar=c=1$) for the field theory; SI for the interferometer phase/noise budget. **Metric signature:** $(-,+,+,+)$. **Planck mass:** reduced $M_{\rm Pl}=(8\pi G)^{-1/2}\approx 2.4\times10^{18}$ GeV.

| Symbol | Quantity | Units/Dimensions | Convention Notes |
| --- | --- | --- | --- |
| $\phi$ | Screened scalar field | mass (GeV) | Conformal (Jordan-frame) coupling $\tilde g_{\mu\nu}=A^2(\phi)g_{\mu\nu}$ |
| $V(\phi)=\Lambda^{4+n}/\phi^n$ | Chameleon potential | mass$^4$ | $n>0$ runaway; additive $\Lambda^4$ sets DE density (affects background, not gradient) |
| $\Lambda$ | Dark-energy scale | $\approx 2.4$ meV (DE-tuned) | Also seen as $\Lambda_0,\Lambda_{\rm DE},\Lambda_c$; **fix 2.4 meV explicitly** |
| $n$ | Potential index | dimensionless | Convention $V=\Lambda^{4+n}/\phi^n$, $n>0$ (Berkeley/Elder); watch sign flips |
| $M$ | Matter coupling (mass form) | mass | $A(\phi)=e^{\phi/M}$; force $\propto M^{-2}$ |
| $\beta$ | Matter coupling (dimensionless) | dimensionless | **Primary axis.** $\beta=M_{\rm Pl}/M$; $\beta\sim1$ = gravitational strength |
| $\mu,\lambda,M_s$ | Symmetron mass / self-coupling / coupling scale | mass, —, mass | $V=-\tfrac12\mu^2\phi^2+\tfrac14\lambda\phi^4$; critical density $\rho_\star=\mu^2M_s^2$ |
| $\lambda_A$ (or $\lambda$) | Thin-shell / screening factor | dimensionless | $\lambda\to1$ unscreened (atom), $\lambda=\Delta R/R\ll1$ screened bulk. **Symbol collision with symmetron $\lambda$ — disambiguate by context; prefer $\lambda_A$ for the shell factor** |
| $Q$ | Effective scalar charge | dimensionless | $Q=\lambda_A\beta$; $a_\phi=-(Q/M_{\rm Pl})\nabla\phi$ |
| $\xi$ | Chamber geometry factor | dimensionless | $\xi=0.55$ (sphere), $0.68$ ($\infty$ cylinder), $n=1$, $\Lambda=2.4$ meV (Elder 2016) |
| $a_\phi$ | Induced anomalous acceleration | quoted in units of $g=9.81$ m/s² | The observable; also written $a,\delta g,\Delta a$ |
| $\Phi=k_{\rm eff}aT^2$ | Interferometer phase | rad | Mach–Zehnder $\pi/2$–$\pi$–$\pi/2$; $k_{\rm eff}$ effective wavevector, $T$ pulse separation |
| $\delta a$ | Acceleration sensitivity | $g$ or m/s² | Shot-noise floor $\delta a_{\rm SN}\propto 1/(k_{\rm eff}T^2\sqrt N\,C)$; $N$ atoms, $C$ contrast |

**Convention hazards (must state up front — the #1 reproduction-error source):** (1) reduced vs non-reduced $M_{\rm Pl}$ differ by $\sqrt{8\pi}\approx5.0$; (2) $\beta$ vs $M$ mixing across papers; (3) whether $V(\phi)$ includes the additive $\Lambda^4$; (4) factor-of-2 in $a=(\beta/M_{\rm Pl})\nabla\phi$ vs $2\beta^2$ forms — derive from the action each time; (5) Einstein vs Jordan frame — measured atomic acceleration is Einstein-frame.

## Key Findings

### Computational Approaches

The problem splits cleanly into three layers with an established solution for each (COMPUTATIONAL.md). **Layer 1 (field profile):** solve the static nonlinear screened-scalar EOM in chamber+source geometry by FEM. **Do not write a bespoke solver first** — use SELCIE (Briddon & Burrage, JCAP 2021, arXiv:2110.11917), FEniCS-based, purpose-built for this problem and benchmarked sub-percent against analytics (independently verified). Keep femtoscope (Lévy et al. 2022, Sfepy-based, arXiv:2209.07226) as fallback/cross-check — it handles unbounded domains and symmetron models more naturally. **Layer 2 (acceleration):** numerically differentiate the profile for $a=-(\beta/M_{\rm Pl})\lambda_A\nabla\phi$ along the trajectory. **Layer 3 (reach):** a thin, embarrassingly-parallel Python/NumPy scan thresholding predicted $a_\phi$ against $\delta a$.

**Core approach:**
- FEM + Newton with Picard/continuation globalization (SELCIE): production field profiles — quadratic convergence, but getting into the Newton basin is the hard part (HIGH confidence).
- 1D radial shooting (`scipy.solve_bvp`): fast parameter scans and sanity checks before committing to full PDE runs (HIGH).
- Gauss–Seidel relaxation (Elder 2016 style): the validation-reference method; slow (stiffness-limited) but this is what the recovered bound actually used (HIGH).

**Environment caveat:** SELCIE pins legacy FEniCS 2019.1.0 / Python 3.8 / gmsh 4.8.3 — install via conda or a container. This is the single most likely early blocker; budget setup effort.

### Prior Work Landscape

**Must reproduce (benchmarks — validation gate):**
- Elder-2016 chamber acceleration for the Hamilton geometry: $a\approx 5.5\ \mu$m/s² at 1.83 cm from a 0.95 cm sphere; $\sim$20% correction vs naive spherical analytic (MEDIUM; the ~20% figure independently verified). **Primary numerical anchor.**
- Hamilton 2015 chameleon exclusion; extended by Elder 2016 to $M\lesssim10^{-5}M_{\rm Pl}$ ($n=1$, $\Lambda=2.4$ meV) (MEDIUM).
- Jaffe 2017 in-vacuum source: $a_\phi\lesssim\sim10^{-6}g$ achieved, $\times100$ chameleon+symmetron improvement (HIGH claim / MEDIUM numeric; note published 2023 Author Correction — check before reproducing numbers).
- Sabulsky 2019 joint chameleon+symmetron limits, dedicated apparatus (MEDIUM). **Recovering all three with one pipeline is the decisive validation.**
- $\xi=0.55$/$0.68$ geometry factors, $n=1$, $\Lambda=2.4$ meV (Elder 2016; HIGH).

**Novel predictions (contributions):**
- A screening-scope-honest reach forecast spanning current + near-future AI, explicitly delimiting which model regimes the parametrization represents.
- Reach into the symmetron "desert" and non-canonical ($n\ne1$, non-DE-tuned $\Lambda$) chameleon / dilaton windows.

**Defer (future work):** Vainshtein/galileon (derivative-screened) models — different mechanism, out of primary scope.

**Landscape context:** For canonical $n=1$, $\Lambda=2.4$ meV, the "basic" DE chameleon is essentially fully excluded by combined AI + torsion balance + neutron + astrophysics (Burrage & Sakstein 2018). The physics value therefore lives in symmetrons and non-canonical chameleons/dilatons — precisely where a scope-honest model-independent reach statement adds value.

### Methods and Tools

Analytical spine (METHODS.md): the effective-potential field-profile equation is the governing relation from which every observable derives; the thin-shell/screening-charge formalism ($Q=\lambda_A\beta$) makes the atom-vs-bulk argument quantitative and is the language of the reach curve; the vacuum-chamber background solution fixes $\phi_{\rm bg}$ (the chamber, not the cosmos, sets the boundary condition). Measurement: Mach–Zehnder light-pulse interferometry with an in-vacuum movable source mass (near/far differential for systematics rejection); LMT Bragg for sensitivity; gradiometry for vibration common-mode rejection. Statistics: frequentist 95% CL exclusion (field norm — match for validation), with profile-likelihood/Bayesian marginalization over nuisance systematics as the forecast value-add.

**Major components:**
1. SELCIE/FEM field-profile solver — Layer 1 forward model.
2. Screening-charge + trajectory integration — field-to-acceleration mapping.
3. Acceleration noise + systematics budget — sets achievable $\delta a$; reach is systematics-limited.
4. Frequentist exclusion + marginalized forecast — Layer 3 reach curves.

### Critical Pitfalls

1. **Model-independence is meaningful only unscreened (Pitfall 1)** — a single coupling-vs-range axis cannot represent both chameleon (mass-growth) and symmetron (coupling-vanishing) screening. *Avoid:* quote reach in each model's native plane with density/geometry stated; scope any model-independent claim to the unscreened regime explicitly. **Central conceptual tension; theory-framework phase.**
2. **Blackbody-radiation force mimics the signal (Pitfall 2)** — a source-mass temperature offset produces an attractive AC-Stark force $\propto T^4$ toward the mass, of order the sensitivity target (Haslinger et al., Nature Physics 14, 257 (2018), independently verified). *Avoid:* include it in the budget as a function of measured source temperature; null/reverse as diagnostic.
3. **Shot-noise-only forecasts overstate reach (Pitfall 3)** — real Berkeley bounds are systematics/vibration-limited. *Avoid:* anchor forecasts to achieved $\delta a$ with individually-capped improvement factors; gate behind Berkeley recovery.
4. **Mistreating atom screening (Pitfall 4)** — the atom must be unscreened ($\lambda_A=1$) or sensitivity collapses; but at large $\beta$ even a nucleon self-screens, so the reach curve *must close* at strong coupling. *Avoid:* compute thin-shell separately for source, walls, cloud, atom.
5. **Ignoring chamber walls / nonlinear superposition (Pitfalls 5–6)** — walls set $\phi_{\rm bg}$ (Dirichlet to the wall high-density minimum, not Neumann at the lip); the nonlinear field does not superpose. *Avoid:* solve the full BVP with all bodies present on the real geometry; benchmark against Elder 2016.

## Approximation Landscape

| Method | Valid Regime | Breaks Down When | Controlled? | Complements |
| --- | --- | --- | --- | --- |
| Thin-shell / screening-charge analytic | Deep screening or fully unscreened; intuition | Crossover regime where atom/source/chamber screening compete — exactly where reach curves bend | Partially (expansion in $\Delta R/R$) | FEM full solve |
| 1D spherical shooting | Fast scans; geometry provably subdominant | Real cylindrical chamber, off-axis source, walls (Elder ~20%) | Yes (mesh-refinable) | 2D/3D FEM |
| 2D axisymmetric FEM (SELCIE) | Chamber + centered source; production bounds | Azimuthal symmetry broken (offset/asymmetric source) | Yes (mesh + Newton residual) | 3D FEM; femtoscope |
| 3D FEM | Offset-source / fully asymmetric | Cost-limited at fine mesh | Yes | 2D for cheap scans |
| Gauss–Seidel relaxation (uniform grid) | Validation reproduction (Elder 2016) | Thin shell unresolved; stiffness stalls | Marginal (algebraic, slow) | FEM (preferred for production) |
| Shot-noise sensitivity | Best-case ceiling, clearly labeled | Any real apparatus (systematics floor) | No | Full systematics budget |

**Coverage gap:** no first-principles method quantifies the *systematic uncertainty a chamber-geometry choice imposes on a model-independent reach statement* (PRIOR-WORK Open Q4). This must be assessed by explicit geometry-variation runs, not read from the literature.

## Cross-Validation Matrix

|  | 1D shooting | FEM cross-code (SELCIE↔femtoscope) | Analytic limit | Published bound / experiment |
| --- | :---: | :---: | :---: | :---: |
| FEM (SELCIE) | spherical-reduction limit | identical-setup agreement within discretization | sub-% vs thin-shell spherical | Elder 2016 accel; Hamilton/Jaffe/Sabulsky contours |
| 1D shooting | — | seeds/checks FEM | analytic chameleon shell | first-pass $\beta$ contours |
| Noise budget | — | — | shot-noise formula | Berkeley achieved $\delta a$ |
| Symmetron path | — | femtoscope native | Chiow & Yu 2020 closed form | Sabulsky 2019 symmetron |

Every production result has at least two independent checks (analytic limit + cross-code + published number). **No high-risk uncross-validated method** — the strongest structural feature of this project.

## Theoretical Connections

- **Unified field equation (Established).** Chameleon and symmetron both reduce to $\nabla^2\phi=V'_{\rm eff}(\phi)$ with different $V_{\rm eff}$; one solver + one trajectory integrator serves all models. This is why a shared pipeline is feasible and why cross-code validation is meaningful.
- **Unscreened-limit universality (Established, but bounded).** In the unscreened linear limit all screened scalars reduce to a Yukawa fifth force $F\sim(Q_1Q_2/4\pi M_{\rm Pl}^2)e^{-mr}/r^2$ — this is the *only* regime where a model-independent axis is rigorous. The Damour–Polyakov $\{m(a),\beta(a)\}$ parametrization is model-independent for background *cosmology* but does **not** carry over to the lab, where local density and boundary geometry (not the cosmological attractor) set the field. Conflating the two is the root cause of Pitfall 1.
- **Screening as competing mechanisms (Established).** Chameleon (mass grows with density) and symmetron (coupling $\to0$ above $\rho_\star$) are physically distinct; they do not collapse onto one coupling axis. A faithful "model-independent" study must map both, not average them.
- **Complementary probe geometry (Established).** AI fills the intermediate-coupling window that torsion-balance/Casimir (strong coupling, short range) and astrophysics (weak coupling) cannot reach — because bulk probes screen and atoms do not. Cross-experiment consistency (Compendium, arXiv:1609.01192) is an available external check.

## Implications for Research Plan

Suggested phase structure, ordered by physics dependency:

### Phase 1: Theory framework and model-independence scoping
**Rationale:** The central conceptual tension (model-independence vs screening) must be resolved before any forecast, per the project's stop condition. **Delivers:** the parametrization of $a_\phi$ (coupling + range/screening scale), an explicit statement of which regimes (unscreened; per-model native planes) it faithfully represents, and where it breaks. **Uses:** effective-potential + screening-charge formalism. **Validates:** unscreened Yukawa limit; symmetron closed form (Chiow & Yu 2020). **Avoids:** Pitfall 1. **Flag: genuinely open / needs deep investigation.**

### Phase 2: Field-profile solver setup and benchmarking
**Rationale:** Everything downstream depends on a trusted profile; SELCIE environment setup is the likely early blocker. **Delivers:** working SELCIE (+ femtoscope cross-check) reproducing SELCIE's sub-% analytic benchmark and the Elder-2016 ~20% chamber correction. **Uses:** FEM+Newton, continuation, adaptive mesh at the thin shell. **Avoids:** Pitfalls 5–6 and the numerical stiffness/mesh traps (log-variable, graded mesh, Dirichlet wall BC). **Flag: established methodology.**

### Phase 3: Berkeley-bound recovery (validation gate)
**Rationale:** Correctness gate — no new reach may be claimed until a published curve is recovered within tolerance. **Delivers:** reproduced Hamilton 2015 / Jaffe 2017 / Sabulsky 2019 contours (`deliv-validation-plot`). **Builds on:** Phases 1–2. **Uses:** geometry-faithful FEM + Layer-2 acceleration + frequentist 95% CL. **Avoids:** Pitfalls 4, 7. **Flag: needs care — check Jaffe 2017 Author Correction; MEDIUM-confidence target numbers.**

### Phase 4: Noise-and-systematics budget
**Rationale:** Reach is systematics-limited; a grounded budget is prerequisite to any forecast. Can partly parallelize with Phase 3 (independent of Layer 1). **Delivers:** per-geometry $\delta a$ with blackbody, Coriolis, vibration, patch-potential, gravity-gradient terms. **Uses:** noise budget + systematics catalogue + marginalization. **Avoids:** Pitfalls 2, 3. **Flag: needs investigation — blackbody-force magnitude MEDIUM confidence.**

### Phase 5: Reach/exclusion forecast
**Rationale:** Combines validated forward model (3) + grounded sensitivity (4) into current + near-future reach. **Delivers:** `deliv-reach-plot` — reach curves continuous with the validated bound, in each model's native plane plus the scoped model-independent plane. **Uses:** embarrassingly-parallel Layer-3 scan; near-future scenario anchored to a real budget (candidate: arXiv:2511.09750 long-baseline, shot-noise-limited — independently verified). **Avoids:** Pitfalls 1, 3, 4. **Flag: near-future noise budget choice is an open contract question.**

### Phase Ordering Rationale
- Conceptual scoping (1) gates everything: a wrongly-scoped model-independence claim invalidates the deliverable regardless of numerical quality.
- Solver trust (2) → validation (3) → forecast (5) is a strict correctness chain enforced by the project's own gate.
- Budget (4) is largely independent of Layers 1–2 and can run parallel to 2–3.
- Parameter scans within 3 and 5 are embarrassingly parallel (one PDE solve per grid point; warm-start via continuation).

### Phases Requiring Deep Investigation
- **Phase 1:** model-independence scoping has no standard literature answer — genuinely open.
- **Phase 4:** blackbody-force magnitude and near-future systematics reduction need primary-source depth.

Phases with established methodology (straightforward execution): **Phase 2** (SELCIE is documented and benchmarked), core scan mechanics of **Phase 3/5**.

## Confidence Assessment

| Area | Confidence | Notes |
| --- | --- | --- |
| Computational Approaches | HIGH | SELCIE/femtoscope published, benchmarked sub-%; layered architecture; every result cross-validated |
| Prior Work | MEDIUM-HIGH | Paper identities and framework HIGH; specific exclusion numbers MEDIUM (reviews, not re-derived); Jaffe correction outstanding |
| Methods | HIGH | Analytical + measurement methods anchored to primary literature; statistics conventions MEDIUM |
| Pitfalls | HIGH | Experimental systematics and screening traps primary-verified; model-independence-breakdown reasoning MEDIUM |

**Overall confidence:** MEDIUM-HIGH. The method and toolchain are settled; the residual risk is conceptual (model-independence scope) and numeric-reproduction (exact published values), both addressed by early phases.

### Gaps to Address
- **Model-independence faithfulness:** which of chameleon/symmetron/dilaton the parametrization represents, and where it fails — resolve in Phase 1, not deferrable.
- **Chamber-geometry systematic on a model-independent statement:** unquantified in the literature; assess by explicit geometry-variation runs in Phase 3.
- **Jaffe 2017 Author Correction (2023):** obtain and apply before using Jaffe numbers as a benchmark.
- **Near-future noise budget:** which projected apparatus defines the reach scenario (open contract question) — decide entering Phase 5.
- **Vacuum quality / residual-gas screening:** qualitatively discussed, not parametrized; may bound achievable reach.

## Sources

### Primary (HIGH)
- Burrage & Sakstein, *Tests of Chameleon Gravity*, Living Rev. Relativity 21, 1 (2018), arXiv:1709.09071 — convention/parametrization + full constraint landscape.
- Elder et al., *Chameleon Dark Energy and Atom Interferometry*, PRD 94, 044051 (2016), arXiv:1603.06587 — reference forward model, chamber geometry, ~20% correction, $\xi$ factors. [~20% independently verified]
- Briddon & Burrage, *SELCIE*, JCAP 12 (2021) 043, arXiv:2110.11917 — primary FEM solver; sub-% benchmark [independently verified].
- Lévy et al., *femtoscope*, PRD 106, 124021 (2022), arXiv:2209.07226 — cross-check solver, unbounded domains, native symmetron.
- Hamilton et al., Science 349, 849 (2015), arXiv:1502.03888 — validation anchor 1.
- Khoury & Weltman (2004); Hinterbichler & Khoury, PRL 104, 231301 (2010), arXiv:1001.4525 — chameleon/symmetron mechanisms.

### Secondary (MEDIUM)
- Jaffe et al., Nat. Phys. 13, 938 (2017), arXiv:1612.05171 — validation anchor 2 [check 2023 Author Correction].
- Sabulsky et al., PRL 123, 061102 (2019), arXiv:1812.08244 — validation anchor 3, symmetron.
- Chiow & Yu, PRD 101, 083501 (2020), arXiv:1911.00441 — closed-form symmetron acceleration.
- Haslinger et al., *Attractive force on atoms due to blackbody radiation*, Nature Physics 14, 257 (2018), arXiv:1704.03577 — Pitfall 2 [independently verified: $T^4$ AC-Stark].
- Brax, Burrage et al., *Compendium of Chameleon Constraints*, arXiv:1609.01192 — standardized planes / cross-check.
- Burrage, Copeland & Hinds, PRD 91, 042004 (2015), arXiv:1408.1409 — enabling theory proposal.

### Tertiary (LOW)
- Banks, Carlton, Elder, Hird & McCabe, *Searching for screened scalar forces with long-baseline atom interferometers*, arXiv:2511.09750 (2025) — near-future reach methodology (~1–1.5 orders improvement, shot-noise-limited) [existence + scope independently verified; solver/statistics specifics need the published PRD].
- Complementary non-AI bounds (Eöt-Wash, qBounce, Casimir/Cannex, MICROSCOPE, Yin et al. 2024 levitated symmetron) — context, verify per use.

---

_Research analysis completed: 2026-07-24_
_Ready for research plan: yes_

```yaml
# --- ROADMAP INPUT (machine-readable, consumed by gpd-roadmapper) ---
synthesis_meta:
  project_title: "Precision Gravimetry Reach for Screened Dark-Energy Fields"
  synthesis_date: "2026-07-24"
  input_files: [METHODS.md, PRIOR-WORK.md, COMPUTATIONAL.md, PITFALLS.md]
  input_quality: {METHODS: good, PRIOR-WORK: good, COMPUTATIONAL: good, PITFALLS: good}

conventions:
  unit_system: "natural (field theory) + SI (interferometer/noise budget)"
  metric_signature: "mostly_plus"
  coupling_convention: "beta = M_Pl/M (reduced M_Pl = (8 pi G)^-1/2); A(phi)=e^{phi/M}"
  renormalization_scheme: "N/A (classical field profile)"
  potential_convention: "chameleon V=Lambda^{4+n}/phi^n, n>0, Lambda=2.4 meV (DE); symmetron V=-1/2 mu^2 phi^2 + 1/4 lambda phi^4"

methods_ranked:
  - name: "SELCIE FEM + Newton/Picard (field profile, Layer 1)"
    regime: "chamber+source geometry; production bounds; axisymmetric preferred (2D)"
    confidence: HIGH
    cost: "O(N)-O(N^2) sparse solve per parameter point; seconds-minutes (2D), up to ~1h (3D)"
    complements: "femtoscope (unbounded domains, symmetron); 1D shooting (fast scans)"
  - name: "1D spherical shooting (scipy solve_bvp)"
    regime: "fast parameter scans; geometry subdominant; first-pass contours"
    confidence: HIGH
    cost: "negligible per point"
    complements: "2D/3D FEM for final bounds"
  - name: "femtoscope FEM (Sfepy, cross-check)"
    regime: "symmetron; unbounded-domain idealizations; independent validation"
    confidence: HIGH
    cost: "comparable to SELCIE"
    complements: "SELCIE (chameleon, real finite chamber)"
  - name: "Gauss-Seidel relaxation (uniform grid, Elder 2016)"
    regime: "validation reproduction of the reference bound"
    confidence: MEDIUM
    cost: "many sweeps, stiffness-limited; minutes-hours"
    complements: "FEM (preferred for production)"
  - name: "Acceleration noise + systematics budget"
    regime: "systematics-limited reach; per-geometry"
    confidence: HIGH
    cost: "cheap, independent of Layer 1"
    complements: "frequentist/marginalized Layer-3 forecast"

phase_suggestions:
  - name: "Theory framework and model-independence scoping"
    goal: "Define a_phi parametrization and state which screening regimes it faithfully represents."
    methods: ["1D spherical shooting (scipy solve_bvp)"]
    depends_on: []
    needs_research: true
    risk: HIGH
    pitfalls: ["pitfall-1-model-independence"]
  - name: "Field-profile solver setup and benchmarking"
    goal: "Stand up SELCIE (+femtoscope) and reproduce analytic + Elder-2016 chamber benchmarks."
    methods: ["SELCIE FEM + Newton/Picard (field profile, Layer 1)", "femtoscope FEM (Sfepy, cross-check)"]
    depends_on: ["Theory framework and model-independence scoping"]
    needs_research: false
    risk: MEDIUM
    pitfalls: ["pitfall-5-chamber-boundary", "pitfall-6-nonlinear-superposition"]
  - name: "Berkeley-bound recovery (validation gate)"
    goal: "Recover published Hamilton/Jaffe/Sabulsky exclusion curves with one pipeline within tolerance."
    methods: ["SELCIE FEM + Newton/Picard (field profile, Layer 1)", "Gauss-Seidel relaxation (uniform grid, Elder 2016)"]
    depends_on: ["Field-profile solver setup and benchmarking", "Theory framework and model-independence scoping"]
    needs_research: false
    risk: MEDIUM
    pitfalls: ["pitfall-4-atom-screening", "pitfall-7-newtonian-confound"]
  - name: "Noise-and-systematics budget"
    goal: "Build per-geometry acceleration sensitivity with all dominant systematics."
    methods: ["Acceleration noise + systematics budget"]
    depends_on: []
    needs_research: true
    risk: MEDIUM
    pitfalls: ["pitfall-2-blackbody", "pitfall-3-shot-noise-only"]
  - name: "Reach/exclusion forecast"
    goal: "Produce current + near-future reach curves continuous with the validated bound."
    methods: ["1D spherical shooting (scipy solve_bvp)", "SELCIE FEM + Newton/Picard (field profile, Layer 1)", "Acceleration noise + systematics budget"]
    depends_on: ["Berkeley-bound recovery (validation gate)", "Noise-and-systematics budget"]
    needs_research: false
    risk: MEDIUM
    pitfalls: ["pitfall-1-model-independence", "pitfall-3-shot-noise-only", "pitfall-4-atom-screening"]

critical_benchmarks:
  - quantity: "Elder-2016 chamber acceleration (Hamilton geometry, 1.83 cm from 0.95 cm sphere)"
    value: "~5.5 micrometer/s^2; ~20% correction vs spherical analytic"
    source: "Elder et al. 2016, arXiv:1603.06587"
    confidence: MEDIUM
  - quantity: "Chameleon geometry factor xi (n=1, Lambda=2.4 meV)"
    value: "0.55 (sphere), 0.68 (infinite cylinder)"
    source: "Elder et al. 2016; Burrage & Sakstein 2018"
    confidence: HIGH
  - quantity: "Jaffe 2017 achieved anomalous-acceleration sensitivity"
    value: "a_phi <~ 1e-6 g (design floor <~1e-8 g)"
    source: "Jaffe et al. 2017, arXiv:1612.05171 (check 2023 Author Correction)"
    confidence: MEDIUM
  - quantity: "Extended chameleon exclusion (n=1, Lambda=2.4 meV)"
    value: "M <~ 1e-5 M_Pl excluded"
    source: "Elder et al. 2016, arXiv:1603.06587"
    confidence: MEDIUM
  - quantity: "SELCIE solver benchmark accuracy"
    value: "sub-percent agreement vs analytic solutions"
    source: "Briddon & Burrage 2021, arXiv:2110.11917 (independently verified)"
    confidence: HIGH

open_questions:
  - question: "Which screening-model limits (chameleon/symmetron/dilaton) can a single model-independent a_phi parametrization faithfully represent, and where does it break down?"
    priority: HIGH
    blocks_phase: "Theory framework and model-independence scoping"
  - question: "What systematic uncertainty does chamber-geometry choice impose on a model-independent reach statement?"
    priority: HIGH
    blocks_phase: "Berkeley-bound recovery (validation gate)"
  - question: "Which near-future atom-interferometer noise budget defines the projected-reach scenario?"
    priority: MEDIUM
    blocks_phase: "Reach/exclusion forecast"
  - question: "Does the Jaffe 2017 Author Correction (2023) change the benchmark numbers?"
    priority: MEDIUM
    blocks_phase: "Berkeley-bound recovery (validation gate)"
  - question: "How does vacuum quality / residual-gas density limit achievable reach?"
    priority: LOW
    blocks_phase: "none"

contradictions_unresolved:
  - claim_a: "A model-independent (coupling-vs-range) parametrization is a valid headline method for the reach forecast."
    claim_b: "A single-axis model-independent reach is physically meaningless in the screened regime; report per-model native planes."
    source_a: "METHODS.md (Recommended Methods; Burrage-Sakstein-style parametrization)"
    source_b: "PITFALLS.md Pitfall 1"
    investigation_needed: "Phase 1: delimit the unscreened regime where the parametrization is rigorous and map chameleon/symmetron to native planes elsewhere. Reconcilable in principle (both agree it holds only unscreened), but the faithful mapping and its breakdown boundary are genuinely unestablished in the literature and must be derived; flagged for user judgment per supervised autonomy."
```
