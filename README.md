# AGIL: AI-Guided Inquiry Learning for Computational Drug Discovery

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/) [![Code: MIT](https://img.shields.io/badge/Code-MIT-blue.svg)](LICENSE-CODE)
[![EdArXiv Preprint](https://img.shields.io/badge/EdArXiv-Preprint-blue.svg)](https://doi.org/10.35542/osf.io/k45fs_v1)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.18152188.svg)](https://doi.org/10.5281/zenodo.18152188)

> **Companion repository for the AGIL theoretical framework manuscript**

---

## Quick Tour

| If you are... | Start here |
|---------------|------------|
| **A reviewer** evaluating the manuscript | Read [Why Are the Notebooks Empty?](#why-are-the-notebooks-empty) below, then browse `Talktorials/AI-PSCI-001-Scaffold.ipynb` for a fully annotated example |
| **An educator** considering adoption | See [FOR_EDUCATORS.md](FOR_EDUCATORS.md) to request solution notebooks |
| **A student** ready to learn | Open any notebook in `Talktorials/` in Google Colab and start coding with AI assistance |
| **A researcher** interested in the framework | Read `AGIL-Framework/AGIL_Theoretical_Framework.md` |

### What's in This Repository

| Folder | Contents | Manuscript Reference |
|--------|----------|---------------------|
| `AGIL-Framework/` | Theoretical framework, core principles, figures | Sections 1-8 |
| `AGIL-Framework/AGIL_Preprint_EdArXiv.pdf` | Full preprint PDF (EdArXiv, [DOI](https://doi.org/10.35542/osf.io/k45fs_v1)) | Entire manuscript |
| `Curriculum/` | Course structure and talktorial sequence | Section 3, Table 1 |
| `Talktorials/` | 20 guided inquiry notebooks (empty code cells) | Section 4 |
| `Talktorials/AI-PSCI-001-Scaffold.ipynb` | Annotated example showing teaching design | Section 4.2-4.4 |

---

## Why Are the Notebooks Empty?

**This is intentional, not incomplete.**

Unlike traditional tutorials where students run pre-written code, AGIL talktorials are designed with **empty code cells** as a core pedagogical feature. Here's why:

### The AGIL Learning Model

```
Traditional Tutorial          AGIL Talktorial
─────────────────────         ─────────────────────
Pre-written code        →     Empty code cell
Student runs code       →     Student writes code (with AI)
Passive observation     →     Active construction
"Did it work?"          →     "Is my code correct?"
```

### What Students Actually Do

1. **Read** the scientific context and learning objectives
2. **Consult** AI assistants (Claude, ChatGPT) to write code
3. **Verify** their results against expected outputs provided in the notebook
4. **Document** their process, AI interactions, and reasoning in lab notebooks

### What Instructors Get

Solution notebooks with complete working code are free to instructors on request. See [FOR_EDUCATORS.md](FOR_EDUCATORS.md).

### See It In Action

Browse **`Talktorials/AI-PSCI-001-Scaffold.ipynb`** for a fully annotated example that shows:
- The complete teaching scaffold (all prompts and instructions)
- Expected outputs for each inquiry
- Verification criteria students use
- Pedagogical notes explaining the design intent

---

## Overview

This repository contains open educational resources for the **AI-Guided Inquiry Learning (AGIL)** framework, a pedagogical synthesis designed for computational drug discovery education in the AI era.

AGIL integrates:
- **Process Oriented Guided Inquiry Learning (POGIL)** - structured collaborative inquiry *(Section 2.1)*
- **Just-in-Time Teaching (JiTT)** - adaptive instruction based on student work *(Section 2.2)*
- **AI as Learning Partner** - generative AI tools integrated into the scientific workflow *(Section 4)*

## Repository Contents

```
AGIL-Framework/           # Theoretical framework documentation
├── AGIL_Preprint_EdArXiv.pdf        # Full preprint PDF (EdArXiv)
├── AGIL_Theoretical_Framework.md    # Full manuscript (markdown)
├── AGIL_Principles.md               # Core principles (Section 5)
└── AGIL-Figure [1-4].png            # Publication figures

Curriculum/               # Course overview
└── CURRICULUM_OVERVIEW.md # Talktorial titles and structure (Table 1)

Talktorials/              # 20 guided inquiry notebooks
├── AI-PSCI-001-Scaffold.ipynb  # ANNOTATED EXAMPLE - start here!
├── AI-PSCI-001.ipynb     # Intro to Colab & AI-Assisted Coding
├── AI-PSCI-002.ipynb     # AI Collaboration & Prompt Engineering
├── ...
└── AI-PSCI-020.ipynb     # Communicating Results
```

## Manuscript Cross-References

| Repository Content | Manuscript Section |
|-------------------|-------------------|
| AGIL pedagogical synthesis | Section 2: Theoretical Foundations |
| Three-exposure learning cycle | Section 3: Curriculum Architecture |
| Empty-cell talktorial design | Section 4.2: AI-Partnered Inquiry |
| Verification as learning outcome | Section 4.4: Verification Framework |
| 6-target drug discovery portfolio | Section 3.2, Table 2 |
| Assessment and badges | Section 6: Assessment Design |
| Infrastructure (Google Colab) | Section 7: Implementation |

## 6-Target Drug Discovery Portfolio

Students select one target from six therapeutically diverse options (see manuscript Section 3.2, Table 2):

| Target | Therapeutic Area | Application |
|--------|------------------|-------------|
| **DHFR** | Antibiotics | Trimethoprim resistance |
| **ABL1** | Cancer (CML) | Imatinib (Gleevec) |
| **EGFR** | Cancer (NSCLC) | Erlotinib (Tarceva) |
| **AChE** | Neurodegeneration | Donepezil (Alzheimer's) |
| **COX-2** | Inflammation | Celecoxib |
| **DPP-4** | Diabetes | Sitagliptin |

## Getting Started

### For Students

1. Open any talktorial in Google Colab: Click the notebook → "Open in Colab" button
2. Follow the guided inquiries, using AI assistants to help write code
3. Verify your results against the expected outputs
4. Document your process in your lab notebook

### For Educators

**Solution notebooks** with complete working code are available to instructors upon request.

1. Review this repository and the manuscript
2. Email from your institutional address to wijesingheds@vcu.edu
3. Receive access to solution notebooks and instructor materials

See [FOR_EDUCATORS.md](FOR_EDUCATORS.md) for details.

### Technical Requirements

- **Platform**: Google Colab (free, browser-based)
- **GPU**: Required for AI-PSCI-011 through 016 (AlphaFold, docking)
- **Packages**: All installed automatically in Colab (RDKit, BioPython, py3Dmol, etc.)
- **AI Assistant**: Claude, ChatGPT, or GitHub Copilot

## The Program in Action

AGIL is being piloted in VCU's **"AI in Pharmaceutical Sciences: Bench to Bedside"** Vertically Integrated Project (VIP). VCU News profiled student researcher Joseph Lin, who used AI as a collaborator to narrow 150 candidate drug-resistance mutations down to 25 — illustrating the AI-partnered scientific inquiry that AGIL is designed to teach:

> [Class of 2026: Joseph Lin brings computing power to cancer research](https://news.vcu.edu/article/class-of-2026-joseph-lin-brings-computing-power-to-cancer-research) — *VCU News*, 2026

## Citation

If you use AGIL materials in your teaching or research, please cite the **preprint**:

**APA Format:**
> Wijesinghe, D. S. (2026). AI-Guided Inquiry Learning (AGIL): A Pedagogical Synthesis for Computational Drug Discovery Education. *EdArXiv*. https://doi.org/10.35542/osf.io/k45fs_v1

```bibtex
@article{wijesinghe2026agil,
  author       = {Wijesinghe, Dayanjan S.},
  title        = {{AI-Guided Inquiry Learning (AGIL): A Pedagogical
                   Synthesis for Computational Drug Discovery Education}},
  year         = {2026},
  publisher    = {EdArXiv},
  doi          = {10.35542/osf.io/k45fs_v1},
  url          = {https://doi.org/10.35542/osf.io/k45fs_v1},
  note         = {Preprint}
}
```

To cite the **software and curriculum materials** (this repository), use the Zenodo DOI:

> Wijesinghe, D. S. (2026). AI-Guided Inquiry Learning (AGIL): A Pedagogical Synthesis for Computational Drug Discovery Education [Software]. Zenodo. https://doi.org/10.5281/zenodo.18152188

## Acknowledgements

AGIL builds upon the excellent work of:

- **[TeachOpenCADD](https://github.com/volkamerlab/teachopencadd)** by the Volkamer Lab - The "talktorial" format and open-source philosophy
- **Google Colaboratory** - Zero-install Python/GPU access
- **Open-source cheminformatics tools** - RDKit, ChEMBL, PDB, UniProt, AlphaFold, AutoDock Vina, and many others

## License

The educational content is licensed under a [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/) ([LICENSE](LICENSE)). Source code (notebook code cells and the scripts in `automation/`) is licensed under the [MIT License](LICENSE-CODE).

You are free to:
- **Share** - copy and redistribute the material in any medium or format, for any purpose
- **Adapt** - remix, transform, and build upon the material for any purpose, including commercially

Under the following term:
- **Attribution** - You must give appropriate credit, link to the license and indicate if changes were made

## Contact

**Dayanjan S. Wijesinghe, Ph.D.**
Department of Pharmacotherapy and Outcomes Sciences
VCU School of Pharmacy
Virginia Commonwealth University
Email: wijesingheds@vcu.edu
ORCID: [0000-0002-2124-5109](https://orcid.org/0000-0002-2124-5109)

---

*This repository accompanies the AGIL theoretical framework manuscript, available as a preprint on EdArXiv (DOI: [10.35542/osf.io/k45fs_v1](https://doi.org/10.35542/osf.io/k45fs_v1), posted January 2026).*
