# Ambient Structures and Calculus of a Deformed Arithmetic: The Elliptic Pencil, the (s, q) Generator Surface, and Rank-Dropping Differentiation

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25768158.svg)](https://doi.org/10.5281/zenodo.25768158)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0003--2902--7856-A6CE39?logo=orcid)](https://orcid.org/0009-0003-2902-7856)
[![Paper License: CC BY 4.0](https://img.shields.io/badge/Paper-CC%20BY%204.0-lightgrey.svg)](LICENSE-PAPER.txt)
[![Code License: GPL v3](https://img.shields.io/badge/Code-GPLv3-blue.svg)](LICENSE)

**Author:** Ethan Louderback ([ORCID: 0009-0003-2902-7856](https://orcid.org/0009-0003-2902-7856))  
**Zenodo DOI:** [10.5281/zenodo.25768158](https://doi.org/10.5281/zenodo.25768158) ([Zenodo Record](https://zenodo.org/records/25768158))  
**MSC (2020):** Primary 39B22; Secondary 33E05, 26E60, 33E20, 17B66, 16Y60, 26A24, 68V20  
**Manuscript PDF:** [`paper/main.pdf`](paper/main.pdf)  
**Parent Research Archive:** [`Elouderb/operator_theory` (`65939e6`)](https://github.com/Elouderb/operator_theory/tree/65939e6)

---

## Abstract

Zooming out from Construction A's 2 [r] 2 = 4 degeneracy locus reveals three ambient structures behind the Lambert-W deformation of addition, multiplication, and exponentiation. First, Construction A is both the split-nodal degeneration of the elliptic pencil Phi_s(u) = (1 - s)u - szeta(u) in the universal vector extension E^# and the s = 1 slice of the power-mean generator surface Phi'_s,q(x) = [(1 - q) + qx^-s]^1/s, the beta = 0 cusp edge of an incomplete-beta Schwarz-Christoffel family.

Second, a complete pairwise Lie-algebraic classification governs these families: fixed-carrier closure on (0, infinity) bars any finite-dimensional Lie path from + to x, pairwise algebras are determined across Construction A, the (s, q) surface, and the Lie-infinite elliptic pencil, cohomological transversality explains the rank-2 kink, and Strip 3 -> 4 exits sl_2(R)_q. Third, pulling differentiation back along Phi_q gives a rank-dropping Maurer-Cartan derivative delta_q, three Lipschitz classes, and a Maslov dequantization forming a leaky-ReLU semimodule over R_>=0. Core algebraic identities are machine-checked in Lean 4.

---

## Repository Structure

```text
deformed-arithmetic-ambient-structures/
├── paper/             # Compiled PDF (paper/main.pdf) and complete LaTeX sources

├── lean/              # Backing Lean 4 / Mathlib modules (zero sorry, zero custom axioms)
├── LICENSE            # GNU GPL v3.0 (repository and verification scripts)
└── LICENSE-PAPER.txt  # CC-BY-4.0 (manuscript PDF and LaTeX source)
```

### Building the Paper from LaTeX

```bash
cd paper
pdflatex main.tex
bibtex main
pdflatex main.tex
pdflatex main.tex
```

## Formal Verification

All core algebraic, analytic, and structural theorems in this paper are
machine-checked in Lean 4 / Mathlib (see `lean/`).

## Backing Lean 4 Modules

- `lean/Hyperops/Groups/AmbientFamily.lean`
- `lean/Hyperops/Groups/BoxplusSpectral.lean`
- `lean/Hyperops/Groups/CrossInterpolation.lean`
- `lean/Hyperops/Groups/DeqBoxplus.lean`
- `lean/Hyperops/Groups/EllipticChar.lean`
- `lean/Hyperops/Groups/EllipticStrip2.lean`
- `lean/Hyperops/Groups/GeneratorSurface.lean`
- `lean/Hyperops/Groups/HilbertRank.lean`
- `lean/Hyperops/Groups/HomGmGa.lean`
- `lean/Hyperops/Groups/Minkowski.lean`
- `lean/Hyperops/Groups/QuandlePath.lean`
- `lean/Hyperops/Groups/RankAlgebra.lean`
- `lean/Hyperops/Groups/RankCalculus.lean`
- `lean/Hyperops/Groups/RankMidpoint.lean`
- `lean/Hyperops/Groups/RankProjective.lean`
- `lean/Hyperops/Groups/StatThread.lean`
- `lean/Hyperops/Groups/Transport.lean`
- `lean/Hyperops/Groups/WeylOrdering.lean`
- `lean/Hyperops/Groups/WeylPhase.lean`

See [`lean/README.md`](lean/README.md) for instructions on building the complete
Lean 4 / Mathlib project at pinned commit `65939e6`.

---

## Licensing

- **Manuscript (`paper/main.pdf` and LaTeX sources):** Licensed under **CC-BY-4.0** (see [`LICENSE-PAPER.txt`](LICENSE-PAPER.txt)).
- **Companion Repository & Verification Code (`verification/`):** Licensed under **GNU GPL v3.0** (see [`LICENSE`](LICENSE)).
- **Lean 4 Modules (`lean/`):** Preserve upstream **Apache-2.0** headers for Mathlib4 compatibility (compatible with GPL-3.0).

---

## Citation

```bibtex
@misc{louderback2026_deformed_arithmetic_ambient_structures,
  author = {Louderback, Ethan},
  title  = {Ambient Structures and Calculus of a Deformed Arithmetic: The Elliptic Pencil, the (s, q) Generator Surface, and Rank-Dropping Differentiation},
  year   = {2026},
  month  = {dec},
  publisher = {Zenodo},
  doi    = {10.5281/zenodo.25768158},
  url    = {https://github.com/Elouderb/deformed-arithmetic-ambient-structures},
  note   = {Zenodo Preprint (DOI: 10.5281/zenodo.25768158); ORCID: 0009-0003-2902-7856}
}
```
