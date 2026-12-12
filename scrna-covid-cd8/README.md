# Single-Cell RNA-seq: CD8 Memory T Cells in COVID-19

Compares gene expression in CD8 memory T cells from COVID-19 patients and healthy donors, and tests how much the answer depends on the statistical approach.

*Course project for Computational Biology (CSBS W3761), Columbia University.*

## Data

A public single-cell dataset of peripheral blood from COVID-19 patients and healthy controls, downloaded from [CELLxGENE](https://cellxgene.cziscience.com/). The analysis uses **6,065 CD8 memory T cells** from **13 donors** (7 COVID-19, 6 healthy).

## What it does

1. **Setup & QC:** loads raw counts, maps Ensembl IDs to gene symbols, and checks per-donor quality metrics (mitochondrial and ribosomal read percentages).
2. **Per-cell differential expression:** keeps genes expressed in at least 10% of cells in either group (2,959 genes), normalizes and log-transforms, and runs a Wilcoxon test (COVID-19 vs. healthy).
3. **Pseudobulk differential expression:** sums counts per donor and runs PyDESeq2, so that each donor (not each cell) is one independent sample.
4. **Comparing the two:** checks which genes each approach finds and why they differ.
5. **Clustering:** highly variable genes → PCA → neighbors → Leiden clustering and UMAP, then looks at interferon-stimulated genes by cluster and by donor.

## Key results

- The per-cell test found **357** significant genes (adjusted p < 0.05, |log2 fold-change| > 0.5). Pseudobulk found **135**.
- **127 genes** were significant in both, and all 127 changed in the same direction.
- Most of the 230 genes found only by the per-cell test weren't significant once donor-to-donor variation was accounted for (many were ribosomal genes). Treating thousands of cells as independent samples overstates confidence.
- Interferon-stimulated genes (**IFI44L, MX1, EPSTI1, RSAD2**) were generally higher in COVID-19 donors. IFI44L was higher in every COVID-19 donor than in any healthy donor, and IFI44L and EPSTI1 were among the top pseudobulk hits.
- One Leiden cluster was made up almost entirely of COVID-19 cells (2,320 of 2,431).

## Files

- `scrna_cd8_covid.ipynb`: the full analysis, with outputs and figures.

## Running it

Built in Google Colab. The first cell installs the dependencies, and the notebook downloads the dataset (~200 MB) itself.

## Tools

Python · Scanpy · AnnData · PyDESeq2 · pandas · NumPy · SciPy · Leiden (igraph)
