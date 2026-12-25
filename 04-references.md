# References

## Main tools

| Tool | Used for |
|---|---|
| [PySCF](https://pyscf.org) and [xTB](https://github.com/grimme-lab/xtb) | Quantum chemistry |
| [RDKit](https://www.rdkit.org) | Molecules and structures |
| [Cantera](https://cantera.org) | Combustion and reactions |
| [thermo and chemicals](https://thermo.readthedocs.io) | Physical property data |
| [PyBaMM](https://pybamm.org) | Batteries |
| Python (FastAPI) and Next.js | The app itself |

The science engines are existing open-source tools. VLab adds the planning, virtual bench, safety and memory checks, source tracking and interface. All licences: [third-party notices](references/THIRD_PARTY_NOTICES.md).

**AI coding agents** (mainly Claude, Codex and Antigravity) were used to write code, tests and reports under my direction.

## Data compared against

- [Psi4](https://doi.org/10.1063/5.0006002), a separate quantum chemistry program
- [IUPAC isotopic abundances](https://www.ciaaw.org/isotopic-abundances.htm)
- Published NMR, mass spectrum and ignition measurements, listed in the [comparison record](evidence/benchmarks/comparison-with-measured-data.md)

## Project documents

| Document | What it is for |
|---|---|
| [Product vision](references/PRODUCT_VISION.md) | What VLab is meant to be |
| [Architecture](references/LAB_ARCHITECTURE.md) | How the parts fit together |
| [Audit report](evidence/audit-2026-12-23/REPORT.md) | The main evidence: 31 requests, with causes in the code |
| [Guided lab evidence](evidence/guided-lab-evidence.md) | Tests, blind trial and known limits |
| [Number checks](evidence/independent-number-checks.md) | How the 616 checks were made |

These are working documents. Some of their links point to files on my PC and will not open here.
