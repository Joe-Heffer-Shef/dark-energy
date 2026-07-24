# Roadmap: Precision Gravimetry Reach for Screened Dark-Energy Fields

## Overview

This project forecasts what region of screened dark-energy scalar parameter space precision atom-interferometric gravimetry can exclude, using a model-independent parametrization of the anomalous acceleration such a field induces on an unscreened single-atom test mass. The five phases follow a strict physics-dependency chain: a theory-framework phase resolves the model-independence-vs-screening tension and fixes the parametrization (Phase 1); a benchmarked field-profile solver is stood up (Phase 2); the pipeline recovers a published Berkeley exclusion curve as the decisive correctness gate (Phase 3); a grounded noise-and-systematics budget sets achievable sensitivity (Phase 4, largely parallel to 2-3); and the validated forward model plus grounded sensitivity are combined into current and near-future reach curves (Phase 5). No new reach is claimed until the validation gate passes. Authored in shallow mode: Phase 1 is fully detailed; Phases 2-5 are stubs fleshed out on demand via `/gpd:plan-phase N`.

## Contract Overview

| Contract Item | Advanced By Phase(s) | Status |
| ------------- | -------------------- | ------ |
| claim-recover (reproduce a published Berkeley exclusion curve within tolerance) | Phase 3 | Planned |
| claim-reach (current + near-future reach continuous with the validated bound) | Phase 1 (framework), Phase 5 (delivery) | Planned |
| deliv-validation-plot (`GPD/results/validation-recovered-bound.pdf`) | Phase 3 | Planned |
| deliv-reach-plot (`GPD/results/reach-forecast.pdf`) | Phase 5 | Planned |
| Ref-burrage-sakstein-2018 (arXiv:1709.09071) — parametrization framework | Phase 1 | Planned |
| Ref-hamilton-2015 (arXiv:1502.03888) — recovery benchmark | Phase 3 | Planned |
| Ref-jaffe-2017 (arXiv:1612.05171) — recovery benchmark | Phase 3 | Planned |
| Ref-sabulsky-2019 (arXiv:1812.08244) — recovery benchmark / symmetron cross-check | Phase 3 | Planned |
| fp-qualitative-recovery (reject qualitative-only "recovery") | Phase 3 | Watched |
| fp-idealized-sensitivity (reject reach on idealized sensitivity) | Phase 4, Phase 5 | Watched |

## Phases

- [ ] **Phase 1: Theory framework and model-independence scoping** - The $a_\phi$ parametrization is derived and its regime of faithful validity explicitly delimited.
- [ ] **Phase 2: Field-profile solver setup and benchmarking** - A validated screened-scalar FEM field-profile solver reproduces the analytic and Elder-2016 chamber benchmarks.
- [ ] **Phase 3: Berkeley-bound recovery (validation gate)** - The end-to-end pipeline recovers a published Berkeley exclusion curve within a stated tolerance.
- [ ] **Phase 4: Noise-and-systematics budget** - A realistic per-geometry acceleration-sensitivity budget with all dominant systematics is constructed.
- [ ] **Phase 5: Reach/exclusion forecast** - Current and near-future reach curves are produced, continuous with the validated bound.

## Phase Details

### Phase 1: Theory framework and model-independence scoping

**Goal:** The model-independent parametrization of the induced anomalous acceleration $a_\phi$ (effective coupling + range/screening scale) is derived, and the regimes it faithfully represents are explicitly delimited — resolving the model-independence-vs-screening tension before any forecast is attempted.
**Depends on:** Nothing (entry point).
**Requirements:** DERV-01
**Contract Coverage:**
- Advances: claim-reach (establishes the model-independent framework that the reach forecast rests on).
- Deliverables: parametrization of $a_\phi$ with explicit regime-validity statement (derivation note; foundational input to deliv-reach-plot).
- Anchor coverage: Ref-burrage-sakstein-2018 (arXiv:1709.09071) — read, use, cite as the canonical screened-fifth-force parametrization.
- Forbidden proxies: a single-axis "model-independent" reach axis silently extended into the screened regime must be rejected here (this is the fp precursor to fp-idealized/overclaimed reach and the project's stated stop condition).
**Success Criteria** (what must be TRUE):

1. The induced acceleration is written explicitly as $a_\phi = -(Q/M_{\rm Pl})\nabla\phi$ with screening charge $Q = \lambda_A\beta$, coupling $\beta = M_{\rm Pl}/M$, and range/screening scale identified; every term is dimensionally consistent and $a_\phi$ is expressible in units of $g$.
2. The parametrization reduces analytically to the exact unscreened Yukawa fifth-force limit ($F \sim (Q_1 Q_2/4\pi M_{\rm Pl}^2)\,e^{-mr}/r^2$) as screening $\to 0$, and to the symmetron closed form (Chiow & Yu 2020) in the symmetron limit — both limits verified.
3. An explicit validity-regime statement is produced: the single-axis coupling-vs-range parametrization is rigorous only in the unscreened regime; chameleon and symmetron are mapped to their native planes; the breakdown boundary (where atom/source/chamber screening compete) is identified. This directly implements the "model-limit honesty" constraint and the stop condition.
4. A convention lock is recorded for the field-theory sector (reduced $M_{\rm Pl} = (8\pi G)^{-1/2}$, $\beta = M_{\rm Pl}/M$, chameleon $V=\Lambda^{4+n}/\phi^n$ with $\Lambda=2.4$ meV, mostly-plus signature, $\lambda_A$ for the shell factor) so all downstream phases inherit consistent notation.

**Plans:** TBD (run plan-phase 1 to break down)

Plans:

- [ ] TBD (run plan-phase 1 to break down)

### Phase 2: Field-profile solver setup and benchmarking

**Goal:** A validated screened-scalar FEM field-profile solver (SELCIE primary, femtoscope cross-check) is stood up on the real chamber+source geometry and reproduces the sub-percent analytic thin-shell benchmark and the Elder-2016 ~20% chamber-geometry correction.
**Objectives:** SIMU-01
**Contract Coverage:** Advances claim-recover (trusted forward model prerequisite). Anchors: Elder et al. 2016 (arXiv:1603.06587), SELCIE (arXiv:2110.11917). Watched forbidden proxy: solver "works" without reproducing the Elder chamber correction.
**Plans:** 0 plans

- [ ] TBD (run plan-phase 2 to break down)

### Phase 3: Berkeley-bound recovery (validation gate)

**Goal:** The end-to-end pipeline (field profile → acceleration → exclusion) recovers at least one published Berkeley exclusion curve (Hamilton 2015 / Jaffe 2017 / Sabulsky 2019) within a stated tolerance — the decisive correctness gate before any new reach is claimed.
**Objectives:** VALD-01
**Contract Coverage:** Advances claim-recover; produces deliv-validation-plot (`GPD/results/validation-recovered-bound.pdf`). Anchors: Ref-hamilton-2015, Ref-jaffe-2017, Ref-sabulsky-2019 (read, compare, cite). Forbidden proxy: fp-qualitative-recovery (qualitative agreement without tolerance-level reproduction).
**Plans:** 0 plans

- [ ] TBD (run plan-phase 3 to break down)

### Phase 4: Noise-and-systematics budget

**Goal:** A realistic per-geometry atom-interferometer noise-and-systematics budget — blackbody-radiation attractive force, vibration, Coriolis, gravity-gradient, patch-potential terms — is constructed, defining the achievable acceleration sensitivity $\delta a$.
**Objectives:** CALC-01
**Contract Coverage:** Advances claim-reach (grounded sensitivity). Anchors: Haslinger et al. 2018 (Nat. Phys. 14, 257); Berkeley achieved $\delta a$. Forbidden proxy: fp-idealized-sensitivity (idealized/shot-noise-only sensitivity not tied to a real budget). Largely independent of Phases 2-3 — may run in parallel.
**Plans:** 0 plans

- [ ] TBD (run plan-phase 4 to break down)

### Phase 5: Reach/exclusion forecast

**Goal:** Current and near-future exclusion/reach curves over screened dark-energy parameter space are produced, continuous with the validated bound in the current-technology limit, in each model's native plane (chameleon, symmetron) plus the explicitly scoped model-independent plane.
**Objectives:** PHENO-01
**Contract Coverage:** Advances claim-reach; produces deliv-reach-plot (`GPD/results/reach-forecast.pdf`). Anchor: continuity with VALD-01; near-future budget (candidate arXiv:2511.09750). Forbidden proxies: fp-idealized-sensitivity and reach discontinuous with the validated bound.
**Plans:** 0 plans

- [ ] TBD (run plan-phase 5 to break down)

## Phase Dependencies

| Phase | Depends On | Enables | Critical Path? |
|-------|-----------|---------|:-:|
| 1 - Theory framework & model-independence scoping | — | 2, 3 | Yes |
| 2 - Field-profile solver setup & benchmarking | 1 | 3 | Yes |
| 3 - Berkeley-bound recovery (validation gate) | 1, 2 | 5 | Yes |
| 4 - Noise-and-systematics budget | — | 5 | No (parallel with 2-3) |
| 5 - Reach/exclusion forecast | 3, 4 | — | Yes |

**Critical path:** 1 → 2 → 3 → 5 (4 sequential steps, minimum duration).
**Parallelizable:** Phase 4 (noise budget) is independent of the field-theory/solver chain and can run concurrently with Phases 2-3. Parameter scans within Phases 3 and 5 are embarrassingly parallel (one PDE solve per grid point; warm-start via continuation).

## Risk Register

| Phase | Top Risk | Probability | Impact | Mitigation |
|-------|---------|:-:|:-:|-----------|
| 1 | "Model-independent" axis cannot faithfully represent both chameleon and symmetron in the screened regime | HIGH | HIGH | Scope the single-axis claim to the unscreened regime; report per-model native planes; make the breakdown boundary an explicit Phase 1 success criterion. Stop/rethink if the parametrization silently requires chameleon-specific assumptions presented as universal. |
| 2 | SELCIE legacy environment (FEniCS 2019.1.0 / Python 3.8) fails to install; thin-shell mesh stiffness stalls the solve | MEDIUM | HIGH | Container/conda pin early; log-variable + graded mesh + Dirichlet wall BC; femtoscope fallback/cross-check. Backtrack if neither code reproduces the Elder ~20% correction. |
| 3 | Pipeline cannot reproduce any published Berkeley curve within tolerance | MEDIUM | HIGH | This is the contract stop condition — halt and revisit Phase 1/2 assumptions rather than proceed. Obtain and apply the Jaffe 2017 (2023) Author Correction before using Jaffe numbers. |
| 4 | Blackbody-radiation force ($\propto T^4$) or unmodeled systematic mimics the signal at the sensitivity floor | MEDIUM | MEDIUM | Include blackbody term as a function of measured source temperature (Haslinger 2018); anchor forecast to achieved $\delta a$, not shot-noise-only. Reject idealized-sensitivity reach. |
| 5 | Near-future noise budget unavailable or over-optimistic; reach discontinuous with validated bound | MEDIUM | MEDIUM | Anchor near-future scenario to a real published budget (candidate arXiv:2511.09750); enforce continuity check against VALD-01 as an acceptance test. |

## Backtracking Triggers

- **Phase 1 (stop/rethink):** If the "model-independent" parametrization silently requires chameleon-specific screening assumptions presented as universal, halt and re-scope — the deliverable's central claim is invalid regardless of downstream numerical quality.
- **Phase 3 (contract stop condition):** If the end-to-end pipeline cannot reproduce any published Berkeley exclusion curve in its own limit within the stated tolerance, halt; no new reach may be claimed. Revisit Phase 1 (parametrization/limits) and Phase 2 (solver/geometry) before proceeding.
- **Phase 5:** If the reach curve is discontinuous with — or does not reduce to — the validated bound in the current-technology limit, debug the pipeline before publishing any reach claim. Reject any reach built on idealized sensitivity.

## Progress

**Execution Order:**
Phases execute in numeric order: 1 → 2 → 3 → 4 → 5 (Phase 4 may overlap 2-3 under parallel scheduling).

| Phase                                              | Plans Complete | Status      | Completed |
| -------------------------------------------------- | -------------- | ----------- | --------- |
| 1. Theory framework & model-independence scoping   | 0/TBD          | Ready to plan | -       |
| 2. Field-profile solver setup & benchmarking       | 0/TBD          | Not started | -         |
| 3. Berkeley-bound recovery (validation gate)       | 0/TBD          | Not started | -         |
| 4. Noise-and-systematics budget                    | 0/TBD          | Not started | -         |
| 5. Reach/exclusion forecast                        | 0/TBD          | Not started | -         |
