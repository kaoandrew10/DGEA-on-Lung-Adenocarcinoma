# DGEA on Lung Adenocarcinoma

Differential gene expression analysis (DGEA) of **TCGA lung adenocarcinoma (LUAD)** primary tumors compared with adjacent normal lung tissue, using [PyDESeq2](https://pydeseq2.readthedocs.io/).

## Overview

**Question:** Which genes are expressed differently in lung adenocarcinoma tumors than in normal lung tissue?

The notebook downloads gene-level RNA-seq counts, filters low-information genes, checks sample structure with PCA, runs DESeq2, and reports up- and down-regulated genes with a volcano plot.

## Data

| | |
|---|---|
| **Source** | [UCSC Xena](https://xena.ucsc.edu/), GDC Hub, cohort *GDC TCGA Lung Adenocarcinoma (LUAD)* |
| **Dataset** | "STAR - Counts" (gene expression RNA-seq), n = 589 samples |
| **Pipeline** | GDC mRNA quantification: STAR alignment to GRCh38, GENCODE v36 annotation, unstranded gene counts |
| **Units on Xena** | log2(count + 1) |
| **Groups** | Primary tumor (`1`) vs. solid tissue normal (`0`) |

Xena stores counts as log2(count + 1). DESeq2 requires raw integer counts, so values are back-transformed with `2^x − 1` and rounded to integers before analysis.

The data files are not included in this repo. Download them from Xena (see **How to run**).

## Methods

1. **Load and convert counts:** back-transform from log2(count + 1) to integer counts.
2. **Assign groups:** label samples as tumor or normal from their TCGA barcodes.
3. **Gene filtering:** remove low-count genes and inspect the coefficient of variation (CV) across samples. *(TODO: state the exact filter thresholds used.)*
4. **Exploratory analysis:** PCA of samples colored by group.
5. **Differential expression:** PyDESeq2 with design `~ condition`, contrast **tumor vs. normal**. Positive log2 fold change means higher in tumor.
6. **Significance thresholds:** |log2 fold change| > 2 and adjusted p-value (Benjamini–Hochberg) < *(TODO: e.g. 0.05)*.

## Results

- **Final cohort:** *(TODO: n tumor, n normal after filtering)*
- **Differentially expressed genes:** *(TODO: number up-regulated, number down-regulated)*

**Top genes by adjusted p-value**

| Higher in tumor | Lower in tumor |
|---|---|
| SACK1A (FAM83A) | OTUD1 |
| PYCR1 | EPAS1 (HIF-2α) |
| ETV4 | SPAAR (LINC00961) |

- Genes higher in tumors are linked to growth signaling (SACK1A/FAM83A, EGFR/RAS pathway), proline synthesis (PYCR1) and a growth-and-invasion transcription program (ETV4).
- Genes lower in tumors include a tumor-suppressing deubiquitinase (OTUD1), an mTORC1-inhibiting micropeptide (SPAAR) and a hypoxia factor that is highly expressed in normal lung (EPAS1).
- In the PCA, normal samples cluster tightly and tumors are more heterogeneous.

> **Note:** SACK1A is the current HGNC symbol for **FAM83A**; most of the literature uses the older name.

## Repository structure

```
.
├── README.md
├── <notebook_name>.ipynb   # main analysis notebook
└── figures/                # PCA, CV histogram, volcano plot (optional)
```

## How to run

1. Open the notebook in [Google Colab](https://colab.research.google.com/).
2. From UCSC Xena, go to **Data Sets → GDC Hub → GDC TCGA Lung Adenocarcinoma (LUAD)** and download the **STAR - Counts** dataset.
3. Upload the file to your Google Drive and set the data directory path in the notebook.
4. Run all cells. `dds.deseq2()` can take several minutes with ~589 samples.

**Requirements:** Python 3, `pydeseq2`, `pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn`

## Limitations

- Tumor and normal samples come from different numbers of patients and are not paired in this analysis.
- With hundreds of samples, very small differences reach statistical significance, so fold-change thresholds matter more than p-values.
- Tumor purity varies between samples, which can blur tumor–normal differences.

## References

- Love MI, Huber W, Anders S. Moderated estimation of fold change and dispersion for RNA-seq data with DESeq2. *Genome Biology* 15, 550 (2014).
- Muzellec B, et al. PyDESeq2: a Python package for bulk RNA-seq differential expression analysis. *Bioinformatics* 39(9), btad547 (2023).
- Goldman MJ, et al. Visualizing and interpreting cancer genomics data via the Xena platform. *Nature Biotechnology* 38, 675–678 (2020).
- NCI Genomic Data Commons, mRNA Analysis Pipeline: https://docs.gdc.cancer.gov/Data/Bioinformatics_Pipelines/Expression_mRNA_Pipeline/

## Author

Andrew Kao — MS Bioinformatics, San José State University
