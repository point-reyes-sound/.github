<div align="center">

<img src="https://raw.githubusercontent.com/point-reyes-sound/.github/main/profile/assets/prs_org_banner.svg" alt="Point Reyes Sound, Inc." width="100%" />

<br />

# POINT REYES SOUND

### Best-in-Class Quantum Boltzmann Solvers for Molecules &amp; Materials

[![J. Chem. Phys. Accepted: QBE-SCF](https://img.shields.io/badge/J.%20Chem.%20Phys.%20(Accepted)-arXiv%3A2608.14979-10b981.svg?style=flat-square)](https://arxiv.org/abs/2608.14979)
[![Q-BECK: arXiv:2611.17245](https://img.shields.io/badge/Q--BECK%20(Molecules)-arXiv%3A2611.17245-B31B1B.svg?style=flat-square)](https://arxiv.org/abs/2611.17245)
[![k-Q-BECK: arXiv:2612.03652](https://img.shields.io/badge/k--Q--BECK%20(Solids)-arXiv%3A2612.03652-B31B1B.svg?style=flat-square)](https://arxiv.org/abs/2612.03652)
[![Gate-Oxide TCAD Demo](https://img.shields.io/badge/Live%20Workstation-pointreyessound.com%2Fdemo-2563eb.svg?style=flat-square)](https://www.pointreyessound.com/demo)
[![Phase-Space Cinema](https://img.shields.io/badge/Cinema%20%26%20Film-pointreyessound.com%2Fpreview-0d9488.svg?style=flat-square)](https://www.pointreyessound.com/preview)

---

### [⚡ Gate-Oxide TCAD Demo](https://www.pointreyessound.com/demo) • [🎬 Narrated Film &amp; Phase-Space Cinema](https://www.pointreyessound.com/preview) • [🌐 Company Platform](https://www.pointreyessound.com) • [👤 Founder Dossier](https://rchakraborty.dev)

---

</div>

## Overview

**Point Reyes Sound, Inc.** develops deterministic $\mathcal{O}(N^3)$ **Quantum Boltzmann Equation** solvers (`QBE-SCF`, `Q-BECK`, `k-Q-BECK`) for strongly correlated molecules, periodic crystalline solids, wide-bandgap semiconductor spin defects, correlated transition-metal oxides, and automated Synopsys Sentaurus TCAD trap-table generation.

In strongly correlated molecules and materials—such as gate-oxide oxygen vacancies ($\alpha\text{-SiO}_2$), diamond spin defects ($V_{\text{C}}^0$), antiferromagnetic Mott/charge-transfer oxides ($\text{NiO}$), and multi-bond dissociations—conventional electronic structure methods hit two walls:
1. **Single-Reference Mean-Field Solvers (HF, standard DFT)** suffer derivative cusps, unphysical symmetry breaking, and severe band/moment errors without empirical Hubbard-$U$ tuning.
2. **Multireference Active-Space Methods (CASSCF, DMRG, FCI)** scale factorially or exponentially $\mathcal{O}(e^N)$ and require manual active-space orbital selection.

Point Reyes Sound recasts electronic structure as **continuous kinetic transport of the one-electron reduced density matrix (1-RDM) in Wigner phase space** with autonomous BBGKY cumulant-kernel closures—recovering strong static correlation in **deterministic $\mathcal{O}(N^3)$ / $\mathcal{O}(N_k N^3)$ scaling** with zero fitted Hubbard-$U$ parameters and zero manual active spaces.

---

## Validated Solver Stack &amp; Publications

| Solver &amp; Publication | Domain &amp; Scaling | Key Validated Results | Open Benchmark Suite |
| :--- | :--- | :--- | :--- |
| **`k-Q-BECK`**<br>[arXiv:2612.03652](https://arxiv.org/abs/2612.03652) *(Dec 2026)* | **Crystalline Solids &amp; Defects**<br>$\mathcal{O}(N_k N^3)$ · Out-of-core RSGDF (`< 6 GB` RSS) | **1.87 $\mu_{\text{B}}$** local Ni moment in AFM-II $\text{NiO}$ (exp. $1.90\ \mu_{\text{B}}$) with **zero Hubbard $U$**; exact $T_d$ degeneracy in diamond $V_{\text{C}}^0$; Dirac-cone localization in graphene across 140 periodic runs. | [`kqbe-solid-state-data`](https://github.com/point-reyes-sound/kqbe-solid-state-data)<br>[Zenodo `24746910`](https://doi.org/10.5281/zenodo.24746910) |
| **`Q-BECK`**<br>[arXiv:2611.17245](https://arxiv.org/abs/2611.17245) *(Nov 2026)*<br>*Under review, J. Chem. Theory Comput.* | **Strongly Correlated Molecules**<br>Empirical $\mathcal{O}(N^{2.98})$ · `< 29 MB` at 300 AOs | Parameter-free cumulant-kernel closure across 36 systems up to $N_{\text{AO}} = 300$: $\text{N}_2$ triple-bond cleavage, *o/m/p*-benzyne diradicals, $\text{H}_4$ Mott transition, and `MR-MGN-BE17` without $\mathcal{O}(N^4)$ 2-RDM storage. | [`qbeck-static-correlation-data`](https://github.com/point-reyes-sound/qbeck-static-correlation-data)<br>[Zenodo `24149207`](https://doi.org/10.5281/zenodo.24149207) |
| **`QBE-SCF`**<br>[arXiv:2608.14979](https://arxiv.org/abs/2608.14979)<br>***Accepted, The Journal of Chemical Physics (2026)***<br>*Special Collection on Emerging Investigators* | **Foundational Kinetic Transport**<br>Deterministic $\mathcal{O}(N^3)$ · Smooth $C^1$ PES | Bhatnagar–Gross–Krook (BGK) 1-RDM relaxation regularizing Coulson–Fischer cusps, $\text{BeH}_2$ conical intersections, $\text{H}_4$ automerization Berry loops, and collinear $\text{H}_3$ stretch. | [`p1_qbescf`](https://github.com/point-reyes-sound/p1_qbescf)<br>[Zenodo `21940451`](https://doi.org/10.5281/zenodo.21940451) |

---

## Open Verification &amp; Interactive Workstations

> [!IMPORTANT]
> **Proprietary Technology &amp; Statutory Patent Notice**: Point Reyes Sound's compiled Quantum Boltzmann solver kernels (`QBE-SCF`, `Q-BECK`, `Q-BESC`, `k-Q-BECK`, `k-Q-BESC`) and automated TCAD trap-table pipelines are proprietary commercial IP protected by U.S. Provisional Patent Application No. `64/033,274` and Indian Convention Patent Applications `202634135090` and `202634144024`. Public repositories provide SHA-256-verified macroscopic observable archives, standalone PySCF verification scripts, and authenticated non-invertible reviewer API clients.

* **[Gate-Oxide Defect &amp; TCAD Workstation (`pointreyessound.com/demo`)](https://www.pointreyessound.com/demo)** — Live interactive $\alpha\text{-SiO}_2$ oxygen-vacancy defect solver, $\text{N}_2$ triple-bond stress test, REST API evaluation, and one-click Synopsys Sentaurus `.LUT` trap-table export.
* **[Narrated Platform Film &amp; 3D Phase-Space Cinema (`pointreyessound.com/preview`)](https://www.pointreyessound.com/preview)** — `1080p` narrated technical walkthrough plus real-time 3D WebGL2 Wigner phase-space trajectories across Graphene, Diamond $V_{\text{C}}^0$, AFM-II $\text{NiO}$, Carbon $\to$ Diamond, $\alpha\text{-SiO}_2$, and $\text{N}_2$.
* **[`point-reyes-sound/kqbe-solid-state-data`](https://github.com/point-reyes-sound/kqbe-solid-state-data)** — Periodic solid-state observable archive &amp; two-tier verifier for `arXiv:2612.03652`.
* **[`point-reyes-sound/qbeck-static-correlation-data`](https://github.com/point-reyes-sound/qbeck-static-correlation-data)** — 300-AO molecular static-correlation archive &amp; offline/API verifier for `arXiv:2611.17245`.
* **[`point-reyes-sound/p1_qbescf`](https://github.com/point-reyes-sound/p1_qbescf)** — Foundational benchmark &amp; figure-reproduction suite for *J. Chem. Phys.* (2026) / `arXiv:2608.14979`.

### Engineering Application Notes
* **[&alpha;-SiO<sub>2</sub> Gate-Oxide Oxygen Vacancy `.LUT` Compact Models](https://www.pointreyessound.com/notes/sio2-oxygen-vacancy-sentaurus-lut)** — Eliminating `+3.98 eV` single-determinant DFT barrier spikes across strained `Si–Si` dimer coordinates (`2.20–3.80 Å`, `27.1 ms`/point) for Synopsys Sentaurus TCAD.
* **[Parameter-Free Antiferromagnetic Rock-Salt NiO (`U = 0`)](https://www.pointreyessound.com/notes/nio-antiferromagnetic-gap-zero-hubbard-u)** — Recovering `1.87 μ_B` local Ni magnetic moments (exp. `1.90 μ_B`) and insulating charge-transfer gaps without empirical Hubbard `+U` tuning.
* **[Diamond Neutral Vacancy (`V_C⁰`) Spin-Defect Multiplets](https://www.pointreyessound.com/notes/diamond-neutral-vacancy-spin-defect)** — Preserving threefold $T_d\ t_2^2$ open-shell degeneracy and spin-pure multiplet ordering in periodic diamond supercells (`< 5.6 GB` RAM).

---

## BibTeX Citations

```bibtex
@article{chakraborty2026qbescf,
  title   = {Quantum Boltzmann Equation Self-Consistent-Field for the Entropic Regularization of Mean-Field Singularities},
  author  = {Chakraborty, Romit},
  journal = {The Journal of Chemical Physics},
  year    = {2026},
  note    = {Accepted, Special Collection on Emerging Investigators; arXiv:2608.14979},
  doi     = {10.48550/arXiv.2608.14979},
  url     = {https://arxiv.org/abs/2608.14979}
}

@article{chakraborty2026qbeck,
  title   = {Quantum Boltzmann Equation for Static Correlation with Cumulant Kernel Closure},
  author  = {Chakraborty, Romit},
  journal = {arXiv preprint arXiv:2611.17245},
  year    = {2026},
  doi     = {10.48550/arXiv.2611.17245},
  url     = {https://arxiv.org/abs/2611.17245}
}

@article{chakraborty2026kqbeck,
  title   = {Quantum Boltzmann Equation for Static Correlation in Crystalline Solids},
  author  = {Chakraborty, Romit},
  journal = {arXiv preprint arXiv:2612.03652},
  year    = {2026},
  doi     = {10.48550/arXiv.2612.03652},
  url     = {https://arxiv.org/abs/2612.03652}
}
```

---

<div align="center">

**Point Reyes Sound, Inc.**  
San Francisco, CA  
Enterprise TCAD Pilots, Licensing &amp; Research Inquiries: [romit@pointreyessound.com](mailto:romit@pointreyessound.com) • [directors@pointreyessound.com](mailto:directors@pointreyessound.com) • [pointreyessound.com](https://www.pointreyessound.com)

</div>
