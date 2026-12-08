<div align="center">

<img src="https://raw.githubusercontent.com/point-reyes-sound/.github/main/profile/assets/prs_org_banner.svg" alt="Point Reyes Sound, Inc." width="100%" />

# POINT REYES SOUND

*Deterministic $\mathcal{O}(N^3)$ Quantum Boltzmann solvers for molecules and crystalline solids.*

[Platform](https://www.pointreyessound.com) · [Preview](https://www.pointreyessound.com/preview) · [Demo](https://www.pointreyessound.com/demo) · [Worlds](https://www.pointreyessound.com/worlds) · [Film](https://www.pointreyessound.com/film) · [Founder](https://www.rchakraborty.dev)

</div>

---

We recast strongly correlated electronic structure as continuous kinetic transport of the one-electron reduced density matrix in Wigner phase space—recovering multireference static correlation at cubic scaling without empirical Hubbard $U$ parameters or manual active-space selection.

## Research &amp; Benchmarks

| Method | Paper | Regime &amp; Footprint | Archive |
| :--- | :--- | :--- | :--- |
| **`k-Q-BECK`** | [arXiv:2612.03652](https://arxiv.org/abs/2612.03652) | Periodic solids &amp; defects · $\mathcal{O}(N_k N^3)$ · `< 6 GB` RSS<br>NiO $1.87\,\mu_{\text{B}}$ ($U = 0$, exp. $1.90\,\mu_{\text{B}}$), diamond $V_{\text{C}}^0$, graphene | [`kqbe-solid-state-data`](https://github.com/point-reyes-sound/kqbe-solid-state-data) · [Zenodo](https://doi.org/10.5281/zenodo.24746910) |
| **`Q-BECK`** | [arXiv:2611.17245](https://arxiv.org/abs/2611.17245)<br>*Under review, JCTC* | Correlated molecules · $\mathcal{O}(N^{2.98})$ · `< 29 MB` (300 AOs)<br>36 systems incl. $\text{N}_2$, benzynes, $\text{H}_4$, `MR-MGN-BE17` | [`qbeck-static-correlation-data`](https://github.com/point-reyes-sound/qbeck-static-correlation-data) · [Zenodo](https://doi.org/10.5281/zenodo.24149207) |
| **`QBE-SCF`** | [arXiv:2608.14979](https://arxiv.org/abs/2608.14979)<br>*Accepted, J. Chem. Phys. (2026)*<sup>†</sup> | Foundational BGK transport · $\mathcal{O}(N^3)$ · smooth $C^1$ PES<br>Coulson–Fischer cusps, $\text{BeH}_2$, $\text{H}_4$, collinear $\text{H}_3$ | [`p1_qbescf`](https://github.com/point-reyes-sound/p1_qbescf) · [Zenodo](https://doi.org/10.5281/zenodo.21940451) |

<sub><sup>†</sup> 2026 Special Collection on Emerging Investigators.</sub>

## Application Notes

- [α-SiO₂ gate-oxide vacancy `.LUT` models](https://www.pointreyessound.com/notes/sio2-oxygen-vacancy-sentaurus-lut) — Synopsys Sentaurus TCAD (`27.1 ms`/point)
- [Antiferromagnetic NiO ($U = 0$)](https://www.pointreyessound.com/notes/nio-antiferromagnetic-gap-zero-hubbard-u) — $1.87\,\mu_{\text{B}}$ local moment without Hubbard $+U$
- [Diamond neutral vacancy ($V_{\text{C}}^0$)](https://www.pointreyessound.com/notes/diamond-neutral-vacancy-spin-defect) — threefold $T_d$ degeneracy (`< 5.6 GB` RAM)

<details>
<summary><strong>BibTeX</strong></summary>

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

</details>

---

<div align="center">

<sub>Compiled solver kernels (<code>QBE-SCF</code>, <code>Q-BECK</code>, <code>Q-BESC</code>, <code>k-Q-BECK</code>, <code>k-Q-BESC</code>) are proprietary IP of Point Reyes Sound, Inc. (U.S. Prov. Pat. App. <code>64/033,274</code>; Indian Conv. Pat. Apps. <code>202634135090</code>, <code>202634144024</code>). Public repositories provide SHA-256-verified observable archives and verification scripts.</sub>

<sub>San Francisco, CA · <a href="mailto:romit@pointreyessound.com">romit@pointreyessound.com</a> · <a href="mailto:directors@pointreyessound.com">directors@pointreyessound.com</a></sub>

</div>
