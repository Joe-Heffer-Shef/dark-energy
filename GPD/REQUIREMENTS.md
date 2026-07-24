# Requirements: Precision Gravimetry Reach for Screened Dark-Energy Fields

**Defined:** 2026-07-24
**Core Research Question:** What region of screened dark-energy scalar parameter space can current and near-future precision atom-interferometric gravimetry exclude, using a model-independent parametrization of the induced anomalous acceleration?

## Primary Requirements

Requirements for the main research deliverable. Each maps to exactly one roadmap phase.

### Derivations

- [ ] **DERV-01**: Parametrize the induced anomalous acceleration $a_\phi$ on an unscreened atom (coupling + range/screening scale), and state explicitly which regimes the parametrization faithfully represents (unscreened Yukawa limit; chameleon and symmetron native planes) and where it breaks down. Resolve the model-independence-vs-screening tension before any forecast.

### Simulations

- [ ] **SIMU-01**: Stand up and benchmark a validated screened-scalar FEM field-profile solver (SELCIE primary, femtoscope cross-check) on the real chamber+source geometry, reproducing the sub-percent analytic thin-shell benchmark and the Elder-2016 ~20% chamber-geometry correction.

### Calculations

- [ ] **CALC-01**: Construct a realistic per-geometry atom-interferometer noise-and-systematics budget — including the blackbody-radiation attractive force (fifth-force mimic), vibration, Coriolis, gravity-gradient, and patch-potential terms — defining the achievable acceleration sensitivity $\delta a$.

### Validations

- [ ] **VALD-01**: Recover at least one published Berkeley atom-interferometry exclusion curve (Hamilton 2015 / Jaffe 2017 / Sabulsky 2019) within a stated tolerance using the end-to-end pipeline (field profile → acceleration → exclusion). Decisive validation gate — no new reach is claimed before this passes.

### Phenomenology

- [ ] **PHENO-01**: Produce current and near-future exclusion/reach curves over screened dark-energy parameter space, continuous with the validated bound in the current-technology limit, presented in each model's native plane (chameleon, symmetron) plus the explicitly scoped model-independent plane.

## Follow-up Requirements

Deferred to future work or a follow-up paper. Tracked but not in the current roadmap.

### Extended Models

- **EXTD-01**: Extend the forecast to dilaton and non-canonical ($n\ne1$, non-DE-tuned $\Lambda$) chameleon windows.
- **EXTD-02**: Include Vainshtein/galileon (derivative-screened) models — different screening mechanism.

### Instrumentation

- **INST-01**: Extend beyond atom interferometry to superconducting-gravimeter and levitated-optomechanics reach comparisons.

## Out of Scope

Explicitly excluded. Documented to prevent scope creep.

| Topic | Reason |
| ----- | ------ |
| Direct detection of uniform cosmological $\rho_\Lambda$ via Newtonian tidal pull | Signal ~15+ orders of magnitude below achievable sensitivity — null by construction |
| Casimir vacuum-energy weighing (Archimedes-type) | Different mechanism and apparatus |
| QCD/electroweak condensate weak-equivalence-principle tests | Different mechanism (does vacuum condensate energy gravitate like rest mass) |
| Dark-matter overdensity / stream / ultralight wave-DM searches | Different physical target |
| Vainshtein/galileon derivative screening | Deferred to follow-up (EXTD-02) |

## Accuracy and Validation Criteria

Standards that results must meet before being considered complete.

| Requirement | Accuracy Target | Validation Method |
| ----------- | --------------- | ----------------- |
| DERV-01 | Exact analytic limits recovered | Unscreened Yukawa limit; symmetron closed form (Chiow & Yu 2020); dimensional consistency |
| SIMU-01 | Sub-percent vs analytic; reproduce Elder-2016 ~20% correction | Cross-code (SELCIE ↔ femtoscope); mesh-convergence study |
| CALC-01 | Each systematic quantified with stated uncertainty; budget systematics-limited (not shot-noise-only) | Comparison to Berkeley achieved $\delta a$; blackbody term vs Haslinger 2018 |
| VALD-01 | Reproduced exclusion boundary within stated tolerance across published parameter range | Direct overlay on published Hamilton/Jaffe/Sabulsky curves |
| PHENO-01 | Reach curve coincides with recovered bound in current-tech limit; physical monotonic scaling | Continuity check against VALD-01; internal consistency |

## Contract Coverage

Make the scoping contract visible in requirement form so planning does not drift.

| Requirement | Decisive Output / Deliverable | Anchor / Benchmark / Reference | Prior Inputs / Baselines | False Progress To Reject |
| ----------- | ----------------------------- | ------------------------------ | ------------------------ | ------------------------ |
| DERV-01 | Parametrization of $a_\phi$ + regime-validity statement | Burrage & Sakstein 2018 (arXiv:1709.09071) | None (fresh) | A single-axis "model-independent" reach silently valid in the screened regime |
| SIMU-01 | Benchmarked field-profile solver | Elder et al. 2016 (arXiv:1603.06587); SELCIE arXiv:2110.11917 | None (fresh) | Solver "works" without reproducing the Elder chamber correction |
| CALC-01 | Per-geometry $\delta a$ noise budget | Haslinger et al. 2018 (Nat. Phys. 14, 257); Berkeley achieved $\delta a$ | None (fresh) | Idealized/shot-noise-only sensitivity not tied to a real budget |
| VALD-01 | `deliv-validation-plot` (recovered published curve) | Hamilton 2015, Jaffe 2017, Sabulsky 2019 | None (fresh) | Qualitative-only agreement without tolerance-level reproduction |
| PHENO-01 | `deliv-reach-plot` (current + near-future reach) | Continuity with VALD-01; arXiv:2511.09750 (near-future) | Validated pipeline from VALD-01 | Reach curve discontinuous with / not reducing to the validated bound |

## Traceability

Which phases cover which requirements. Updated during roadmap creation.

| Requirement | Phase | Status |
| ----------- | ----- | ------ |
| DERV-01 | Phase 1: Theory framework & model-independence scoping | Ready to plan |
| SIMU-01 | Phase 2: Field-profile solver setup & benchmarking | Pending |
| VALD-01 | Phase 3: Berkeley-bound recovery (validation gate) | Pending |
| CALC-01 | Phase 4: Noise-and-systematics budget | Pending |
| PHENO-01 | Phase 5: Reach/exclusion forecast | Pending |

**Coverage:**

- Primary requirements: 5 total
- Mapped to phases: 5
- Unmapped: 0

---

_Requirements defined: 2026-07-24_
_Last updated: 2026-07-24 after roadmap creation (5 phases, 5/5 requirements mapped)_
