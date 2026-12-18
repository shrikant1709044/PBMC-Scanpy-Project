# Single-Cell RNA-seq Analysis of PBMC3k and PBMC10k Using Scanpy

![Python](https://img.shields.io/badge/Python-3.13-blue)
![Scanpy](https://img.shields.io/badge/Scanpy-1.13.1-orange)
![Analysis](https://img.shields.io/badge/Analysis-scRNA--seq-green)
![Status](https://img.shields.io/badge/Status-Completed-success)

## Overview

This project presents an end-to-end single-cell RNA sequencing (scRNA-seq) analysis of two Peripheral Blood Mononuclear Cell (PBMC) datasets: **PBMC3k** and **PBMC10k**.

The analyses were performed independently using Python and Scanpy in Visual Studio Code. The project covers quality control, normalization, highly variable gene selection, dimensionality reduction, clustering, marker-gene identification, cell-type annotation, and validation using CellTypist.

The PBMC10k workflow additionally includes doublet detection using Scrublet and a systematic comparison of Leiden clustering resolutions.

The main objective is to identify major immune cell populations, explore cellular heterogeneity, and compare manual cell-type annotations with reference-based predictions.

## Project Objectives

- Perform quality control and preprocessing of single-cell gene-expression data.
- Identify highly variable genes (HVGs).
- Apply PCA for dimensionality reduction.
- Visualize cellular structure using UMAP.
- Identify cell populations using Leiden clustering.
- Detect marker genes for individual clusters.
- Annotate cell populations using marker-gene expression.
- Validate manual annotations using CellTypist.
- Evaluate clustering resolution and annotation agreement.
- Save processed datasets, figures, and result tables.

## Datasets

### 1. PBMC3k

The PBMC3k dataset contains single-cell gene-expression profiles from peripheral blood mononuclear cells.

| Property | Value |
|---|---:|
| Final cells | 2,638 |
| Clustering method | Leiden |
| Selected resolution | 0.8 |
| Final annotations | 9 cell types |
| CellTypist broad-class agreement | 95.64% |

### 2. PBMC10k

The PBMC10k dataset is the 10x Genomics dataset **10k PBMCs from a Healthy Donor (v3 chemistry)**.

| Property | Value |
|---|---:|
| Initial cells | 11,769 |
| Initial genes | 33,538 |
| Cells after QC | 10,604 |
| Cells after doublet removal | 10,116 |
| Genes after filtering | 20,137 |
| Highly variable genes | 2,000 |
| Final Leiden clusters | 19 |
| Selected Leiden resolution | 0.8 |
| Final annotated cell types | 14 |

Dataset source: [10x Genomics Datasets](https://www.10xgenomics.com/datasets)

## Repository Structure

```text
PBMC-Scanpy-Project/
│
├── data/
│   ├── PBMC3k/
│   │   ├── raw/
│   │   └── processed/
│   │       └── pbmc3k_annotated.h5ad
│   │
│   └── PBMC10k/
│       ├── raw/
│       └── processed/
│           └── pbmc10k_annotated.h5ad
│
├── notebooks/
│   ├── PBMC3k_Analysis.ipynb
│   └── PBMC10k_Analysis.ipynb
│
├── results/
│   ├── PBMC3k/
│   │   ├── figures/
│   │   └── tables/
│   │
│   └── PBMC10k/
│       ├── figures/
│       └── tables/
│
├── README.md
├── .gitignore
└── requirements.txt
```

The raw datasets are kept separate from processed data. Each dataset has its own analysis notebook and results directory.

## Tools and Technologies

| Tool / Library | Purpose |
|---|---|
| Python | Main programming language |
| Scanpy | Single-cell RNA-seq analysis |
| AnnData | Storage and management of expression data |
| NumPy | Numerical computations |
| Pandas | Data manipulation and result tables |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| SciPy | Scientific computing |
| Scikit-learn | Dimensionality reduction and evaluation metrics |
| Scrublet | Doublet detection in PBMC10k |
| CellTypist | Reference-based cell-type annotation |
| Leiden | Graph-based clustering |
| Jupyter Notebook | Interactive analysis in VS Code |

## Analysis Workflow

The two datasets were analyzed independently. Their workflows share the major analysis steps, with additional doublet detection and clustering evaluation performed for PBMC10k.

### 1. Data Loading

- Loaded gene-expression matrices and associated metadata.
- Created AnnData objects for downstream analysis.
- Examined the initial number of cells and genes.

### 2. Quality Control

Quality control was performed using standard single-cell RNA-seq metrics:

- Number of genes detected per cell.
- Total counts per cell.
- Percentage of mitochondrial gene expression.

For PBMC10k, median absolute deviation (MAD)-based thresholds were used to identify potential outliers.

The median mitochondrial percentage was approximately 9.15%, so a conventional 5% mitochondrial cutoff was not appropriate for this dataset. The upper mitochondrial threshold was approximately 16.38%.

| PBMC10k QC statistic | Result |
|---|---:|
| Initial cells | 11,769 |
| Cells retained after QC | 10,604 |
| Cells removed | 1,165 |
| Retention percentage | 90.1% |

### 3. Gene Filtering and Normalization

- Filtered genes detected in fewer than three cells.
- Preserved raw filtered counts in an AnnData layer.
- Normalized counts to a total of 10,000 counts per cell.
- Applied log1p transformation.
- Selected 2,000 highly variable genes for PBMC10k.

### 4. Doublet Detection — PBMC10k

Scrublet was used to identify potential doublets in PBMC10k.

| Metric | Result |
|---|---:|
| Cells evaluated | 10,604 |
| Predicted doublets | 488 |
| Predicted doublet percentage | 4.60% |
| Automatic threshold | 0.19 |
| Final singlets | 10,116 |

The predicted doublets were removed before the final dimensionality reduction, clustering, and annotation workflow.

### 5. Dimensionality Reduction

Principal Component Analysis (PCA) was performed on highly variable genes.

UMAP was used to visualize the low-dimensional representation of the cells.

For PBMC10k, the first 20 principal components were used for neighborhood graph construction.

The PCA cumulative explained-variance analysis showed diminishing returns as additional components were included. The choice of 20 PCs was based on this pattern and the practical requirements of downstream analysis.

### 6. Neighborhood Graph and Leiden Clustering

A nearest-neighbor graph was constructed using the PCA representation.

Leiden clustering was applied to identify groups of transcriptionally similar cells.

For PBMC10k, the following resolutions were evaluated:

| Resolution | Number of clusters | Smallest cluster | Largest cluster |
|---:|---:|---:|---:|
| 0.3 | 14 | 25 | 2,147 |
| 0.5 | 17 | 25 | 2,105 |
| **0.8** | **19** | **25** | **1,159** |
| 1.0 | 19 | 25 | 1,179 |

Adjusted Rand Index (ARI) and Normalized Mutual Information (NMI) were calculated to compare clustering assignments.

The comparison between resolutions 0.8 and 1.0 produced:

- ARI: 0.9672
- NMI: 0.9731

Both resolutions produced 19 clusters and highly similar assignments. Resolution 0.8 was selected as a reasonable balance between cluster separation and avoiding unnecessary subdivision.

### 7. Marker-Gene Identification

Differentially expressed marker genes were identified for individual Leiden clusters using the Wilcoxon rank-sum test.

Marker-gene analysis was used to investigate cluster identities and support manual cell-type annotation.

The results were explored using:

- Ranked marker-gene tables.
- Dotplots.
- Expression patterns of established immune-cell markers.

### 8. Manual Cell-Type Annotation

Cell identities were assigned based on marker-gene expression and cluster-level biological interpretation.

#### PBMC3k annotations

The final PBMC3k analysis contains nine annotated populations:

1. T cells (IL7R+)
2. B cells
3. Classical monocytes
4. Non-classical monocytes
5. NK cells
6. CD8 T cells
7. FCER1A+ dendritic-like cells
8. Platelet-associated cells

The two T-cell clusters annotated as T cells (IL7R+) are counted separately at the cluster level but share the same cell-type label.

#### PBMC10k annotations

The final PBMC10k analysis contains 14 manually annotated cell types:

1. Classical monocytes
2. T cells
3. CD4-like T cells
4. Naive B cells
5. GZMK+ effector-memory T cells
6. Cytotoxic T cells
7. NK cells
8. B cells
9. CD8 T cells
10. FCGR3A+ monocytes
11. Conventional dendritic cells
12. Platelets
13. Plasmacytoid dendritic cells
14. Hematopoietic progenitor-like cells

The final annotations were saved in the processed AnnData object.

### 9. CellTypist Validation

CellTypist majority voting was used as an independent reference-based comparison for manual annotations.

The comparison was performed at two levels:

**Fine-grained comparison**

Manual cell-type labels were compared with CellTypist predicted cell types using contingency tables and row-normalized percentages.

**Coarse cell-type comparison**

Cell populations were grouped into broad lineages:

- B cells
- Dendritic cells
- Monocytes
- NK cells
- Platelets
- Progenitor cells
- T cells

The PBMC10k broad-lineage comparison produced:

| Broad cell type | Agreement |
|---|---:|
| B cells | 99.79% |
| Dendritic cells | 99.15% |
| Monocytes | 99.97% |
| NK cells | 99.45% |
| Platelets | 61.00% |
| Progenitor cells | 100.00% |
| T cells | 99.09% |

**Overall coarse agreement: 99.13%.**

The platelet population showed the largest disagreement and was examined further using marker-gene expression.

The GZMK+ effector-memory T-cell population was predominantly predicted as MAIT cells by CellTypist. However, the marker analysis supported a T-cell identity with GZMK expression, so the more cautious manual label was retained.

CellTypist predictions were treated as supporting evidence rather than absolute ground truth.

## Results

### PBMC3k

- Final annotated dataset contains 2,638 cells.
- Nine cluster-level annotations were assigned.
- CellTypist broad-class agreement was 95.64%.
- The final annotated AnnData object and associated figures and tables were saved.

### PBMC10k

- 10,116 singlet cells retained after QC and doublet removal.
- 2,000 highly variable genes selected.
- 19 Leiden clusters identified at resolution 0.8.
- 14 final manually annotated cell types.
- Overall coarse CellTypist agreement of 99.13%.
- Leiden resolution comparison supported the selection of resolution 0.8.
- Marker-gene analysis was used to investigate ambiguous cell populations.

## Saved Results and Visualizations

### PBMC3k

The `results/PBMC3k/` directory contains the figures and tables generated during the PBMC3k analysis, including QC, dimensionality reduction, clustering, marker-gene analysis, and annotation results.

### PBMC10k

#### Figures

The following seven figures are saved in `results/PBMC10k/figures/`:

| Figure | Description |
|---|---|
| `pbmc10k_final_annotated_umap.png` | Final UMAP with 14 annotated cell types |
| `pbmc10k_celltype_marker_dotplot.png` | Marker-gene expression across cell types |
| `pbmc10k_qc_violin_plots.png` | QC metric distributions |
| `pbmc10k_pca_cumulative_variance.png` | PCA cumulative explained variance |
| `pbmc10k_leiden_resolution_comparison.png` | UMAP comparison of four Leiden resolutions |
| `pbmc10k_coarse_celltype_agreement_heatmap.png` | Broad-lineage annotation agreement |
| `pbmc10k_fine_grained_celltype_agreement_heatmap.png` | Fine-grained annotation comparison |

#### Tables

The following nine tables are saved in `results/PBMC10k/tables/`:

| File | Description |
|---|---|
| `pbmc10k_cell_type_distribution.csv` | Final cell-type counts |
| `pbmc10k_manual_vs_celltypist.csv` | Fine-grained comparison counts |
| `pbmc10k_manual_vs_celltypist_row_normalized.csv` | Fine-grained row percentages |
| `pbmc10k_coarse_celltype_agreement.csv` | Broad-lineage comparison counts |
| `pbmc10k_coarse_celltype_agreement_row_normalized.csv` | Broad-lineage row percentages |
| `pbmc10k_coarse_agreement_summary.csv` | Overall coarse agreement |
| `pbmc10k_leiden_resolution_comparison.csv` | Cluster counts and sizes by resolution |
| `pbmc10k_leiden_clustering_similarity.csv` | ARI and NMI comparison |
| `pbmc10k_pca_explained_variance.csv` | Individual and cumulative PCA variance |

## Processed Data

The final annotated datasets are stored in AnnData (`.h5ad`) format:

| Dataset | File |
|---|---|
| PBMC3k | `data/PBMC3k/processed/pbmc3k_annotated.h5ad` |
| PBMC10k | `data/PBMC10k/processed/pbmc10k_annotated.h5ad` |

These files contain processed expression data and cell-level annotations for downstream analysis.

Raw datasets are not included in the repository.

## Installation and Reproducibility

### Requirements

- Python 3.13
- VS Code
- Jupyter Notebook support
- Scanpy and its dependencies

Install the project dependencies using:

```bash
pip install -r requirements.txt
```

### Running the Analysis

1. Clone or download the repository.
2. Open the project folder in VS Code.
3. Select a Python environment with the required dependencies.
4. Open the desired notebook:
   - `notebooks/PBMC3k_Analysis.ipynb`
   - `notebooks/PBMC10k_Analysis.ipynb`
5. Download the corresponding raw dataset from its original source.
6. Place the raw files in the appropriate `data/PBMC3k/raw/` or `data/PBMC10k/raw/` directory.
7. Execute the notebook cells sequentially.

The notebooks save processed datasets, figures, and tables in the project directories.

## Limitations

- Cell-type annotation is based on marker-gene expression and computational predictions; it does not replace experimental validation.
- CellTypist predictions depend on the reference model and its cell-type definitions.
- Broad-lineage agreement can be high even when fine-grained cell-type labels differ.
- The platelet population showed lower CellTypist agreement and requires cautious interpretation.
- The GZMK+ effector-memory T-cell population showed disagreement with CellTypist's MAIT-cell prediction.
- Leiden clustering results depend on preprocessing, neighborhood graph construction, and resolution settings.
- PCA explained variance alone does not establish the optimal number of principal components.
- The analysis uses publicly available datasets and does not include independent experimental validation.

## Future Directions

Potential extensions of this project include:

- Differential expression analysis between selected cell populations.
- Pathway and gene-set enrichment analysis.
- Pseudotime and trajectory analysis.
- Cell-cell communication analysis.
- Integration of additional PBMC datasets.
- Comparative analysis of cell populations across donors and conditions.

## Author

**Shrikant Patil**

B.Tech Bioengineering  
Indian Institute of Technology Jodhpur

## Acknowledgements

- [10x Genomics](https://www.10xgenomics.com/) for publicly available single-cell datasets.
- [Scanpy](https://scanpy.readthedocs.io/) for the single-cell analysis framework.
- [CellTypist](https://www.celltypist.org/) for reference-based cell-type annotation.
- The developers and maintainers of the open-source Python scientific computing ecosystem.
