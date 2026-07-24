# Precision Gravimetry Reach for Screened Dark-Energy Fields

A sensitivity-forecast project in gravitational/dark-energy phenomenology and precision
atomic metrology. It asks **what region of screened dark-energy scalar-field parameter
space precision atom-interferometric gravimetry can exclude**, using a model-independent
parametrization of the anomalous acceleration such a field induces on an unscreened
single-atom test mass inside a vacuum chamber.

The deliverable is a set of validated exclusion/reach curves — plus the forecasting
framework that produces them — suitable for a phenomenology paper.

## Core research question

What region of screened dark-energy scalar parameter space can current and near-future
precision atom-interferometric gravimetry exclude, using a model-independent
parametrization of the induced anomalous acceleration?

## Approach

A light, matter-coupled dark-energy scalar (screened in dense matter) would exert a
source- and geometry-dependent anomalous acceleration $a_\phi$ on an unscreened cold-atom
test mass in a vacuum interferometer chamber, measurable as a phase shift. This project:

1. Fixes a model-independent parametrization of $a_\phi$ and delimits where it is faithful.
2. Stands up a benchmarked screened-scalar field-profile solver on realistic geometry.
3. **Recovers a published Berkeley exclusion curve within tolerance** — the decisive
   correctness gate before any new reach is claimed.
4. Builds a grounded noise-and-systematics budget for achievable sensitivity.
5. Combines the validated forward model with the sensitivity budget into current and
   near-future reach curves.

No new reach is claimed until the validation gate (step 3) passes.

## Research phases

The work follows a strict physics-dependency chain (critical path: 1 → 2 → 3 → 5;
Phase 4 runs in parallel with 2–3).

| Phase | Goal | Status |
| ----- | ---- | ------ |
| 1. Theory framework & model-independence scoping | Derive the $a_\phi$ parametrization and delimit its regime of validity | Ready to plan |
| 2. Field-profile solver setup & benchmarking | Validated FEM screened-scalar solver reproducing analytic + Elder-2016 chamber benchmarks | Not started |
| 3. Berkeley-bound recovery (validation gate) | Reproduce a published Berkeley exclusion curve within tolerance | Not started |
| 4. Noise-and-systematics budget | Realistic per-geometry acceleration-sensitivity budget | Not started |
| 5. Reach/exclusion forecast | Current + near-future reach curves, continuous with the validated bound | Not started |

See [`GPD/ROADMAP.md`](GPD/ROADMAP.md) for full phase details, dependencies, and the risk register.

## Key references

Recovery benchmarks and the parametrization framework:

- Hamilton et al., *Science* **349**, 849 (2015), [arXiv:1502.03888](https://arxiv.org/abs/1502.03888) — first atom-interferometry chameleon constraint; primary recovery target
- Jaffe et al., *Nature Physics* **13**, 938 (2017), [arXiv:1612.05171](https://arxiv.org/abs/1612.05171) — in-chamber source-mass bound
- Sabulsky et al., *Phys. Rev. Lett.* **123**, 061102 (2019), [arXiv:1812.08244](https://arxiv.org/abs/1812.08244) — chameleon + symmetron cross-check
- Burrage & Sakstein, *Living Rev. Relativity* **21**, 1 (2018), [arXiv:1709.09071](https://arxiv.org/abs/1709.09071) — screened-fifth-force parametrization

## Repository layout

```
.
├── GPD/                    # Research project managed by the Get Physics Done framework
│   ├── PROJECT.md          # Scope, contract, research questions, key decisions
│   ├── ROADMAP.md          # Five-phase plan, dependencies, risk register
│   ├── REQUIREMENTS.md     # Requirements specification (DERV/CALC/SIMU/VALD)
│   ├── CONVENTIONS.md      # Notation and unit conventions
│   ├── STATE.md            # Current research position and progress
│   └── literature/         # Literature survey (methods, prior work, pitfalls, summary)
├── .mcp.json               # GPD MCP server configuration
└── .claude/                # Claude Code project configuration
```

## Workflow

This project is managed with the Get Physics Done (GPD) framework running under
[Claude Code](https://claude.com/claude-code). Research is driven through
`/gpd:*` commands — e.g. `/gpd:plan-phase 1` to break a phase into an executable plan,
`/gpd:execute-phase` to run it, and `/gpd:verify-work` to check results against the
project's contract. Run `/gpd:progress` to see the current position and the suggested next
action.

## Scope boundaries

**In scope:** model-independent parametrization of the screened anomalous acceleration on
an unscreened atom; reach forecast for current and near-future cold-atom interferometers;
validation by recovering a published Berkeley bound.

**Out of scope:** direct detection of uniform cosmological vacuum density (sub-reach by
~15+ orders of magnitude); Casimir vacuum-energy weighing and condensate WEP tests;
dark-matter (overdensity/stream/ultralight-wave) searches.
