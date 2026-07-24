# Computational Approaches: Screened Dark-Energy Fifth-Force Reach with Atom Interferometry

**Surveyed:** 2026-07-24
**Domain:** Modified gravity / dark energy phenomenology; nonlinear elliptic PDE; precision atom interferometry
**Confidence:** MEDIUM-HIGH (established published codes exist and are benchmarked against analytics and against the Berkeley experiment; forecasting layer is bespoke but methodologically simple)

## Recommended Stack

The project splits cleanly into three computational layers, and each has an established solution. **Layer 1 (field profile):** solve the static nonlinear screened-scalar EOM in the chamber+source-mass geometry with a **finite-element method (FEM) code**. Do **not** write a bespoke PDE solver first — use **SELCIE** (Briddon & Burrage 2021, FEniCS-based) as the primary tool, because it was purpose-built for exactly this problem (chameleon field of arbitrary axisymmetric sources in a vacuum chamber) and is benchmarked to sub-percent against analytic solutions. Keep **femtoscope** (Lévy et al. 2022, Sfepy-based) as the fallback / cross-check, since it handles unbounded domains and symmetron models more naturally. **Layer 2 (acceleration):** post-process the field solution by numerically differentiating the profile to get the fifth-force acceleration `a = -(β/M_Pl) λ_A ∇φ` along the atom trajectory. **Layer 3 (reach curves):** a thin, bespoke Python layer (NumPy/SciPy/Matplotlib) that scans the model parameter space, calls Layer 1+2 at each point, and thresholds the predicted acceleration against the interferometer's acceleration sensitivity (from the phase noise budget). Layer 3 is embarrassingly parallel and is the cheap part.

For the **validation deliverable** (recovering a published Berkeley bound), the reference calculation is Elder et al. 2016, which used a bespoke uniform-grid **Gauss-Seidel relaxation** scheme; reproducing their acceleration (~few μm/s² at ~1.8 cm) with the FEM code is the key benchmark.

## Numerical Algorithms

| Algorithm | Problem | Convergence | Cost per Step | Memory | Key Reference |
| --- | --- | --- | --- | --- | --- |
| FEM + Newton (with line search) | Nonlinear static Klein-Gordon / nonlinear Poisson `∇²φ = dV_eff/dφ` | Quadratic near solution; needs good initial guess | O(N) sparse assembly + O(N^{1.5–2}) sparse solve (2D) | O(N) | femtoscope (arXiv:2209.07226); SELCIE (arXiv:2110.11917) |
| FEM + Picard iteration | Same, robust globalization | Linear; used to seed Newton | O(N)–O(N^{1.5}) | O(N) | SELCIE (arXiv:2110.11917) |
| Gauss-Seidel successive under-relaxation on uniform grid | Same, 3D structured grid | Algebraic; slow (stiffness-limited) | O(N) per sweep, many sweeps | O(N) (N = grid cells) | Elder et al. 2016 (arXiv:1603.06587) |
| Numerical gradient of φ | Acceleration `a ∝ ∇φ` along trajectory | Set by mesh/grid resolution near source | O(1) per point | negligible | Elder et al. 2016 |
| Parameter-space scan + threshold | Exclusion / reach curves | N/A (forward model) | 1 PDE solve per grid point | negligible | Hamilton 2015; Jaffe 2017 |

### Convergence Properties

- **FEM Newton (primary):**
  - *Convergence criterion:* residual norm of the weak-form nonlinear system below a relative tolerance (typically 1e-8–1e-10); check field-update norm `‖φ_{k+1}-φ_k‖` also decreasing quadratically.
  - *Expected rate:* quadratic once inside the basin of attraction. **Getting into the basin is the hard part** — use Picard iterations or parameter continuation (start from weak coupling / large `Λ` and step toward the target) to build the initial guess.
  - *Known failure modes:* diverges from a poor initial guess when the density contrast is large; stalls if the mesh cannot resolve the thin shell. Activate line search (femtoscope offers this) for robustness.
- **Gauss-Seidel relaxation (validation reference):**
  - *Convergence criterion:* RMS of the dimensionless residual `r ≡ r_cell² (L(φ_i) − f)` (r_cell = grid cell size). Stop when the residual drops below the truncation (discretization) error — further reduction is meaningless. In practice relaxation is halted when the residual *oscillates* rather than decreases (Elder et al. 2016; and cosmological chameleon solvers).
  - *Expected rate:* algebraic and slow. **Stiffness is the core problem:** dense regions are highly nonlinear and need small update steps, while the near-linear vacuum region needs many steps to fill in large field values. A single step size cannot satisfy both — this is the central numerical difficulty and the reason FEM+Newton is preferred for the production runs.

## Software Ecosystem

### Primary Tools

| Tool | Version | Purpose | License | Maturity |
| --- | --- | --- | --- | --- |
| SELCIE | GitHub `c-briddon/selcie` (2021 release) | Chameleon field of arbitrary axisymmetric sources via FEM (Picard/Newton) | Open source (GitHub) | Stable, published (JCAP 2021), benchmarked to sub-percent |
| FEniCS | 2019.1.0 (SELCIE-pinned) | FEM backend (assembly, sparse solve) | LGPL | Stable but legacy; note migration to FEniCSx/DOLFINx |
| gmsh | 4.8.3 | Mesh generation with multiple subdomains (chamber, source mass, vacuum) | GPL | Stable |
| Python | 3.8 (SELCIE-pinned) | Orchestration | PSF | Stable |
| NumPy / SciPy / Matplotlib | current | Layer-2 gradients, Layer-3 scan, plotting | BSD | Stable |

### Supporting Tools

| Tool | Version | Purpose | When Needed |
| --- | --- | --- | --- |
| femtoscope | arXiv:2209.07226 release (Sfepy-based) | Cross-check solver; unbounded-domain handling (compactification / Kelvin inversion / domain splitting); native symmetron support | Symmetron models, open-boundary chamber idealizations, independent validation |
| Sfepy | current | FEM backend for femtoscope | With femtoscope |
| meshio, astropy | 4.3.8 / current | Mesh I/O, unit handling | With SELCIE |
| ϕenics | arXiv:2011.07037 | FEM for Vainshtein screening (different mechanism) | Only if extending to derivative-screened (galileon) models — out of primary scope |

**Environment caveat:** SELCIE pins the legacy FEniCS 2019.1.0 stack (Python 3.8, gmsh 4.8.3). This is best installed via **conda** or a **container (Docker/Singularity)** to avoid dependency conflicts with a modern scientific Python environment. Budget setup/reproducibility effort for this — it is the single most likely early blocker. Confidence: HIGH (versions read directly from the SELCIE repository README).

## Data Flow

```
Model parameters (β, Λ, n) for chameleon  or  (μ, λ, M) for symmetron
  + experiment geometry (chamber radius/length, source-mass size/offset, densities)
-> [Layer 1] Build mesh (gmsh); assign density per subdomain; solve nonlinear PDE (SELCIE/FEniCS)
-> Field profile φ(x) on the mesh
-> [Layer 2] Numerically differentiate: ∇φ(x); evaluate a(x) = -(β/M_Pl) λ_A ∇φ along atom trajectory
-> Predicted differential acceleration a_model (source near vs far)
-> [Layer 3] Compare a_model to acceleration sensitivity a_sens (from phase-noise budget)
-> Excluded if a_model > a_sens (at chosen CL); repeat over parameter grid
-> Exclusion contour (validation) / reach curve (forecast)
```

## Computation Order and Dependencies

| Step | Depends On | Produces | Can Parallelize? |
| --- | --- | --- | --- |
| Mesh generation | Geometry spec | Mesh + subdomain density map | Once per geometry (reuse across parameters) |
| PDE solve (Layer 1) | Mesh, parameters, initial guess | φ(x) | Yes — across parameter grid points |
| Gradient / acceleration (Layer 2) | φ(x), trajectory | a_model | Yes |
| Sensitivity from noise budget | Interferometer params (k_eff, T, shot noise, atom number) | a_sens | Cheap, independent of Layer 1 |
| Exclusion/reach assembly (Layer 3) | a_model grid, a_sens | Contours/curves | Trivially |

**Key ordering insight for the roadmap:** the mesh + a_sens are computed once; the expensive inner loop is a single nonlinear PDE solve per parameter point, and parameter-space scans are embarrassingly parallel. Use **parameter continuation along one axis** (warm-start each solve from the neighboring converged solution) to keep Newton in its convergence basin and cut total iterations.

## Resource Estimates

| Computation | Time (estimate) | Memory | Storage | Hardware |
| --- | --- | --- | --- | --- |
| 2D axisymmetric FEM solve, single parameter point | seconds to a few minutes | ~0.1–1 GB | per-mesh MB | laptop / workstation CPU |
| 3D FEM solve (full asymmetric chamber, offset source) | minutes to ~1 hour | ~1–8 GB (mesh + sparse factor) | GB-scale for saved fields | workstation; HPC node for fine meshes |
| Uniform-grid 3D Gauss-Seidel relaxation (Elder-style) | minutes to hours (stiffness-limited) | O(N_grid³) — GB at high resolution | as above | workstation |
| Full 2D parameter scan (100×100 grid) for one reach curve | hours (embarrassingly parallel → minutes on many cores) | per-core as above | modest | multicore / small cluster |

Confidence: MEDIUM. Time estimates are order-of-magnitude engineering judgments from the FEM problem size and the published methods; exact numbers are not quoted in the abstracts read. Validate empirically on a small mesh early. **Recommendation:** exploit axisymmetry (chamber + centered source) for 2D wherever the geometry allows — it turns hour-scale 3D solves into second/minute-scale 2D solves and makes dense parameter scans trivial. Reserve full 3D only for offset-source / asymmetric configurations that break azimuthal symmetry.

## Integration with Existing Code

Fresh project — no existing code to integrate. Interface expectations for the roadmap:

- **Input formats:** geometry + densities as gmsh `.geo`/`.msh`; model parameters as a config dict/JSON.
- **Output formats:** field `φ(x)` in FEniCS/VTK format; acceleration and exclusion arrays as NumPy `.npz`/CSV for the plotting layer.
- **Interface points:** a clean wrapper function `solve_profile(geometry, params) -> field`, then `acceleration(field, trajectory) -> a_model`, then `reach_scan(param_grid, a_sens) -> contour`. Keep the physics (Layers 1–2) decoupled from the statistics (Layer 3) so the forecast layer can be re-run cheaply.

## Validation Strategy

| Result | Validation Method | Benchmark | Source |
| --- | --- | --- | --- |
| Field profile in simple geometry | Compare FEM solve to analytic thin-shell / spherical solution | sub-percent agreement | SELCIE benchmarks (arXiv:2110.11917) |
| 1D/spherical limit | Reduce chamber to sphere, compare to spherical-shell analytic result | analytic chameleon shell | Burrage & Sakstein review (arXiv:1709.09071); Khoury-Weltman |
| Chamber acceleration | Reproduce full-geometry numerical acceleration | ~20% correction vs naive analytic; Elder 3D result | Elder et al. 2016 (arXiv:1603.06587) |
| **Published Berkeley bound (primary validation deliverable)** | Recompute exclusion from measured acceleration | a ~ few μm/s² (≈5.5 μm/s² at 1.83 cm from 0.95 cm sphere); β_m ≲ 360 for n=1, Λ=Λ_DE | Hamilton 2015 (Science, arXiv:1502.03888); Jaffe 2017 (Nat. Phys., arXiv:1612.05171); Elder 2016 |
| Symmetron cross-check | Solve with femtoscope, compare to SELCIE where models overlap | mutual agreement | femtoscope (arXiv:2209.07226); Sabulsky/symmetron constraints (arXiv:1911.00441) |
| Cross-code agreement | SELCIE vs femtoscope on identical setup | agreement within discretization error | both code papers |

## Numerical Pitfalls (for PITFALLS.md and phase planning)

- **Stiffness / huge dynamic range:** `φ` spans many orders of magnitude between dense source (`φ_min ∝ ρ^{-1/(n+1)}`) and vacuum. Always solve in **dimensionless/rescaled variables**; a **log substitution `u = ln φ`** is commonly used to keep `φ > 0` and tame the `V'(φ) ∝ φ^{-(n+1)}` singularity. Confidence: HIGH (standard across chameleon solvers).
- **Thin-shell mesh resolution:** the field turns over within a very thin layer near dense surfaces. Under-resolving the source-mass surface and chamber walls corrupts the gradient and hence the acceleration. Use **adaptive mesh refinement / graded meshes** concentrated at material interfaces. There is a genuine resolution trade-off (Elder et al. 2016).
- **Boundary conditions:** set `φ → φ_min(ρ_wall)` (Dirichlet) at chamber walls, regularity at the axis/center. For open-vacuum idealizations, naive far-field truncation biases the profile — this is exactly the case **femtoscope's** compactification / Kelvin-inversion handles; SELCIE instead models the real finite chamber (usually the physically correct choice here).
- **Newton basin / initial guess:** cold-starting Newton at strong coupling diverges. Use Picard globalization, line search, or continuation. Confidence: HIGH.
- **Convergence false-positives:** driving the relaxation residual below truncation error wastes cycles and can mask under-resolution; monitor residual *and* mesh convergence (refine mesh, confirm acceleration is stable).

## Sources

- Elder, Khoury, Haslinger, Jaffe, Müller, Hamilton (2016), "Chameleon Dark Energy and Atom Interferometry," PRD 94, 044051, arXiv:1603.06587 — bespoke 3D uniform-grid Gauss-Seidel relaxation; full chamber geometry with source backreaction; the acceleration-calculation and validation reference.
- Briddon, Burrage et al. (2021), "SELCIE: A tool for investigating the chameleon field of arbitrary sources," JCAP 12 (2021) 043, arXiv:2110.11917 — FEniCS+gmsh FEM code, Picard/Newton, versions and workflow; primary recommended solver.
- Lévy et al. (2022), "Solving nonlinear Klein-Gordon equations on unbounded domains via the Finite Element Method," PRD 106, 124021, arXiv:2209.07226 — femtoscope (Sfepy), Newton + line search, unbounded-domain techniques; fallback/cross-check solver.
- Burrage, Copeland (2015) / Hamilton et al. (2015), "Atom-interferometry constraints on dark energy," Science 349, 849, arXiv:1502.03888 — original Berkeley bound (validation target).
- Jaffe et al. (2017), "Testing sub-gravitational forces on atoms from a miniature in-vacuum source mass," Nat. Phys. 13, 938, arXiv:1612.05171 — in-vacuum source mass; measured acceleration sensitivity numbers.
- Sabulsky et al. (2019) / "Constraining symmetron dark energy using atom interferometry," PRD 101, 083501, arXiv:1911.00441 — symmetron constraints; Layer-3 forecasting reference.
- Burrage & Sakstein (2018), "Tests of Chameleon Gravity," Living Rev. Relativity 21, 1, arXiv:1709.09071 — analytic screening/thin-shell formulae for limiting-case validation.
- Searching for screened scalar forces with long-baseline atom interferometers (2025), arXiv:2511.09750 — recent reach forecast for 10 m-scale interferometers (1–1.5 orders of magnitude improvement); directly relevant forecast methodology (PDF text extraction failed — verify solver/statistics details from the published PRD version before relying on specifics).
