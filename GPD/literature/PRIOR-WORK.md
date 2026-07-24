# Prior Work: Laboratory Tests of Screened Dark-Energy Scalar Fields via Atom Interferometry

**Surveyed:** 2026-07-24
**Domain:** Screened modified gravity / dynamical dark energy (scalar-tensor); precision atom-interferometric fifth-force searches
**Confidence:** MEDIUM (theoretical framework and paper identities HIGH; specific exclusion-region numbers MEDIUM — cross-checked against reviews but not re-derived from primary PDFs, which failed to render text)

> **Scope note.** This survey targets the "known results" dimension: published exclusion regions and
> established constraints on chameleon, symmetron, and dilaton screened scalars from atom interferometry
> and complementary precision-force experiments. The project's own aim — a *model-independent*
> parametrization of the induced anomalous acceleration — is addressed under Open Questions, because the
> existing literature is overwhelmingly *model-specific*. Out-of-scope items (uniform-ρ_Λ Newtonian
> detection, Casimir/Archimedes weighing, WEP condensate tests, dark-matter searches) are excluded except
> where they set complementary force bounds.

---

## Convention / Parametrization Baseline (fix these before any calculation)

These are the conventions used by the Berkeley experiments and the Burrage–Sakstein review; adopt them so
the validation anchor (recovering a published exclusion curve) is unambiguous. Units: particle-physics
natural units (ħ = c = 1), reduced Planck mass M_pl = (8πG)^{-1/2} ≈ 2.4 × 10^18 GeV. Metric signature
(−,+,+,+); scalar couples to matter via a conformal (Jordan-frame) metric g̃_μν = A²(φ) g_μν.

| Quantity | Standard symbol | Definition / value | Notes |
| --- | --- | --- | --- |
| Chameleon potential | V(φ) = Λ^{4+n} / φ^n | runaway inverse power-law (n>0) | Also written V = Λ⁴(1 + Λⁿ/φⁿ); the additive Λ⁴ sets the dark-energy density |
| Dark-energy scale | Λ | Λ ≈ 2.4 meV = 2.4 × 10⁻³ eV when tuned to cosmic acceleration | The "self-tuned" value; experiments quote reach relative to this Λ_DE |
| Potential index | n | integer (n = 1 canonical; n = −4, 2, ... studied) | Sets density-dependence of chameleon mass |
| Matter coupling (mass form) | M | A(φ) = exp(φ/M); force ∝ M⁻² | M ~ M_pl ⇒ gravitational-strength fifth force |
| Matter coupling (dimensionless) | β | β = M_pl / M (β ≡ M_pl dlnA/dφ) | β ~ 1 ⇒ gravitational strength; β ≫ 1 strongly coupled |
| Symmetron potential | V(φ) = −½ μ² φ² + ¼ λ φ⁴ | μ = tachyonic mass, λ = self-coupling | Z₂-symmetric; symmetry restored at high density |
| Symmetron coupling | A(φ) = 1 + φ²/(2 M_s²) | M_s = coupling mass scale | Coupling ∝ φ, so it vanishes in symmetric (screened) phase |
| Symmetron critical density | ρ_⋆ = μ² M_s² | symmetry-breaking threshold | ρ > ρ_⋆ ⇒ field sits at φ = 0, decoupled (screened) |
| Screening factor (chamber geometry) | ξ | ξ = 0.55 (sphere), 0.68 (∞ cylinder) for n=1, Λ=2.4 meV | Geometric factor in the in-vacuum field profile (Elder et al. 2016) |
| Anomalous acceleration | a_φ | source/geometry-dependent extra acceleration on unscreened atom | The observable; quoted in units of g = 9.81 m/s² |

**Screening physics (the crux).** In high density the field acquires a large effective mass (chameleon)
or sits at the decoupled symmetric minimum (symmetron), so a macroscopic bulk test mass is *screened*:
only a thin outer shell sources the field ("thin-shell" suppression). A single atom has too little mass to
self-screen, so it remains *unscreened* and probes the near-full scalar gradient. Atom interferometry
exploits exactly this: replace a bulk probe with individual atoms to defeat the screening that lets these
theories evade classical torsion-balance/planetary tests. This is the founding logic of Burrage, Copeland &
Hinds (2015).

---

## Key Results

| Result | Expression / Value | Conditions | Source | Year | Confidence |
| --- | --- | --- | --- | --- | --- |
| First AI dark-energy bound | Excludes chameleons with M ≲ 10⁻⁴ M_pl (large β), later refined | Λ = 2.4 meV, n = 1; Cs atoms + Al sphere in UHV | Hamilton et al., *Science* 349, 849 (2015), arXiv:1502.03888 | 2015 | MEDIUM |
| Corrected/extended chameleon exclusion | Excludes M ≲ 10⁻⁵ M_pl (n=1); closes much of remaining window up to M ~ M_pl | Λ = 2.4 meV, n = 1; numerical relaxation field profile | Elder et al., *PRD* 94, 044051 (2016), arXiv:1603.06587 | 2016 | MEDIUM |
| Anomalous-acceleration sensitivity | a_φ ≲ ~10⁻⁶ g (Berkeley 2017); design floor ≲ 10⁻⁸ g | freely-falling Cs, in-vacuum 0.19 kg source mass | Jaffe et al., *Nat. Phys.* 13, 938 (2017), arXiv:1612.05171 | 2017 | MEDIUM |
| Chameleon+symmetron improvement ×100 | Improves chameleon & symmetron limits by >2 orders of magnitude | in-vacuum miniature source mass | Jaffe et al. (2017) | 2017 | HIGH (claim), MEDIUM (numeric) |
| Dedicated dark-energy AI apparatus | Stringent joint limits on chameleon and symmetron free params | ~1.25× sensitivity over prior; optimized source geometry | Sabulsky et al., *PRL* 123, 061102 (2019), arXiv:1812.08244 | 2019 | MEDIUM |
| ξ geometry factor | ξ = 0.55 (sphere), 0.68 (cylinder), n=1 | analytic/numeric in-chamber profile | Elder et al. (2016); Burrage & Sakstein (2018) | 2016–18 | HIGH |
| Chameleon closed to gravitational strength | For n=1, Λ=2.4 meV the "basic" DE chameleon is essentially fully excluded (β from ~1 up through strong coupling) by combined AI + torsion balance + neutron | requires Λ fixed to DE value | Burrage & Sakstein, *LRR* 21, 1 (2018), arXiv:1709.09071 | 2018 | MEDIUM |

**Reading the direction of the bound.** Two regimes bound the AI reach. Weak coupling (large M, small β)
gives a force too small to detect — the *upper* edge of the excluded region in β (lower edge in M). Strong
coupling (small M, large β) makes even the *atom* start to self-screen and screens the source more, again
weakening the signal — the other edge. Atom interferometry's power is that it fills the intermediate window
that torsion balances (screened bulk probes) cannot reach. Report exclusion *regions*, not single numbers.

---

## Foundational Work

### Khoury & Weltman (2004) — Chameleon fields / cosmology
**Key contribution:** Introduced the chameleon mechanism: a scalar whose mass grows with local matter
density, hiding a cosmological-range fifth force in dense environments. Defined the V = Λ^{4+n}/φⁿ +
conformal-coupling framework and the thin-shell screening of extended bodies.
**Method:** Density-dependent effective potential V_eff(φ) = V(φ) + ρ A(φ); minimize per environment.
**Limitations:** Purely classical field theory; quantum stability and radiative corrections (later shown to
push Λ near the DE scale) not addressed here.
**Relevance:** Defines the parameter space (M/β, Λ, n) every AI constraint is quoted in. arXiv:astro-ph/0309300 / 0309411.

### Hinterbichler & Khoury (2010) — Symmetron mechanism
**Key contribution:** Symmetron screening: a Z₂-symmetric scalar that restores symmetry (φ→0) and hence
decouples from matter above a critical density ρ_⋆ = μ²M_s². Distinct screening logic from the chameleon
(vanishing coupling, not diverging mass).
**Method:** Spontaneous-symmetry-breaking effective potential with density-dependent VEV.
**Limitations:** Predicts a "desert" of unconstrained (μ, M_s) between lab and astrophysical scales.
**Relevance:** Second of the two target models; symmetron acceleration has a qualitatively different
source/geometry dependence, essential for a model-independent parametrization. arXiv:1001.4525.

### Damour & Polyakov (1994) / environment-dependent dilaton
**Key contribution:** The (environmentally screened) dilaton — coupling function with a minimum toward which
the field is driven in dense regions (least-coupling principle). Third target screened scalar.
**Relevance:** Third model in "chameleon/symmetron/dilaton" trio; broadens the class the project's
model-independent acceleration parametrization must cover. (Brax, Burrage et al. developed dilaton lab
phenomenology, e.g. arXiv:1005.3735 and later.)

### Burrage, Copeland & Hinds (2015) — Probing Dark Energy with Atom Interferometry
**Key contribution:** The theory proposal that launched the whole program: showed that a single atom in
vacuum is unscreened and that AI can access the natural (Λ = 2.4 meV) chameleon parameter space where bulk
tests fail. Derived the atom-vs-sphere chameleon acceleration and the vacuum-chamber field profile.
**Method:** One-dimensional/spherical field-profile solution; scalar-charge argument for the atom.
**Limitations:** Idealized spherical geometry; superseded numerically by Elder et al. (2016) (~20% corrections).
**Relevance:** Provides the *forward model* a_φ(M, Λ, n; geometry) that the experiments invert.
arXiv:1408.1409, *Phys. Rev. D* 91, 042004 (2015).

### Elder, Khoury, Haslinger, Jaffe, Müller & Hamilton (2016) — Chameleon DE and Atom Interferometry
**Key contribution:** Numerical relaxation solution of the chameleon field on a realistic cylindrical
vacuum-chamber grid, including source-mass backreaction, off-center placement, and wall effects. Corrected
the Hamilton et al. (2015) analysis (chamber-size underestimate) and set the ξ = 0.55/0.68 factors.
**Method:** Uniform-grid nonlinear relaxation (Gauss–Seidel/Newton) for the static field equation.
**Limitations:** ~20% agreement with analytic estimate; specific to chameleon (not symmetron/dilaton).
**Relevance:** This is the reference *computational* method for the forward model; directly relevant to
reproducing the validation-anchor exclusion curve. arXiv:1603.06587, *PRD* 94, 044051 (2016).

---

## Recent Developments

| Paper | Authors | Year | Advance | Impact on Our Work |
| --- | --- | --- | --- | --- |
| Testing sub-gravitational forces on atoms from a miniature in-vacuum source mass, *Nat. Phys.* 13, 938 (arXiv:1612.05171) | Jaffe, Haslinger, Xu, Müller et al. | 2017 | In-vacuum 0.19 kg source; ×100 improvement on chameleon/symmetron; a_φ ≲ ~10⁻⁶ g | Primary validation anchor; defines achievable acceleration floor |
| Experiment to detect dark energy forces using atom interferometry, *PRL* 123, 061102 (arXiv:1812.08244) | Sabulsky, Dutta, Hinds, Elder, Burrage, Copeland | 2019 | Purpose-built DE apparatus; joint chameleon+symmetron limits | Second validation anchor; symmetron reach |
| Constraining symmetron dark energy using atom interferometry (*PRD* 101, 083501, arXiv:1911.00441) | Chiow & Yu | 2019/20 | Closed-form symmetron acceleration for realistic geometry; bridges lab↔astro "desert" | Analytic forward model for symmetron; model-independent-parametrization input |
| Compendium of Chameleon Constraints (arXiv:1609.01192) | Burrage, Copeland et al. | 2016 | Combined (M/β, Λ, n) exclusion across all lab+astro probes | Master map of what is already ruled out |
| Tests of Chameleon Gravity, *LRR* 21, 1 (arXiv:1709.09071) | Burrage & Sakstein | 2018 | Authoritative review; parameter conventions, all constraints, open windows | Convention source; landscape reference |
| Multiloop AI in microgravity (*PRD* 97, 044043) | Chiow & Yu | 2018 | Projected microgravity chameleon reach | Near-future reach context |
| Quantum-enhanced screened DE detection (*EPJC* 84, ...) (arXiv link via search) | (Berkeley/collab) | 2023 | Squeezing / entanglement to push a_φ floor | Near-future sensitivity gains |
| Experimental constraints on the symmetron field with a magnetically levitated force sensor, *Nat. Astron.* (2024) | Yin et al. | 2024 | Levitated force sensor symmetron bound (complementary, non-AI) | Independent cross-check of symmetron space |

---

## Complementary (non-AI) Precision-Force Constraints — the surrounding map

These bound the same scalars with *screened bulk probes*, so they occupy different (often stronger-coupling
or shorter-range) regions than AI. Essential for placing the AI curve in context.

| Method | Representative work | What it constrains | Relation to AI reach |
| --- | --- | --- | --- |
| Eöt-Wash torsion balance | Adelberger/Kapner et al.; Upadhye analyses | Yukawa & chameleon short-range forces; strong-coupling chameleon | Bulk test masses partially screen → weaker at the natural DE scale than AI |
| Neutron gravity resonance (qBounce) | Jenke, Cronenberg, Abele et al. (arXiv:1404.4099, 1902.08775) | Chameleon/symmetron via UCN energy shifts; neutron is unscreened | Complementary unscreened probe; different geometry/observable |
| Neutron interferometry | Lemmel et al. (arXiv:1502.06023), Li et al. | Chameleon coupling M | Independent unscreened bound |
| Casimir / Cannex | Almasi, Brax, Sedmik et al. (arXiv:1505.06331, 1712.00259) | Chameleon at μm plate separations | Short-range, strong-coupling region |
| Levitated microspheres / force sensors | Rider et al. (arXiv:1604.04908); Yin et al. (2024) | Symmetron / short-range fifth forces | Independent lab cross-check |
| MICROSCOPE (space accelerometers) | Pernot-Borràs et al. (arXiv:2102.00023) | Chameleon via electrostatic stiffness | Space-based, weak-coupling |
| Astrophysical (stellar, galactic, cluster lensing) | Burrage & Sakstein review; CLASH-VLT | Large-scale, small-β chameleon; symmetron high-mass | Opposite end of parameter space from lab |

**Takeaway for the project.** For the canonical n = 1, Λ = 2.4 meV chameleon, the combination of atom
interferometry (intermediate window), torsion balance/Casimir/neutron (strong coupling, short range), and
astrophysics (weak coupling) leaves essentially no viable region — the "basic" dark-energy chameleon is
excluded (Burrage & Sakstein 2018). Symmetrons retain an unconstrained "desert" between lab and
astrophysical scales, and non-n=1 / non-DE-tuned chameleons and dilatons keep open windows. This is
precisely where a *model-independent* AI reach statement adds value.

---

## Known Limiting Cases (validation targets)

| Limit | Known Result | Source | Verified by |
| --- | --- | --- | --- |
| M → M_pl (β → 1) | Fifth force → gravitational strength; a_φ ~ Newtonian scale | Khoury–Weltman; Burrage et al. 2015 | AI experiments (excluded region edge) |
| M → 0 (β → ∞) | Atom self-screens; signal *decreases* (thin shell on the atom) | Elder et al. 2016 | Sets strong-coupling edge of exclusion |
| n = 1, Λ = 2.4 meV | ξ = 0.55 (sphere) / 0.68 (cylinder); a_φ forward-model benchmark | Elder et al. 2016 | **Primary numerical anchor** |
| ρ → ρ_⋆ (symmetron) | Coupling → 0; force vanishes above critical density | Hinterbichler–Khoury 2010 | Chiow & Yu 2020 closed form |
| Unscreened point mass | a_φ = 2β²/M_pl² · (ρ-sourced ∇φ) → recovers Yukawa-like far field | Burrage & Sakstein 2018 | Analytic cross-check |
| Uniform density (no source contrast) | No anomalous acceleration (gradient vanishes) | general | Consistency check; note this is the out-of-scope uniform-ρ_Λ case |

---

## Open Questions

1. **Model-independent parametrization of the anomalous acceleration — the project's core gap.** Published
   constraints are almost entirely reported *per model* (chameleon-(M,Λ,n), symmetron-(μ,λ,M_s), dilaton).
   A parametrization of a_φ purely in terms of source geometry, density contrast, and an effective
   scalar-charge/range — decoupled from a specific potential — is not standard in the literature. Chiow & Yu
   (2020) and the "screened fifth force" formalism in Burrage & Sakstein (2018) are the closest starting
   points. Whether a single model-independent reach curve can be defined without hidden model assumptions is
   genuinely open.

2. **Symmetron "desert."** A range of (μ, M_s) between lab and astrophysical sensitivity is unconstrained
   (Burrage & Sakstein 2018; Hinterbichler–Khoury 2010). Can near-future AI gravimetry reach into it?

3. **Non-canonical chameleons and dilatons.** n ≠ 1 (including n < 0), non-DE-tuned Λ, and environment-
   dependent dilatons retain viable windows. The reach of AI outside the canonical n=1 case is
   under-explored.

4. **Forward-model geometry dependence.** The exclusion curve depends strongly on chamber geometry,
   source placement, backreaction, and wall boundary conditions (Elder et al. 2016 found ~20% shifts). The
   systematic uncertainty this imposes on any *model-independent* statement is not quantified in the literature.

5. **Vacuum quality / residual-gas screening.** The field profile depends on chamber pressure (residual gas
   density sets an effective screening). How this limits the achievable reach is discussed qualitatively but
   not fully parametrized.

6. **Consistency of the two Berkeley anchors + ESA/Sabulsky apparatus.** Do Hamilton (2015, corrected),
   Jaffe (2017), and Sabulsky (2019) exclusion curves stitch together consistently under one forward model?
   Reproducing all three with a single pipeline is the decisive validation.

---

## Notation Conventions in the Literature

| Quantity | Standard symbol(s) | Variations | Recommended choice | Reason |
| --- | --- | --- | --- | --- |
| Matter coupling | M (mass) or β (dimensionless) | β = M_pl/M; some use g or 1/M_c | Report both; primary axis β | β makes gravitational strength (β~1) transparent; matches review figures |
| Planck mass | M_pl reduced = (8πG)⁻¹/² | some use M_Pl = G⁻¹/² (non-reduced) | reduced M_pl | Matches chameleon literature; factor √(8π) pitfall otherwise |
| Dark-energy scale | Λ | Λ_0, Λ_DE, Λ_c | Λ, fixed 2.4 meV for DE | Standard; state explicitly since some quote Λ_c ≥ 4.6 meV variants |
| Potential index | n | some flip sign (Λ^{4+n}/φⁿ vs Λ⁴(φ/Λ)⁻ⁿ) | V = Λ^{4+n}/φⁿ, n>0 | Berkeley/Elder convention |
| Acceleration | a_φ | a, δg, Δa | a_φ in units of g | Experiments quote reach in g |
| Symmetron scales | μ, λ, M_s | M_symm, M for M_s | μ, λ, M_s | Hinterbichler–Khoury convention |

**Convention hazard flagged:** reduced vs non-reduced Planck mass differs by √(8π) ≈ 5.0. Several papers
quote M/M_pl bounds; confirm which M_pl before comparing curves. Also verify whether a paper's V(φ)
includes the additive Λ⁴ (affects background but not the gradient/force).

---

## Sources

- Hamilton, Jaffe, Haslinger, Simmons, Müller, Khoury, *Atom-interferometry constraints on dark energy*, **Science 349, 849 (2015)**, arXiv:1502.03888 — first AI dark-energy exclusion (validation anchor 1). https://arxiv.org/abs/1502.03888
- Jaffe, Haslinger, Xu, Hamilton, Upadhye, Elder, Khoury, Müller, *Testing sub-gravitational forces on atoms from a miniature in-vacuum source mass*, **Nat. Phys. 13, 938 (2017)**, arXiv:1612.05171 — ×100 improvement, a_φ floor (validation anchor 2). https://arxiv.org/abs/1612.05171
- Sabulsky, Dutta, Hinds, Elder, Burrage, Copeland, *Experiment to detect dark energy forces using atom interferometry*, **PRL 123, 061102 (2019)**, arXiv:1812.08244 — dedicated DE apparatus, chameleon+symmetron (validation anchor 3). https://arxiv.org/abs/1812.08244
- Burrage & Sakstein, *Tests of chameleon gravity*, **Living Rev. Relativity 21, 1 (2018)**, arXiv:1709.09071 — parametrization + full constraint landscape (primary review / convention source). https://arxiv.org/abs/1709.09071
- Burrage, Copeland & Hinds, *Probing dark energy with atom interferometry*, **PRD 91, 042004 (2015)**, arXiv:1408.1409 — the enabling theory proposal / forward model. https://arxiv.org/abs/1408.1409
- Elder, Khoury, Haslinger, Jaffe, Müller, Hamilton, *Chameleon dark energy and atom interferometry*, **PRD 94, 044051 (2016)**, arXiv:1603.06587 — realistic numerical field-profile forward model; ξ factors (computational reference). https://arxiv.org/abs/1603.06587
- Chiow & Yu, *Constraining symmetron dark energy using atom interferometry*, **PRD 101, 083501 (2020)**, arXiv:1911.00441 — closed-form symmetron acceleration, lab↔astro bridge. https://arxiv.org/abs/1911.00441
- Burrage, Copeland et al., *A compendium of chameleon constraints*, arXiv:1609.01192 — combined lab+astro exclusion map. https://arxiv.org/abs/1609.01192
- Khoury & Weltman, *Chameleon fields / Chameleon cosmology*, PRL 93, 171104 & PRD 69, 044026 (2004), arXiv:astro-ph/0309300, 0309411 — chameleon mechanism (foundational).
- Hinterbichler & Khoury, *Symmetron fields*, PRL 104, 231301 (2010), arXiv:1001.4525 — symmetron mechanism (foundational).
- Pernot-Borràs et al., *Constraints on chameleon gravity from MICROSCOPE accelerometers*, arXiv:2102.00023 — complementary space-based bound. https://arxiv.org/abs/2102.00023
- Yin et al., *Experimental constraints on the symmetron field with a magnetically levitated force sensor*, **Nat. Astron. (2024)** — complementary lab symmetron bound. https://www.nature.com/articles/s41550-024-02465-8
- qBounce: Jenke/Cronenberg/Abele et al., arXiv:1404.4099, 1902.08775; neutron interferometry Lemmel et al. arXiv:1502.06023 — complementary unscreened-neutron constraints.
