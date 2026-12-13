<div align="center">

# AAV VP1 Comparative Analysis

**Alignment, phylogenetic, and composition outputs of AAV1–AAV9 VP1 sequences**

**Researcher:** Alperen Göçmen  ·  **Supervisor:** Irmak Şevval Topcu

[![Language](https://img.shields.io/badge/language-English-2E7D32)](#)
[![Status](https://img.shields.io/badge/status-exploratory%20analysis-6A5ACD)](#)
[![Content](https://img.shields.io/badge/content-alignment%20%7C%20phylogeny%20%7C%20composition-1565C0)](#)



</div>

## About the project

This repository contains a structured archive of sequence alignment files prepared for AAV VP1 sequences, along with the resulting phylogenetic trees, composition reports, and selection test outputs. Its purpose is to examine similarities and differences among AAV capsid sequences and to keep the analytical materials organized in a readable, traceable format.

> **Analysis note:** The PDFs and texts in this repository are exported outputs. Because source sequence records, software versions, and complete analytical parameters have not yet been documented, this repository does not currently represent a fully reproducible analytical workflow.
## Project team

| Role | Name |
|---|---|
| Researcher | Alperen Göçmen |
| Supervisor | Irmak Şevval Topcu |

## Repository structure

```text
.
├── alignments/       # VP1 nucleotide and protein alignments
├── composition/      # Amino acid and nucleotide composition reports
├── figures/          # Selection test screenshot
├── literature-review/ # Literature review
└── trees/            # NJ and ML phylogenetic tree PDFs
```

## Contents guide

| Folder | Content |
|---|---|
| [`alignments/`](alignments/) | AAV VP1 alignments (`.mas`) |
| [`trees/`](trees/) | Neighbor-Joining (NJ) and Maximum Likelihood (ML) trees |
| [`composition/`](composition/) | Amino acid/nucleotide composition and variable site reports |
| [`figures/`](figures/) | MEGA Z-test of Purifying Selection screenshot |
| [`literature-review/`](literature-review/) | [Literature review and methodological evaluation for the project](literature-review/literature-review-tr.md) |

### Featured outputs

- [Neighbor-Joining tree](trees/aav-vp1-neighbor-joining.pdf)
- [Maximum Likelihood tree](trees/aav-vp1-maximum-likelihood.pdf)
- [Amino acid composition](composition/amino-acid-composition.txt)
- [Amino acid composition at variable sites](composition/amino-acid-composition-variable-sites.txt)
- [Nucleotide composition](composition/nucleotide-composition.txt)
- [Nucleotide composition at variable sites](composition/nucleotide-composition-variable-sites.txt)

## Notes on current materials

- The headers of the composition reports display the name of the protein alignment as the data file; this also applies to the nucleotide composition reports. Before interpreting these reports, the type of input alignment used should be verified, and if necessary, the analysis should be regenerated using the correct nucleotide alignment.
- The screenshot shows that a Z-test of purifying selection was conducted in MEGA. Because the test model, hypothesis scope, gap-handling option, and full statistics table cannot be definitively determined from the image alone, the visual should not be treated as standalone proof of conclusions.
- The NJ and ML PDFs are visual outputs. Method/model settings, branch support, and rooting information for the trees should be documented separately.
- Compositional differences alone do not prove a selection mechanism or biological function. Interpretations should be made alongside alignment quality, codon structure, recombination, and appropriate statistical tests.

## Recommended records for reproducibility

To allow the analysis to be independently replicated, adding the following information to the repository is recommended:

1. Database accession number, version, and download date for each sequence.
2. Sources of raw sequences and the alignments used in the analysis.
3. Versions of MEGA and other software used.
4. Tree-building, bootstrap/branch support, gap-handling, and evolutionary model settings.
5. Hypothesis, method, scope, and full results table of the selection test.
6. Commands or scripts used to execute the analytical steps.

## Citations and references

An evaluation and selected primary publications on AAV VP1 biology, capsid evolution, recombination, and selection methods are available in the [literature review](literature-review/literature-review-tr.md).

---

<div align="center">

*Structured analytical material · Clear and careful interpretation · Traceable scientific work*

</div>
