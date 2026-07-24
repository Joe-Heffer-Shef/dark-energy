# Methods Research

**Domain:** Laboratory searches for screened dark-energy scalar fields with atom-interferometric gravimetry
**Researched:** 2026-07-24
**Confidence:** HIGH (analytical + measurement methods, anchored to primary literature); MEDIUM (specific software packages, statistical-forecast conventions)

> Scope note: this file covers the **Methods** dimension only (analytical field-profile methods,
> atom-interferometer measurement schemes, sensitivity/statistics, validation). Established results
> and the theory framework live in PRIOR-WORK.md; numerical software details in COMPUTATIONAL.md;
> failure modes in PITFALLS.md.

---

## Conventions and Notation (state before using any method)

- **Metric / units:** natural units $\hbar=c=1$ for field theory; SI for the interferometer phase. Reduced Planck mass $M_{\rm Pl}=(8\pi G)^{-1/2}$.
- **Chameleon:** potential $V(\phi)=\Lambda^{4+n}/\phi^{n}$ (runaway; $n>0$, or $n=-4$ etc.), matter coupling $e^{\beta\phi/M_{\rm Pl}}$, dimensionless coupling $\beta$. Dark-energy scale $\Lambda\simeq 2.4$ meV is the observationally motivated benchmark.
- **Symmetron:** $V(\phi)=-\tfrac12\mu^2\phi^2+\tfrac14\lambda\phi^4$, conformal coupling $\tfrac12(\phi/M_s)^2\rho$; parameters $(\mu,\lambda,M_s)$, or equivalently vacuum VEV, range, and critical density $\rho_*=\mu^2 M_s^2$.
- **Anomalous acceleration** on a test mass: $\vec a_\phi=-(Q/M_{\rm Pl})\nabla\phi$ (chameleon) with $Q=\lambda_{\rm test}\beta$ the screening-suppressed coupling; unscreened atom has $\lambda_{\rm atom}\approx1$.
- **Interferometer phase:** leading order $\Phi=k_{\rm eff}\,a\,T^2$ for a Mach–Zehnder $\pi/2$–$\pi$–$\pi/2$ sequence, effective wavevector $k_{\rm eff}$, pulse separation $T$. (Verified: standard light-pulse result; Coriolis term $\Delta\phi=2\,\vec\Omega\!\cdot(\vec v\times\vec k_{\rm eff})T^2$.)

Stating $\beta$ vs $Q$, and $\Lambda$ vs $M$ conventions explicitly is mandatory — the literature mixes them and this is the #1 source of reproduction error (see PITFALLS.md).

---

## Recommended Methods

### Analytical Methods

| Method | Purpose | Why Recommended |
| ------ | ------- | --------------- |
| **Effective-potential / field-profile solution** — solve $\nabla^2\phi=V_{\rm eff}'(\phi)=V'(\phi)+\rho\,\partial_\phi A(\phi)$ for the static profile in the chamber | Gives $\phi(\vec x)$ inside the vacuum region, from which $\nabla\phi$ and $\vec a_\phi$ follow | This is the governing equation for every screened model; all downstream observables derive from it. Both chameleon and symmetron reduce to it with different $V_{\rm eff}$. |
| **Thin-shell / screening-charge formalism** — assign each body an effective scalar charge $Q=\lambda\,\beta$, with thin-shell factor $\lambda=\Delta R/R\ll1$ for screened bodies, $\lambda\to1$ unscreened | Reduces the two-body force to $F\sim (Q_1 Q_2/4\pi M_{\rm Pl}^2)\,e^{-m r}/r^2$; makes the "why atoms not bulk matter" argument quantitative | Physically transparent, near-closed-form, and is the language of the Burrage–Sakstein review. Directly encodes the key experimental idea: atoms are unscreened probes. |
| **Model-independent parametrization (Burrage–Sakstein style)** — express the signal as an induced acceleration $a_\phi(\vec r)$ characterized by a coupling strength and a field range/screening scale, rather than committing to $(\Lambda,n,\beta)$ | Delivers the project's headline deliverable: reach curves that are not tied to one potential | Maximizes the reach of a "model-independent reach" study; lets a single measurement constrain chameleon, symmetron, dilaton, $f(R)$ simultaneously via mapping. |
| **Vacuum-chamber background-field solution** — for a chamber of size $L$, the chameleon reaches $\phi_{\rm bg}$ set by the *larger* of the potential-driven value $\phi(L)$ and the wall-controlled value; symmetron restores symmetry if $\rho_{\rm vac}<\rho_*$ | Fixes the asymptotic field the source-mass profile sits in — sets overall signal size | The chamber, not the cosmos, sets the boundary condition. Getting $\phi_{\rm bg}$ wrong rescales every predicted acceleration. |
| **1D spherical ODE approximation** — reduce the PDE to radial ODE assuming spherical symmetry, solve by matched asymptotics or shooting | Fast analytic/semi-analytic estimate of source-mass profile and force | Cheap, good for parameter scans and sanity checks; known to over/under-estimate vs full geometry (quantified by Elder 2016). |

**Regime of validity / mapping to deliverable:**
- Thin-shell formalism is valid when the field is deep in its high-density minimum inside the body and the shell is thin; it breaks in the crossover regime where atom, source, and chamber screening compete — exactly the parameter region where reach curves bend. Flag this explicitly (PITFALLS.md).
- Deliverable (1) "model-independent anomalous acceleration" = the parametrization row + the profile solution evaluated at the atom's trajectory.

### Numerical Methods

| Method | Purpose | When to Use |
| ------ | ------- | ----------- |
| **Nonlinear relaxation / Gauss–Seidel–Newton on a grid** (Elder et al. 2016 approach) | Solve the full 2D axisymmetric (cylindrical chamber + source mass) nonlinear PDE for $\phi$ | Whenever geometry matters — realistic cylindrical chamber, off-axis source, bore holes. This is the reference-grade method for recovering published Berkeley bounds. |
| **Shooting method for the 1D radial ODE** | Solve spherical-symmetry reduction with two-point boundary conditions ($\phi'\!(0)=0$, $\phi\to\phi_{\rm bg}$) | Fast scans over $(\Lambda,n,\beta)$ or $(\mu,\lambda,M_s)$; generate first-pass exclusion curves before committing to full PDE runs. |
| **Finite-element solver for screened scalars** (e.g. femtoscope-type FEM) | Handle strong nonlinearity and multi-scale field ($\ll$ mm shell on $\sim$0.1 m chamber) with adaptive meshing | When the thin-shell layer is unresolvable on a uniform grid; adaptive/FEM meshing avoids the resolution trap. |
| **Line-of-sight / trajectory integration of $\vec a_\phi$** to get the phase | Convert the numerical $\phi(\vec x)$ field into the interferometer phase $\Phi=\int$ along the atom paths | Final step turning field profile into a predicted observable; needed for both signal prediction and validation. |

**Configuration guidance:** the field varies over the thin-shell length $\lambda_{\rm eff}\sim(\text{mm to }\mu\text{m})$ near dense surfaces but slowly across the chamber — use nonuniform/adaptive meshes and check convergence against the shell width, not the chamber size. Under-resolving the shell silently biases the force low.

### Computational Tools

Deferred to COMPUTATIONAL.md for versions and install. Brief: Python (`numpy`/`scipy` `solve_bvp` for shooting, custom finite-difference relaxation), FEM libraries (FEniCS/`femtoscope`) for geometry-faithful runs, `sympy`/`Mathematica` for the effective-potential algebra and thin-shell factors.

---

## Experimental / Measurement Methods

| Method | Purpose | Notes |
| ------ | ------- | ----- |
| **Mach–Zehnder light-pulse interferometer** ($\pi/2$–$\pi$–$\pi/2$, Raman or Bragg) | Convert atom acceleration toward source into measurable phase $\Phi=k_{\rm eff}aT^2$ | Standard geometry across Hamilton 2015, Jaffe 2017, Sabulsky 2019. Cs (Berkeley) or Rb. |
| **In-vacuum source mass + near/far modulation** | Toggle source-mass position (near vs far, or in/out) to produce a differential signal that separates $a_\phi$ from static backgrounds | Jaffe 2017 used a miniature in-vacuum source mass — reduces distance to atoms (boosts $\nabla\phi$) and lets the source be moved. Key to systematics rejection. |
| **Large-momentum-transfer (LMT) Bragg** | Increase $k_{\rm eff}$ (multi-photon) to raise phase sensitivity | Improves statistical reach; adds diffraction-phase systematics. |
| **Gradiometer / dual-cloud differential** | Common-mode rejection of vibration and mirror-motion noise | Vibration is the dominant technical noise; differencing two clouds cancels it. |
| **Optimized (GRAPE) mirror pulses** | Improve $\pi$-pulse fidelity / contrast | Used by Sabulsky 2019 to boost fringe contrast, hence SNR. |
| **Proximity control / atom–source standoff** | Place atoms mm from source surface where $\nabla\phi$ is largest | Sabulsky: effective $\sim$8.8 mm; Jaffe: sub-cm. The signal scales steeply with standoff. |

**Mapping to deliverable (2) noise-and-systematics budget:** the measurement scheme fixes which systematics dominate — the budget must be built per-geometry (see sensitivity section).

---

## Sensitivity / Statistical Methods

| Method | Purpose | Notes |
| ------ | ------- | ----- |
| **Acceleration noise budget** | Combine shot noise $\delta a_{\rm SN}\propto 1/(k_{\rm eff}T^2\sqrt{N}C)$, vibration, laser phase noise into $\delta a$ per shot and per integration time | $N$ atoms, contrast $C$. Sets the statistical floor; typically $\sim10^{-9}$–$10^{-11}\,g$ after integration. |
| **Systematic-shift catalogue** | Enumerate and bound: Coriolis ($2\Omega v T^2 k_{\rm eff}$), gravity gradient, magnetic (2nd-order Zeeman) gradients, blackbody-radiation / AC-Stark force, patch/electrostatic potentials, wavefront/optical aberration, self-gravity of source | Berkeley experiments are systematics-limited, not shot-noise-limited, at their bounds. The BBR force (Haslinger et al.) is a screened-scalar mimic and must be modeled. |
| **Exclusion / reach curve construction** | For each point in model space, compute predicted $a_\phi$; exclude where $a_\phi >$ (measured $a$ + $k\sigma$) i.e. inconsistent with data at chosen CL | Standard frequentist limit. Produce contours in $(\Lambda,\beta)$ (chameleon), $(\mu,\lambda,M_s)$ or $\rho_*$ (symmetron), and in the model-independent $(a_\phi\text{-coupling},\text{range})$ plane. |
| **Forecast reach ($\delta a$-limited)** | Set predicted signal = projected sensitivity to draw future reach curves | For the "reach" deliverable: propagate the noise+systematics budget to a projected $\delta a$, invert the profile calculation to get the reachable model-space boundary. |
| **Marginalization over nuisance systematics** | Profile-likelihood or Bayesian marginalization over uncertain systematics (source position, BBR, patch potentials) | Recommended over fixed-value subtraction; prevents overstated reach. |

**Statistical stance:** frequentist exclusion at 95% CL is the field norm and what the Berkeley papers report — match it for validation. A likelihood/marginalized treatment is the value-add for a model-independent forecast.

---

## Alternatives Considered

| Recommended | Alternative | When to Use Alternative |
| ----------- | ----------- | ----------------------- |
| Full 2D relaxation (Elder 2016) for final bounds | 1D spherical ODE / analytic thin-shell | Parameter-space scans, quick forecasts, regimes where geometry is provably subdominant |
| Atom interferometry | Neutron interferometry / `qBOUNCE` gravity-resonance | Complementary parameter region (neutrons probe larger $\beta$); use as cross-check, not replacement |
| Atom interferometry | Torsion balance (Eöt-Wash), Casimir-force tests | Bulk-matter, macroscopic-separation regime; screened there, so weaker on chameleons but strong cross-check |
| In-vacuum movable source mass | External / fixed source | Only if in-vacuum engineering infeasible; costs a factor in $\nabla\phi$ and in modulation-based systematics rejection |
| Model-independent parametrization | Fixed $(\Lambda,n,\beta)$ chameleon | When comparing directly to a specific published bound (validation step) |

## What NOT to Use

| Avoid | Why | Use Instead |
| ----- | --- | ----------- |
| Pure thin-shell analytic estimate for final published-bound recovery | Over/under-estimates force by $O(1)$–$O(10)$ in the crossover regime; Elder 2016 showed spherical approximation misestimates the real cylindrical-chamber force | Full 2D relaxation / FEM for the reported number; thin-shell for intuition only |
| Uniform-grid PDE solver at chamber resolution | Fails to resolve the sub-mm thin shell → silently biased force | Adaptive mesh / FEM, converge against shell width |
| Cosmological / infinite-space boundary condition | The chamber walls set $\phi_{\rm bg}$; using cosmological BC gives wrong signal normalization | Chamber-controlled boundary condition |
| Treating the atom as screened | Atoms are unscreened over most of parameter space — that is the whole point | $\lambda_{\rm atom}=1$ (verify per point) |
| Shot-noise-only sensitivity | Berkeley bounds are systematics-limited; shot-noise-only overstates reach | Full systematics budget (Coriolis, BBR, patch, gradient) |

## Method Selection by Problem Type

**If deriving the model-independent anomalous acceleration (deliverable 1):**
- Use the field-profile PDE + screening-charge parametrization, evaluate $\nabla\phi$ on the atom trajectory.
- Because it decouples "what the field does" from "which model," enabling the reach curves the project wants.

**If building the noise-and-systematics budget (deliverable 2):**
- Use per-geometry acceleration noise budget + systematics catalogue, calibrated to the target apparatus (Berkeley-like Cs).
- Because reach is systematics-limited; a generic budget would misrepresent the achievable bound.

**If turning (1)+(2) into reach/exclusion (deliverable 3):**
- Use 1D shooting for scans, promote to 2D relaxation/FEM for final contours; frequentist 95% CL exclusion, marginalize nuisance systematics for forecasts.
- Because this matches published methodology while adding forecast rigor.

**If validating against Berkeley bounds (deliverable 4):**
- Use Elder-2016-style full geometry with the specific chamber/source of Hamilton 2015 / Jaffe 2017 / Sabulsky 2019; reproduce their $(\Lambda,\beta)$ and symmetron contours.
- Because geometry-faithful calculation is what those bounds actually used.

## Validation Strategy by Method

| Method | Validation Approach | Key Benchmarks |
| ------ | ------------------- | -------------- |
| Field-profile PDE solver | Recover 1D analytic thin-shell result in the spherical limit; convergence vs mesh | Analytic spherical chameleon profile; Elder 2016 cylindrical-chamber force curves |
| Screening-charge / acceleration mapping | Reproduce published $a_\phi$ vs standoff | Jaffe 2017, Sabulsky 2019 reported accelerations |
| Exclusion-curve pipeline | Recover published contours end-to-end | Hamilton 2015, Jaffe 2017 (chameleon $\beta$ vs $n$), Sabulsky 2019 (symmetron $\rho_*$/$M_s$) |
| Sensitivity budget | Match reported per-shot and integrated $\delta a$ | Berkeley reported noise floors and systematic error bars |
| Cross-experiment consistency | Compare to independent probes in overlapping parameter space | Compendium of Chameleon Constraints (Burrage et al. 2016); Eöt-Wash; `qBOUNCE` neutron bounds |

**Limiting cases to check:** (i) $\lambda\to1$ unscreened limit reproduces Yukawa fifth force; (ii) fully screened limit recovers pure Newtonian gravity (signal $\to0$); (iii) large-mass source recovers surface-dominated thin-shell scaling; (iv) symmetron above critical density → symmetric phase, zero coupling.

## Sources

- Burrage & Sakstein, *Tests of Chameleon Gravity*, Living Rev. Relativity (2018), arXiv:1709.09071 — review; thin-shell, screening-charge, atom-interferometry parametrization. [VERIFIED]
- Hamilton et al., *Atom-interferometry constraints on dark energy*, Science 349 (2015) 849, arXiv:1502.03888 — first-generation bound, Cs interferometer + in-vacuum sphere. [VERIFIED]
- Elder, Khoury, Haslinger, Jaffe, Müller, Hamilton, *Chameleon dark energy and atom interferometry*, Phys. Rev. D 94, 044051 (2016), arXiv:1603.06587 — numerical relaxation on cylindrical geometry; critiques spherical approximation. [VERIFIED]
- Jaffe et al., *Testing sub-gravitational forces on atoms from a miniature, in-vacuum source mass*, Nature Phys. 13 (2017) 938, arXiv:1612.05171 — movable in-vacuum source; >2 orders-of-magnitude improvement. [VERIFIED; note published Author Correction, Nat. Phys. 2023 — check before reproducing numbers]
- Sabulsky et al., *Experiment to Detect Dark Energy Forces Using Atom Interferometry*, Phys. Rev. Lett. 123, 061102 (2019), arXiv:1812.08244 — Mach–Zehnder, GRAPE pulses, symmetron + chameleon bounds. [VERIFIED]
- Burrage, Copeland, et al., *A Compendium of Chameleon Constraints*, arXiv:1609.01192 — cross-experiment constraint compilation for validation. [VERIFIED title/ID]
- Long-baseline screened-scalar search, arXiv:2511.09750 (2025) — model-independent parametrization + reach methodology for long-baseline interferometers. [VERIFIED existence; content partly inaccessible, treat method details as MEDIUM confidence]
- Haslinger et al., blackbody-radiation force on atoms (Berkeley) — BBR as screened-scalar mimic systematic. [BACKGROUND — verify exact reference in phase research]

---

_Methods research for: screened dark-energy scalars via atom-interferometric gravimetry_
_Researched: 2026-07-24_
