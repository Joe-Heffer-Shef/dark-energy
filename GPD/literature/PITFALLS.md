# Known Pitfalls Research

**Domain:** Screened dark-energy fifth-force searches with atom-interferometric gravimetry (chameleon / symmetron scalars)
**Researched:** 2026-07-24
**Confidence:** HIGH for experimental systematics and screening-calculation traps (primary literature verified); MEDIUM for the exact model-independence-mapping claims (partly reasoned from theory structure, sources confirm the parametrizations but not a single "reach breaks down" statement).

> **Scope note:** This file captures pitfalls SPECIFIC to model-independent reach forecasts for screened scalars probed by atom interferometry. Generic numerical-PDE and precision-metrology hygiene is assumed. The three emphasized areas are (1) the model-independence-vs-screening tension, (2) systematics that mimic/mask a fifth force, and (3) errors mapping a field profile to a measured atomic acceleration.

## Critical Pitfalls

### Pitfall 1: Treating "model-independent" screening reach as a single-axis exclusion

**What goes wrong:**
A reach curve is drawn in a generic Yukawa-force plane (coupling strength α vs range λ, or a single "fifth-force strength") and presented as constraining *screened* dark energy. Screening is intrinsically nonlinear and potential-dependent: the effective coupling an atom feels depends on the local density, the source geometry, the chamber size, and the field's self-interaction — not on one universal number. A curve that is genuinely model-independent only in the *unscreened linear* regime gets extrapolated into the screened regime where it has no meaning.

**Why it happens:**
The Damour–Polyakov {m(a), β(a)} parametrization (mass and coupling along the *cosmological* attractor) is genuinely model-independent for background cosmology, so people assume an analogous single parametrization exists for the lab. It does not: in the lab the field is set by local density and boundary geometry, not the cosmological attractor. Chameleons screen by growing their mass in dense regions (thin-shell); symmetrons screen by driving β → 0 above a threshold density. These two limits do not collapse onto one coupling axis, and the mapping is potential-shape-dependent (V = Λ^{4+n}φ^{-n} vs V = -½μ²φ² + ¼λφ⁴).

**How to avoid:**
Quote reach in the native parameter plane of each model separately: chameleon in (Λ or M, n, β) — conventionally the (Λ, β) plane at fixed n — and symmetron in (μ, λ, M) or equivalent (mass scale, coupling scale, SSB density). State explicitly the density/geometry the bound assumes. If a "model-independent" statement is desired, restrict it to the regime where neither the source nor the atom screens, and label it as such. Cross-check against the *Compendium of Chameleon Constraints* (Burrage & Sakstein / Brax et al., arXiv:1609.01192) which standardizes the planes.

**Warning signs:**
A single reach curve claimed to cover "both chameleon and symmetron"; a bound quoted without stating source geometry or chamber size; sensitivity that does not turn over at large coupling (real screened bounds close off — see Pitfall 6).

**Phase to address:**
Theory-framework / parametrization phase (before any forecast). This is the project's central conceptual tension (project_context item a).

---

### Pitfall 2: Blackbody-radiation force mimicking the dark-energy signal

**What goes wrong:**
A temperature difference between the source mass and its surroundings produces a real, attractive acceleration of the atoms toward the warmer/cooler body via the gradient of the blackbody AC-Stark shift. This force points toward the source mass and scales with its presence — exactly like a chameleon/symmetron fifth force — so it biases or fakes the signal.

**Why it happens:**
The same Berkeley group that runs the experiment discovered and measured this effect (Haslinger, Jaffe, et al., "Attractive force on atoms due to blackbody radiation," Nature Physics 14, 257, 2018). Ground-state alkali atoms have positive static polarizability, so they are drawn up the blackbody intensity gradient toward a temperature-anomalous object. The acceleration is of the same order as the fifth-force sensitivity target, so it is not negligible.

**How to avoid:**
Include the blackbody force explicitly in the systematics budget as a function of source-mass temperature offset; stabilize and *measure* the source-mass temperature; model the AC-Stark gradient from the measured polarizability. Reverse the source-mass thermal state or null it as a diagnostic.

**Warning signs:**
A residual acceleration that correlates with source-mass temperature, ambient temperature drift, or time-of-day; a signal that persists when the gravitational configuration is nulled but a thermal gradient remains.

**Phase to address:**
Systematics / noise-budget phase; must be in the forecast, not bolted on afterward.

---

### Pitfall 3: Idealized (shot-noise-only) sensitivity presented as achievable reach

**What goes wrong:**
Reach is computed from δa = 1/(k_eff T² √(N·t)) with ideal contrast, ideal interrogation time T, and ideal large-momentum-transfer order, ignoring vibration, wavefront aberration, Coriolis, contrast loss, and systematic floors. The forecast then claims orders of magnitude beyond what any real apparatus has delivered.

**Why it happens:**
The shot-noise formula is clean and T² scaling is seductive; it is tempting to extrapolate T and momentum-transfer order without the accompanying contrast loss (finite cloud expansion, spontaneous emission, mirror wavefront quality). Real published bounds (Hamilton 2015, Jaffe 2017, Sabulsky 2019) are systematics- or vibration-limited, not shot-noise-limited.

**How to avoid:**
Anchor every forecast to a real noise budget: quote the achieved δa of the reference experiments and scale from there with justified, individually-capped improvement factors. Separate statistics-limited from systematics-limited regimes. Require the decisive validation (recovering the published Berkeley exclusion curve) *before* projecting any new reach.

**Warning signs:**
A forecast whose sensitivity keeps improving with T with no floor; reach that exceeds the reference experiment by >10× with no corresponding systematic-reduction argument; no vibration/Coriolis term in the budget.

**Phase to address:**
Noise-budget / forecast phase; gated behind the Berkeley-curve recovery validation.

---

### Pitfall 4: Getting the test-particle (atom) screening wrong

**What goes wrong:**
The whole sensitivity of atom interferometry to chameleons rests on the atom being *unscreened*: individual atoms/nucleons are too small to develop a thin shell, so they couple with full β. If the calculation instead treats the atom (or the atomic cloud, or a nucleon) as screened, the predicted signal collapses by orders of magnitude and the reach is silently destroyed. Conversely, at *large* coupling the atom *does* begin to screen (nucleon-level thin shell) and sensitivity saturates — ignoring this over-states reach at high β.

**Why it happens:**
"Screening" is applied uniformly to all bodies out of habit. But screening is a competition between an object's Newtonian potential and the field's ambient value; a single atom's self-potential is tiny, so it is unscreened over most of parameter space — until β is large enough that even a nucleon develops a shell.

**How to avoid:**
Compute the thin-shell condition separately for the source mass, the chamber walls, the atomic cloud, and the individual atom/nucleon. Keep the atom unscreened where the thin-shell parameter says so, and include the atomic/nucleon-screening turnover at large β. Follow the treatment in Burrage & Sakstein (Living Reviews, arXiv:1709.09071) and the Compendium (arXiv:1609.01192).

**Warning signs:**
Reach curve with no high-coupling cutoff; sensitivity independent of β over an implausibly wide range; predicted signal that does not match Hamilton/Sabulsky when their parameters are plugged in.

**Phase to address:**
Screening-charge / field-profile phase; verified against published constraint contours.

---

### Pitfall 5: Ignoring vacuum-chamber geometry and boundary conditions in the field profile

**What goes wrong:**
The chameleon field profile is computed around the source mass as if in infinite vacuum, ignoring that the *chamber walls* set the background field value and the field reaches its density-determined minimum inside the wall material. The chamber size sets the field's ambient value (the field rolls to the value where it would minimize the effective potential at the vacuum density, capped by the largest available length scale). Getting this wrong misestimates both the background field and the gradient at the atom.

**Why it happens:**
The 1-D spherically-symmetric analytic treatment is convenient and was used in early work. Elder et al. (PRD 94, 044051; arXiv:1603.06587) solved the full 2-D problem (cylinder chamber, source-mass backreaction, off-center source, wall effects) and found ~20% deviation from the analytic estimate *for that specific setup* — small there, but geometry- and parameter-dependent and not a universal 20%.

**How to avoid:**
Solve the nonlinear PDE ∇²φ = V'(φ) + (β/M_Pl)ρ(x) on the actual chamber geometry with the wall density included, imposing the field pinned to its high-density minimum inside the walls (not a Neumann condition at the chamber lip). Use a validated solver — SELCIE (FEniCS-based FEM, Briddon et al., arXiv:2110.11917) or femtoscope — and confirm against the Elder benchmark before trusting new geometries.

**Warning signs:**
Field profile insensitive to chamber size; background field set by an ad-hoc value rather than by solving with the walls; results that do not reproduce Elder's 20% comparison for the Hamilton geometry.

**Phase to address:**
Field-profile computation phase; benchmark against Elder 2016.

---

### Pitfall 6: Nonlinear superposition error ("adding up" field contributions)

**What goes wrong:**
The field or force from chamber + source mass + atom is computed separately and summed. The chameleon/symmetron field equation is nonlinear (V'(φ) is nonlinear; symmetron has ρ-dependent effective mass sign), so contributions do **not** superpose. Linear superposition can give the wrong sign, wrong magnitude, and wrong distance-dependence.

**Why it happens:**
Newtonian-gravity and linear-Yukawa intuition carries over incorrectly. In the linear (unscreened) limit superposition is fine, which lulls one into using it in the screened regime where it fails.

**How to avoid:**
Always solve the full nonlinear boundary-value problem with all bodies present simultaneously. Only use superposition as a cross-check inside the verified-linear regime.

**Warning signs:**
Force computed as (source-only) + (chamber-only); a distance-dependence that matches a pure Yukawa when screening should distort it.

**Phase to address:**
Field-profile computation phase.

---

### Pitfall 7: Confounding the source mass's Newtonian gravity with the fifth force

**What goes wrong:**
The fifth force points toward the source mass and adds to its Newtonian attraction; an error in the source-mass position, density, or shape feeds directly into the extracted anomalous acceleration. A mis-modeled Newtonian gradient can fake or cancel a fifth force.

**Why it happens:**
The signal is literally "excess acceleration toward the source mass." Newtonian gravity is the dominant background (Sabulsky measured *horizontally* precisely to avoid the large vertical g). Any geometry/mass metrology error maps 1:1 onto the signal.

**How to avoid:**
Exploit the *different distance-dependence*: chameleon/symmetron forces have a distinct near/far profile from Newtonian 1/r². Use near-vs-far source-mass positions (differential measurement, as Hamilton/Sabulsky do) and precisely metrology the source mass. The fifth force also has a distinct dependence on source composition/geometry via screening.

**Warning signs:**
Extracted signal that tracks source-mass position error; Newtonian model residual comparable to the claimed sensitivity.

**Phase to address:**
Signal-extraction / systematics phase.

---

## Approximation Shortcuts

| Shortcut | Immediate Benefit | Long-term Cost | When Acceptable |
| --- | --- | --- | --- |
| 1-D spherical-symmetry analytic field profile | Fast, closed-form | Ignores chamber shape, off-center source, backreaction; error is setup-dependent (~20% for Hamilton geometry, unknown elsewhere) | Order-of-magnitude scoping only; never for a published exclusion |
| Linear superposition of field contributions | Trivial to compute | Wrong in screened regime (Pitfall 6) | Only in verified unscreened/linear regime |
| Shot-noise-limited sensitivity forecast | Clean T² scaling | Overstates reach by unknown factor; ignores systematics floor | Best-case ceiling estimate, clearly labeled; never as achievable reach |
| Point-particle atom (ignore cloud/wavepacket size vs field variation) | Simplifies force integral | Bias if field varies across cloud | When field scale ≫ cloud size (usually true, but check) |
| Single "model-independent" coupling axis | One plot | Physically meaningless in screened regime (Pitfall 1) | Only where nothing screens |

## Convention Traps

| Convention Issue | Common Mistake | Correct Approach |
| --- | --- | --- |
| Matter coupling normalization | Mixing β (dimensionless, A=e^{βφ/M_Pl}) with M (mass scale, coupling φ/M) across papers | Fix one; note β = M_Pl/M; state it explicitly |
| Potential scale | Confusing Λ (dark-energy scale, Λ≈2.4 meV for the DE chameleon) with M^{4+n} in V=M^{4+n}φ^{-n} | Convert explicitly; state n |
| Force vs acceleration factor | Dropping/adding a factor of 2 in a = (β/M_Pl)∇φ vs 2β² conventions | Derive from the action each time |
| Einstein vs Jordan frame | Reporting the atom acceleration in the wrong frame | Measured atomic acceleration is Einstein-frame; keep the conformal factor consistent |
| Symmetron coupling sign / SSB density | Using unbroken-phase (φ=0) coupling in a broken-phase region | Determine phase from local density vs μ²M² threshold first |

## Numerical Traps

| Trap | Symptoms | Prevention | When It Breaks |
| --- | --- | --- | --- |
| φ → negative during relaxation (V=Λ^{4+n}φ^{-n} singular / complex) | Solver diverges or NaNs; V' blows up | Enforce φ>0 (log-variable / positivity projection), Newton with line search | Steep potentials, large n, high density contrast |
| Thin-shell boundary layer under-resolved | Force too small; result grid-dependent | Adaptive/refined mesh in the shell (SELCIE FEM); convergence test in cell size | Thin shell ≪ source radius (deep screening) |
| Huge density contrast (walls vs vacuum, many orders of magnitude) | Poor/failed convergence | Nondimensionalize; multigrid or FEM with graded mesh | Realistic UHV vs solid wall |
| Symmetron solver stuck at φ=0 (symmetric phase) | Zero field everywhere, no force | Seed with symmetry-broken profile; check stability of solution | Near/above SSB threshold density |
| Wrong outer boundary condition (Neumann at chamber lip) | Background field wrong; force biased | Pin φ to high-density minimum inside wall material; enlarge domain into wall | Always relevant for lab geometry |

## Interpretation Mistakes

| Mistake | Risk | Prevention |
| --- | --- | --- |
| Quoting exclusion over a plane when only a corner was probed | Overstated constraint; wrong physics claim | Map the actually-probed region; shade the rest |
| Treating the atom as screened | Sensitivity destroyed silently | Compute atom/nucleon thin-shell separately (Pitfall 4) |
| Omitting large-β atomic-screening turnover | Reach overstated at strong coupling | Include nucleon-screening cutoff |
| Comparing to other experiments' bounds computed with different geometry/assumptions | Apples-to-oranges exclusion | Use standardized Compendium (arXiv:1609.01192) conventions |
| Ignoring systematic uncertainties in the final bound | Statistically indefensible reach | Systematics-limited error budget, not statistics-only |

## Publication Pitfalls

| Pitfall | Impact | Better Approach |
| --- | --- | --- |
| Claiming new reach without recovering the published Berkeley curve | Non-credible; likely a hidden factor error | Recover Hamilton/Jaffe/Sabulsky exclusion first (decisive validation) |
| Single-number "reach" with no geometry/density caveats | Misleads readers; not reproducible | State chamber, source, density, model plane for every bound |
| "Model-independent" headline that only holds unscreened | Overclaim; reviewers will catch it | Scope the claim to the unscreened regime explicitly |
| Not stating coupling/potential conventions | Irreproducible; wrong cross-comparisons | State β/M, Λ/M^{4+n}, n, frame up front |

## "Looks Correct But Is Not" Checklist

- [ ] **Reach curve:** Often missing the high-β atomic-screening turnover — verify the curve *closes* at strong coupling.
- [ ] **Field profile:** Often missing the chamber-wall boundary condition — verify φ is pinned to the wall's high-density minimum, not Neumann at the lip.
- [ ] **Systematics budget:** Often missing the blackbody attractive force — verify it is included as a function of source-mass temperature.
- [ ] **Signal extraction:** Often missing full nonlinear (non-superposed) solution — verify source+chamber+atom solved together.
- [ ] **Model-independence claim:** Often missing the "unscreened only" caveat — verify the claim is not extrapolated into the screened regime.
- [ ] **Newtonian background:** Often missing source-mass metrology error propagation — verify it is below the claimed sensitivity.

## Recovery Strategies

| Pitfall | Recovery Cost | Recovery Steps |
| --- | --- | --- |
| Single-axis "model-independent" reach | MEDIUM | Re-derive bounds in each model's native plane; re-label figures |
| Atom treated as screened | LOW | Recompute thin-shell for atom; sensitivity returns |
| Missing blackbody systematic | MEDIUM | Add thermal term to budget; may require re-forecast if it dominates |
| Chamber geometry ignored | HIGH | Re-solve full PDE with walls; re-benchmark against Elder |
| Superposition used in screened regime | HIGH | Re-solve nonlinear BVP with all bodies present |
| Shot-noise-only forecast | MEDIUM | Rebuild forecast from real noise budget; gate on Berkeley recovery |

## Pitfall-to-Phase Mapping

| Pitfall | Prevention Phase | Verification |
| --- | --- | --- |
| Model-independence breakdown (1) | Theory/parametrization | Bounds shown in native chameleon & symmetron planes with density/geometry stated |
| Blackbody-force mimic (2) | Systematics/noise budget | Thermal term present; source-mass temperature dependence modeled |
| Idealized sensitivity (3) | Forecast | Reproduces reference δa; systematics floor shown |
| Atom-screening error (4) | Screening-charge/field profile | Reach turns over at large β; matches published contours |
| Chamber geometry (5) | Field-profile computation | Reproduces Elder 2016 ~20% comparison |
| Nonlinear superposition (6) | Field-profile computation | All bodies solved simultaneously; superposition only in linear regime |
| Newtonian confound (7) | Signal extraction | Near/far differential; source metrology error < sensitivity |

## Sources

- Hamilton et al., "Atom-interferometry constraints on dark energy," Science 349, 849 (2015); arXiv:1502.03888 — reference experiment/exclusion to recover.
- Elder, Khoury, et al., "Chameleon dark energy and atom interferometry," Phys. Rev. D 94, 044051 (2016); arXiv:1603.06587 — full 2-D field-profile calculation, chamber/backreaction/off-center, ~20% vs analytic; benchmark for Pitfalls 5 & 6.
- Jaffe et al. (2017 microgravity / multiloop) — arXiv/Phys. Rev. D 97, 044043; freely-propagating configuration, systematics discussion.
- Sabulsky et al., "Experiment to detect dark energy forces using atom interferometry," Phys. Rev. Lett. 123, 061102 (2019); arXiv:1812.08244 — horizontal measurement, spherical Al mass, Rb; systematics treatment and second reference exclusion.
- Haslinger, Jaffe, et al., "Attractive force on atoms due to blackbody radiation," Nature Physics 14, 257 (2018) — the blackbody-force systematic (Pitfall 2). [magnitude/direction: MEDIUM confidence, full text not retrieved this pass; abstract-level anchor confirmed.]
- Burrage & Sakstein, "Tests of chameleon gravity," Living Reviews in Relativity 21, 1 (2018); arXiv:1709.09071 — screening theory, thin-shell, atom-unscreened argument, laboratory tests.
- Brax, Burrage, et al., "A Compendium of Chameleon Constraints," arXiv:1609.01192 — standardized constraint planes; convention reference (Pitfalls 1, 4, and Interpretation).
- Briddon et al., "SELCIE: A tool for investigating the chameleon field of arbitrary sources," arXiv:2110.11917 — FEniCS/FEM solver, arbitrary geometry (numerical traps).
- "Searching for screened scalar forces with long-baseline atom interferometers," arXiv:2511.09750 — recent forecast context (skim-level).

---

_Known pitfalls research for: screened dark-energy fifth-force searches with atom-interferometric gravimetry_
_Researched: 2026-07-24_
