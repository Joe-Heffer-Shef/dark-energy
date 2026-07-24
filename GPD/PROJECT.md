# Precision Gravimetry Reach for Screened Dark-Energy Fields

## What This Is

A sensitivity-forecast project in gravitational/dark-energy phenomenology and precision atomic metrology. It asks what region of *screened dark-energy* scalar-field parameter space precision atom-interferometric gravimetry can exclude, using a model-independent parametrization of the anomalous acceleration such a field induces on an unscreened atomic test mass inside a vacuum chamber. The expected deliverable is a set of validated exclusion/reach curves (and the accompanying forecasting framework), suitable for a phenomenology paper.

## Core Research Question

What region of screened dark-energy scalar parameter space can current and near-future precision atom-interferometric gravimetry exclude, using a model-independent parametrization of the induced anomalous acceleration?

## Scoping Contract Summary

### Contract Coverage

- **Recover a known bound (claim-recover):** the forecasting framework reproduces at least one published Berkeley atom-interferometry exclusion curve within a stated tolerance when fed that experiment's source-mass/chamber/atom configuration. This is the decisive smoking-gun validation.
- **Forecast reach (claim-reach):** the model-independent framework yields exclusion/reach curves over screened dark-energy parameter space for current and near-future atom interferometers, continuous with the validated bound in the current-technology limit.
- **Acceptance signals:** `deliv-validation-plot` (reproduced published curve overlaid on the framework output within tolerance); `deliv-reach-plot` (current + near-future reach curves with existing bounds for context).
- **False progress to reject:** a reach curve built on idealized/assumed interferometer sensitivity not tied to a real noise budget; "validation" from qualitative agreement without reproducing the published bound within tolerance.

### User Guidance To Preserve

- **User-stated observables:** anomalous (fifth-force) acceleration on an unscreened single-atom test mass inside a vacuum chamber; the reach/exclusion region in the effective coupling–screening parameter plane.
- **User-stated deliverables:** exclusion/reach plots; the decisive output is the reach plot validated by recovering a published bound.
- **Must-have references / prior outputs:** Berkeley atom-interferometry searches (Hamilton 2015, Jaffe 2017, Sabulsky 2019) as recovery benchmarks; Burrage & Sakstein 2018 (Living Reviews) as the parametrization framework.
- **Stop / rethink conditions:** stop if the framework cannot reproduce any published Berkeley bound in its own limit; stop if the "model-independent" parametrization silently requires chameleon-specific screening assumptions presented as universal.

### Scope Boundaries

**In scope**

- Model-independent parametrization of the anomalous acceleration a screened dark-energy scalar induces on an unscreened single-atom test mass in a vacuum-chamber atom interferometer
- Sensitivity/reach forecast producing exclusion curves for current and near-future cold-atom interferometers
- Validation by recovering at least one published Berkeley atom-interferometry exclusion bound in the appropriate limit

**Out of scope**

- Direct detection of uniform cosmological vacuum density via its Newtonian tidal acceleration (signal is ~15+ orders of magnitude below reach — null by construction)
- Casimir vacuum-energy weighing (Archimedes-type) and QCD/electroweak condensate weak-equivalence-principle tests
- Local dark-matter overdensity, stream, or ultralight wave dark-matter searches

### Active Anchor Registry

- **Ref-hamilton-2015** — Hamilton et al., Science 349, 849 (2015), arXiv:1502.03888
  - Why it matters: first atom-interferometry constraint on chameleon dark energy; primary recovery-validation target
  - Carry forward: planning, execution, verification
  - Required action: read, compare, cite
- **Ref-jaffe-2017** — Jaffe et al., Nature Physics 13, 938 (2017), arXiv:1612.05171
  - Why it matters: improved atom-interferometry screened-field bound with a source mass inside the vacuum chamber
  - Carry forward: planning, execution, verification
  - Required action: read, compare, cite
- **Ref-sabulsky-2019** — Sabulsky et al., Phys. Rev. Lett. 123, 061102 (2019), arXiv:1812.08244
  - Why it matters: atom-interferometry constraint on chameleon and symmetron dark energy; recovery-validation cross-check
  - Carry forward: planning, execution, verification
  - Required action: read, compare, cite
- **Ref-burrage-sakstein-2018** — Burrage & Sakstein, Living Rev. Relativity 21, 1 (2018), arXiv:1709.09071
  - Why it matters: canonical screened-fifth-force and atom-interferometry parametrization reference
  - Carry forward: planning, execution, verification
  - Required action: read, use, cite

### Carry-Forward Inputs

- None confirmed yet (fresh project — no prior internal runs)
- Crucial external inputs: published Berkeley exclusion curves (recovery target); Burrage & Sakstein parametrization

### Skeptical Review

- **Weakest anchor:** model-independence of screening — the parametrization may not faithfully map onto both chameleon and symmetron limits.
- **Unvalidated assumptions:** the near-future atom-interferometer noise budget is achievable as projected.
- **Competing explanation:** an apparent anomalous acceleration could be a systematic (patch potentials, magnetic gradients, blackbody/AC-Stark shifts) rather than a screened field — the forecast must respect real systematics.
- **Disconfirming observation:** framework cannot reproduce any published Berkeley exclusion curve in its own limit; matching data requires chameleon-specific assumptions, breaking claimed model-independence.
- **False progress to reject:** reach curve on idealized sensitivity; qualitative-only "recovery" of a published bound.

### Open Contract Questions

- Which screening-model limits (chameleon, symmetron, dilaton) can the model-independent parametrization faithfully represent, and where does it break down?
- Which near-future atom-interferometer noise budget should define the projected-reach scenario?

## Research Questions

### Answered

(None yet — investigate to answer)

### Active

- [ ] Can a model-independent screened-fifth-force parametrization reproduce a published Berkeley exclusion curve in the appropriate limit?
- [ ] What is the projected reach of near-future atom interferometry over the screened dark-energy parameter space?
- [ ] Over which screening-model limits (chameleon/symmetron/dilaton) is the parametrization faithful, and where does it fail?

### Out of Scope

- Direct local detection of uniform $\rho_\Lambda$ — sub-reach by ~15+ orders of magnitude (null by construction)
- Casimir-energy weighing and condensate WEP tests — different mechanism/apparatus
- Dark-matter (overdensity/stream/ultralight-wave) searches — different target

## Research Context

### Physical System

An unscreened cold-atom test mass in a high-vacuum interferometer chamber containing a macroscopic source mass. A light, matter-coupled dark-energy scalar (screened in dense matter) would exert a source-and-geometry-dependent anomalous acceleration on the atom, measurable as a phase shift.

### Theoretical Framework

Screened modified-gravity / dynamical dark energy (scalar-tensor); effective screened-fifth-force phenomenology (Burrage–Sakstein parametrization); atom-interferometry metrology and noise modeling.

### Key Parameters and Scales

| Parameter | Symbol | Regime | Notes |
| --------- | ------ | ------ | ----- |
| Matter coupling strength | $\beta$ (or effective coupling) | to be scanned | Sets fifth-force amplitude before screening |
| Screening / thin-shell suppression | (model-dependent factor) | environment-dependent | The crux of "model-independence"; depends on source mass, chamber, atom |
| Induced anomalous acceleration | $a_\phi$ | $\lesssim 10^{-11}$–$10^{-12}\,g$ target | Compared against interferometer sensitivity |
| Interferometer sensitivity | $\delta a$ | current vs near-future | Must be tied to a real noise budget |

### Known Results

- Hamilton et al. 2015; Jaffe et al. 2017; Sabulsky et al. 2019 — published atom-interferometry exclusion regions for chameleon/symmetron dark energy
- Burrage & Sakstein 2018 — review and parametrization of screened fifth forces and their laboratory tests

### What Is New

A model-independent (screening-agnostic) reach forecast spanning current and near-future atom interferometry, explicitly delimiting which screening-model regimes the parametrization can represent — rather than a single-model (e.g. chameleon-only) constraint.

### Target Venue

To be determined (candidate: Physical Review D phenomenology, or a precision-metrology venue). Decide near write-up.

### Computational Environment

To be determined during Phase 1 (expected: local workstation; numerical field-profile / sensitivity computations in Python).

## Notation and Conventions

Conventions are **not** established yet — `GPD/CONVENTIONS.md` will be created during the staged roadmap/conventions step of full initialization (after the roadmap). This project was initialized in full mode; conventions are pending, not skipped.
Add `GPD/NOTATION_GLOSSARY.md` later only if the project needs a dedicated symbol glossary.

## Unit System

To be fixed in `GPD/CONVENTIONS.md`. Likely mixed: SI for the metrology/noise budget; natural units where convenient for the field theory. Screening and acceleration comparisons must be dimensionally explicit.

## Requirements

See `GPD/REQUIREMENTS.md` for the detailed requirements specification.

Key requirement categories: DERV (derivation), CALC (calculation), SIMU (simulation), VALD (validation)

## Key References

- Hamilton et al., Science 349, 849 (2015), arXiv:1502.03888 — recovery benchmark (must-read)
- Jaffe et al., Nature Physics 13, 938 (2017), arXiv:1612.05171 — recovery benchmark (must-read)
- Sabulsky et al., Phys. Rev. Lett. 123, 061102 (2019), arXiv:1812.08244 — recovery benchmark (must-read)
- Burrage & Sakstein, Living Rev. Relativity 21, 1 (2018), arXiv:1709.09071 — parametrization framework (must-read)

## Constraints

- **Correctness gate**: the framework must recover a published bound before any new reach is claimed — Why: a forecast that cannot reproduce a known result is untrustworthy.
- **Grounded sensitivity**: reach must derive from a realistic noise-and-systematics budget — Why: idealized sensitivity produces misleading reach.
- **Model-limit honesty**: state explicitly which screening models the parametrization represents — Why: "model-independent" screening is in tension with potential-dependent screening.

## Key Decisions

| Decision | Rationale | Outcome |
| -------- | --------- | ------- |
| Target = cosmological dark-energy vacuum via a screened matter-coupled scalar | Direct uniform-$\rho_\Lambda$ detection is sub-reach by ~15+ orders of magnitude; the physics content lives in matter-coupled screened fields | — Adopted |
| Model-independent parametrization (not a single potential) | User wants screening-agnostic constraints, not one specific model | — Adopted |
| Instrument = atom interferometry | Strongest approach for unscreened test masses; matches Berkeley benchmarks | — Adopted |
| Validation = recover ≥1 published Berkeley exclusion curve | Decisive smoking-gun correctness check | — Adopted |

Full log: `GPD/DECISIONS.md`

---

_Last updated: 2026-07-24 after project initialization (full mode, scope approved)_
