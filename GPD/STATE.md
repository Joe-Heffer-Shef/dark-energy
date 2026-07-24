# Research State

## Project Reference

See: GPD/PROJECT.md

**Machine-readable scoping contract:** `GPD/state.json` field `project_contract`

**Core research question:** [Not set]
**Current focus:** [Not set]

## Current Position

**Current Phase:** none
**Current Phase Name:** none
**Total Phases:** none
**Current Plan:** none
**Total Plans in Phase:** none
**Status:** —
**Last Activity:** none

**Progress:** [░░░░░░░░░░] 0%

## Active Calculations

None yet.

## Intermediate Results

None yet.

## Open Questions

- Which screening-model limits (chameleon, symmetron, dilaton) can the model-independent parametrization faithfully represent, and where does it break down?
- Which near-future atom-interferometer noise budget should define the projected-reach scenario?

## Performance Metrics

| Label | Duration | Tasks | Files |
| ----- | -------- | ----- | ----- |
| -     | -        | -     | -     |

## Accumulated Context

### Decisions

None yet.

### Active Approximations

None yet.

**Convention Lock:**

- Metric signature: mostly-plus
- Fourier convention: DEFERRED to Phase 4 (per C7): one-sided PSD default for noise budget; if any FT needed use physics e^{-ikx}, measure dk/(2pi). NOT locked yet.
- Natural units: dual: hbar=c=1 for field-theory sector ([phi]=GeV,[V]=GeV^4); SI for interferometer phase & noise budget. Bridge at a_phi via hbar,c. 1 GeV=1.602176634e-10 J; 1 GeV(nat accel)=4.5546e32 m/s^2=4.644e31 g. a_phi quoted in g=9.80665 m/s^2.
- Coordinate system: Working frame = Einstein frame (measured atomic accel = Einstein-frame geodesic + fifth force); Jordan/matter frame g~_munu=A^2(phi) g_munu. Static field profiles.
- Coupling convention: dimensionless beta=M_Pl/M; A(phi)=e^{phi/M}=e^{beta phi/M_Pl}; beta=1 gravitational strength; screening charge Q=lambda_A beta; a_phi=-(Q/M_Pl) grad phi
- Index positioning: Greek mu,nu=0..3 spacetime; Latin i,j=1..3 spatial; Einstein summation on repeated upper-lower pairs

*Custom conventions:*
- Reduced Planck Mass: M_Pl = (8 pi G)^-1/2 = 2.435e18 GeV; Einstein eq G_munu = M_Pl^-2 T_munu
- Scalar Action: L = -1/2 g^{munu} d_mu phi d_nu phi - V(phi); matter via A(phi). Static EOM nabla^2 phi = V'_eff(phi). Chameleon n=1: V'_eff = -Lambda^5/phi^2 + rho beta/M_Pl
- Anomalous Acceleration: canonical single-beta: a_phi=-(Q/M_Pl) grad phi, Q=lambda_A beta; unscreened lambda_A=1 => a_phi=-(beta/M_Pl) grad phi (NOT 2beta^2). Two-body: F=(Q1 Q2/4pi M_Pl^2) e^{-mr}/r^2
- Chameleon Potential: V(phi)=Lambda^{4+n}/phi^n, n>0, Lambda=2.4 meV (DE-tuned). Additive Lambda^4 is BACKGROUND-ONLY (affects phi_bg, not gradient/force). Geometry factor xi=0.55 (sphere), 0.68 (infinite cylinder) at n=1,Lambda=2.4meV
- Symmetron Potential: V(phi)=-1/2 mu^2 phi^2 + 1/4 lambda phi^4; A(phi)=1+1/2 (phi/M_s)^2; critical density rho_star=mu^2 M_s^2
- Screening Symbol: lambda_A = thin-shell/screening factor (lambda_A->1 unscreened atom; lambda_A=DeltaR/R screened bulk); bare lambda = symmetron self-coupling. Disambiguate by context.
- Interferometer Phase: Mach-Zehnder pi/2-pi-pi/2; Phi=k_eff a T^2; shot-noise floor delta a_SN ~ 1/(k_eff T^2 sqrt(N) C)
- Statistical Exclusion: frequentist 95% CL for validation/recovery (matches Berkeley); profile-likelihood/Bayesian marginalization over systematics as forecast add-on. 95% CL <-> Delta chi^2=3.84 (1 dof)
- Unit Bridge Constants: CODATA/SI-2019: 1 GeV=1.602176634e-10 J; hbar=1.054571817e-34 J s; c=299792458 m/s; a_SI[m/s^2]=E[J] c/hbar => 1 GeV(nat accel)=4.554649e32 m/s^2; g=9.80665 m/s^2; reduced M_Pl=2.4353e18 GeV; sqrt(8pi)=5.0133

### Propagated Uncertainties

None yet.

### Pending Todos

None yet.

### Blockers/Concerns

None

## Session Continuity

**Last session:** none
**Stopped at:** none
**Resume file:** none
**Last result ID:** none
**Hostname:** none
**Platform:** none
