# Conventions Ledger

**Project:** Precision Gravimetry Reach for Screened Dark-Energy Fields
**Created:** 2026-07-24
**Last updated:** 2026-07-24 (project initialization)
**Authoritative lock:** `GPD/state.json` -> `convention_lock`
**Projection status:** synced

> This file is a human-readable projection of `state.json.convention_lock`, not the source
> of truth. When a convention changes, update the lock through `gpd convention set ...`,
> then refresh this projection with rationale, test values, and supersession notes. Do not
> hand-edit this file into disagreement with the lock.

This is a dual-subfield project — scalar-tensor dark-energy **field theory** (GR family) plus precision **atom-interferometric metrology** (AMO). The dual unit system is the single largest latent-error source and is documented explicitly below, with an explicit $\hbar,c$ bridge.

---

## Spacetime

### Metric Signature

| Field | Value |
| ----- | ----- |
| **Convention** | Mostly-plus: $\eta = \mathrm{diag}(-1,+1,+1,+1)$ |
| **Introduced** | Project init |
| **Rationale** | GR / dark-energy literature standard (MTW, Wald, Burrage–Sakstein, Elder 2016) |
| **Dependencies** | Scalar EOM (□φ = ∇²φ for static field), stress-energy sign, Einstein eq |
| **Test value** | On-shell timelike $p^\mu=(E,\mathbf 0)$: $p^2=-E^2$. Static scalar: $\Box\phi=\nabla^2\phi \Rightarrow \nabla^2\phi=V'_{\rm eff}(\phi)$ |

### Coordinate System / Working Frame

| Field | Value |
| ----- | ----- |
| **Convention** | **Einstein frame** working frame. Measured atomic acceleration = Einstein-frame geodesic + fifth force. Jordan/matter frame $\tilde g_{\mu\nu}=A^2(\phi)\,g_{\mu\nu}$. Static field profiles. |
| **Introduced** | Project init |
| **Rationale** | The measured acceleration on the atom is an Einstein-frame quantity; the conformal factor $A(\phi)$ enters only through the matter coupling. (SUMMARY hazard #5.) |
| **Dependencies** | Definition of $a_\phi$, coupling $A(\phi)$, comparison with published curves |

### Index Positioning

| Field | Value |
| ----- | ----- |
| **Convention** | Greek $\mu,\nu=0\ldots3$ (spacetime); Latin $i,j=1\ldots3$ (spatial); Einstein summation on repeated upper–lower pairs |
| **Introduced** | Project init |
| **Rationale** | Universal GR convention |
| **Test value** | $\delta^\mu_\mu=4$, $\delta^i_i=3$ |

---

## Field Theory (scalar-tensor dark energy)

### Scalar Action and EOM Sign

| Field | Value |
| ----- | ----- |
| **Convention** | $\mathcal L = -\tfrac12 g^{\mu\nu}\partial_\mu\phi\,\partial_\nu\phi - V(\phi)$; matter couples via $A(\phi)$. Static field EOM: $\nabla^2\phi = V'_{\rm eff}(\phi)$. |
| **Introduced** | Project init |
| **Rationale** | Fixes the sign the FEM solver (SELCIE) must reproduce; consistent with mostly-plus |
| **Test value** | Chameleon $n=1$: $V'_{\rm eff} = -\Lambda^5/\phi^2 + \rho\,(\beta/M_{\rm Pl})$; minimum at $\phi_{\min}\propto(\Lambda^5 M_{\rm Pl}/\beta\rho)^{1/2}$ |

### Planck Mass (reduced)

| Field | Value |
| ----- | ----- |
| **Convention** | **Reduced** $M_{\rm Pl}=(8\pi G)^{-1/2}\approx 2.435\times10^{18}$ GeV. Einstein eq $G_{\mu\nu}=M_{\rm Pl}^{-2}T_{\mu\nu}$. |
| **Introduced** | Project init |
| **Rationale** | Matches Burrage–Sakstein 2018 (project parametrization baseline) |
| **Dependencies** | Coupling $\beta$, acceleration $a_\phi$, all $M_{\rm Pl}$-dependent imports |
| **Test value** | $M_{\rm Pl}^{\rm reduced}/M_{\rm Pl}^{\rm non-reduced}(1.221\times10^{19}\,{\rm GeV}) = 1/\sqrt{8\pi}\approx0.1995$. See Factor Registry FR-1. |

### Matter Coupling

| Field | Value |
| ----- | ----- |
| **Convention** | Dimensionless $\beta = M_{\rm Pl}/M$, with $A(\phi)=e^{\phi/M}=e^{\beta\phi/M_{\rm Pl}}$ |
| **Introduced** | Project init |
| **Rationale** | Primary coupling axis; SUMMARY / Burrage–Sakstein |
| **Test value** | $\beta=1 \Rightarrow$ gravitational strength $\Rightarrow M=M_{\rm Pl}$ |

### Anomalous Acceleration (canonical form)

| Field | Value |
| ----- | ----- |
| **Convention** | $a_\phi = -(Q/M_{\rm Pl})\nabla\phi$, screening charge $Q=\lambda_A\beta$ |
| **Introduced** | Project init |
| **Rationale** | Pins the observable and resolves the factor-of-2 hazard (single $\beta$, not $2\beta^2$), derived from $A=e^{\beta\phi/M_{\rm Pl}}$ |
| **Test value** | Unscreened atom $\lambda_A=1 \Rightarrow a_\phi=-(\beta/M_{\rm Pl})\nabla\phi$. Two-body Yukawa limit: $F=(Q_1Q_2/4\pi M_{\rm Pl}^2)\,e^{-mr}/r^2$. See Factor Registry FR-2. |

### Chameleon Potential

| Field | Value |
| ----- | ----- |
| **Convention** | $V(\phi)=\Lambda^{4+n}/\phi^n$, $n>0$, $\Lambda=2.4$ meV (DE-tuned). Additive $\Lambda^4$ is **background-only** (sets $\phi_{\rm bg}$, not the gradient/force). |
| **Introduced** | Project init |
| **Rationale** | SUMMARY, Elder 2016 |
| **Test value** | $n=1 \Rightarrow V=\Lambda^5/\phi$; $[V]={\rm GeV}^4$ ✓. Geometry factor $\xi=0.55$ (sphere), $0.68$ (infinite cylinder) at $n=1$, $\Lambda=2.4$ meV. See Factor Registry FR-4. |

### Symmetron Potential

| Field | Value |
| ----- | ----- |
| **Convention** | $V(\phi)=-\tfrac12\mu^2\phi^2+\tfrac14\lambda\phi^4$; $A(\phi)=1+\tfrac12(\phi/M_s)^2$; critical density $\rho_\star=\mu^2 M_s^2$ |
| **Introduced** | Project init |
| **Rationale** | Hinterbichler–Khoury; Chiow & Yu 2020 |
| **Test value** | Below $\rho_\star$: symmetry broken, $\phi_{\min}=\pm\mu/\sqrt\lambda$. Above $\rho_\star$: $\phi_{\min}=0$ (coupling vanishes). |

> **Symbol collision resolution (C1):** bare $\lambda$ = symmetron self-coupling; $\lambda_A$ = thin-shell/screening factor ($\lambda_A\to1$ unscreened, $\lambda_A=\Delta R/R$ screened bulk). Never overload $\lambda$.

---

## Numerical and Computational

### Unit System (dual)

| Field | Value |
| ----- | ----- |
| **Convention** | Natural units ($\hbar=c=1$) for the field-theory sector ($[\phi]={\rm GeV}$, $[V]={\rm GeV}^4$); **SI** for the interferometer phase and noise budget. Explicit $\hbar,c$ bridge at the field→observable boundary ($a_\phi$). |
| **Introduced** | Project init |
| **Rationale** | Matches Burrage–Sakstein (natural) and metrology practice (SI). Boundary at $a_\phi$: compute the whole field-theory chain in natural units, convert only the final acceleration to SI/g. |
| **Test value** | $1\ {\rm GeV}=1.602176634\times10^{-10}$ J; natural acceleration $1\ {\rm GeV}\;(\text{as }c/\hbar\text{-bridged accel}) = 4.5546\times10^{32}$ m/s² $= 4.644\times10^{31}\,g$. $a_\phi$ quoted in $g=9.80665$ m/s². See Factor Registry FR-3. |

### Statistical Exclusion

| Field | Value |
| ----- | ----- |
| **Convention** | Frequentist 95% CL for validation/recovery (matches Berkeley published convention); profile-likelihood / Bayesian marginalization over systematics as the forecast add-on |
| **Introduced** | Project init |
| **Rationale** | Recovered curve must match the published exclusion convention (VALD-01) |
| **Test value** | 95% CL $\leftrightarrow \Delta\chi^2=3.84$ (1 dof) |

### Interferometer Phase

| Field | Value |
| ----- | ----- |
| **Convention** | Mach–Zehnder $\pi/2$–$\pi$–$\pi/2$: $\Phi=k_{\rm eff}\,a\,T^2$; shot-noise floor $\delta a_{\rm SN}\propto 1/(k_{\rm eff}T^2\sqrt N\,C)$ |
| **Introduced** | Project init |
| **Rationale** | Standard atom-interferometry metrology (Hamilton/Jaffe/Sabulsky) |
| **Test value** | $\Phi$ dimensionless (rad); $[k_{\rm eff}]=1/{\rm m}$, $[a]={\rm m/s}^2$, $[T]={\rm s}$ ✓ |

### Fourier / PSD Convention (deferred)

| Field | Value |
| ----- | ----- |
| **Convention** | **DEFERRED to Phase 4 (per C7).** No momentum-space QFT here (real-space classical FEM). Proposed default when the noise budget needs it: one-sided PSD (metrology standard); if any FT is needed, physics $e^{-ikx}$, measure $dk/(2\pi)$. Not locked yet. |
| **Introduced** | Deferred |
| **Rationale** | Fourier/PSD only becomes load-bearing in the Phase 4 noise budget |

---

## Factor Registry

The recurring numerical factors that cause silent cross-phase errors:

| ID | Factor | Where it bites | Rule |
| -- | ------ | -------------- | ---- |
| **FR-1** | $\sqrt{8\pi}\approx5.01$ | Reduced vs non-reduced $M_{\rm Pl}$ | Project uses **reduced** $M_{\rm Pl}$. Berkeley/Khoury–Weltman formulas sometimes use non-reduced — apply $\sqrt{8\pi}$ per imported $M_{\rm Pl}$-dependent formula. |
| **FR-2** | factor of 2 in $a_\phi$ | Acceleration definition | Canonical is **single $\beta$**: $a_\phi=-(Q/M_{\rm Pl})\nabla\phi$, $Q=\lambda_A\beta$ (NOT $2\beta^2$). Derive from $A=e^{\beta\phi/M_{\rm Pl}}$ each time. |
| **FR-3** | $\hbar,c$ dual-system bridge | Natural → SI acceleration | Compute field theory in natural units; convert only $a_\phi$ to SI via the pinned constant ($1\ {\rm GeV}\to1.602176634\times10^{-10}$ J; natural accel $1\ {\rm GeV}=4.5546\times10^{32}$ m/s²). No cross-system comparison without this bridge. Re-verify the exact constant from CODATA in Phase 1. |
| **FR-4** | $\xi=0.55$ / $0.68$ | Chamber geometry factor | Sphere $\xi=0.55$, infinite cylinder $\xi=0.68$, at $n=1$, $\Lambda=2.4$ meV (Elder 2016). Use for analytic estimates; full FEM for production. |

---

## Reference Convention Maps

| Reference | Their convention | Conversion to project |
| --------- | ---------------- | --------------------- |
| Burrage & Sakstein 2018 (arXiv:1709.09071) | Reduced $M_{\rm Pl}$, mostly-plus, $\beta=M_{\rm Pl}/M$ | Identity (project baseline) |
| Elder 2016 (arXiv:1603.06587) / Hamilton 2015 | $n=1$, $\Lambda=2.4$ meV, $\xi$ factors | Check reduced vs non-reduced $M_{\rm Pl}$ per equation; possible $\sqrt{8\pi}$ factor (FR-1) |
| Chiow & Yu 2020 (arXiv:1911.00441) | Symmetron $\mu,\lambda,M_s$ | Confirm their $\lambda$ (self-coupling) vs our $\lambda_A$ (shell factor) at import |
| Jaffe 2017 (arXiv:1612.05171) | — | Not a convention issue: apply the **2023 Author Correction** before importing numbers |

---

## Convention Changes

> When a convention must change, update the lock via `gpd convention set` first, then record here. Old entries stay.

| Change ID | Convention | Old Value | New Value | Changed In | Reason | Conversion |
| --------- | ---------- | --------- | --------- | ---------- | ------ | ---------- |
| — | — | — | — | — | (none yet) | — |

---

## Cross-Convention Compatibility Notes

| Convention A | Convention B | Interaction | Factor / Sign |
| ------------ | ------------ | ----------- | ------------- |
| Mostly-plus metric | Scalar action $\mathcal L=-\tfrac12(\partial\phi)^2-V$ | Static EOM sign | $\Box\phi=V' \Rightarrow \nabla^2\phi=V'_{\rm eff}$ (the solver's governing equation) |
| Reduced $M_{\rm Pl}$ | Coupling $\beta=M_{\rm Pl}/M$ | Fifth force per mass | $-\nabla\ln A=-(\beta/M_{\rm Pl})\nabla\phi$; single $\beta$ unscreened (FR-2) |
| Natural units | SI metrology | $a_\phi$ comparison to $\delta a$ | Route through the $\hbar,c$ bridge (FR-3); never compare across systems directly |
| Reduced $M_{\rm Pl}$ | Imported Berkeley formulas | $M_{\rm Pl}$-dependent quantities | Apply $\sqrt{8\pi}$ if the source used non-reduced $M_{\rm Pl}$ (FR-1) |

---

## Sanity Check (end-to-end)

Unscreened Yukawa limit: with $\lambda_A=1$, $a_\phi=-(\beta/M_{\rm Pl})\nabla\phi$, and the two-body force reduces to $F=(Q_1Q_2/4\pi M_{\rm Pl}^2)e^{-mr}/r^2 \propto \beta^2/M_{\rm Pl}^2$ — the standard scalar-mediated fifth force, confirming FR-2 (single $\beta$ per body, $\beta^2$ for the pair). ✓

---

## Machine-Readable Convention Tests

```yaml
convention_tests:
  metric_signature:
    metric: "mostly_plus"   # (-,+,+,+)
    static_scalar_eom: "nabla^2 phi = V'_eff(phi)"
    on_shell_timelike: "p^2 = -E^2"
    compatible: true
  planck_mass:
    convention: "reduced"
    value_GeV: 2.435e18
    reduced_over_nonreduced: "1/sqrt(8*pi) ~ 0.1995"
  matter_coupling:
    beta: "M_Pl/M"
    A_of_phi: "exp(beta*phi/M_Pl)"
    test: "beta=1 -> M=M_Pl (gravitational strength)"
  anomalous_acceleration:
    canonical: "a_phi = -(Q/M_Pl) grad phi, Q = lambda_A*beta"
    unscreened: "lambda_A=1 -> a_phi = -(beta/M_Pl) grad phi (single beta, NOT 2 beta^2)"
    two_body_yukawa: "F = (Q1*Q2/(4*pi*M_Pl^2)) * exp(-m*r)/r^2"
  units:
    system: "dual"
    field_sector: "natural (hbar=c=1); [phi]=GeV, [V]=GeV^4"
    metrology_sector: "SI; a_phi in g=9.80665 m/s^2"
    bridge: "GeV<->J = 1.602176634e-10; natural accel 1 GeV = 4.5546e32 m/s^2"
  chameleon_potential:
    V: "Lambda^(4+n)/phi^n, n>0, Lambda=2.4meV"
    additive_Lambda4: "background_only"
    xi_factors: {sphere: 0.55, infinite_cylinder: 0.68}
  symmetron_potential:
    V: "-1/2 mu^2 phi^2 + 1/4 lambda phi^4"
    A: "1 + 1/2 (phi/M_s)^2"
    rho_star: "mu^2 * M_s^2"
  working_frame:
    frame: "Einstein"
    jordan_metric: "g~_munu = A^2(phi) g_munu"
  statistical_exclusion:
    convention: "frequentist_95CL"
    delta_chi2_1dof: 3.84
  fourier_convention:
    status: "deferred_to_phase4"
    default_when_needed: "one-sided PSD; physics e^{-ikx}, dk/(2pi)"
```

**Purpose:** Enables the consistency checker to run test values programmatically rather than parsing prose.

---

_Conventions ledger created: 2026-07-24_
_Last updated: 2026-07-24 (project initialization)_
