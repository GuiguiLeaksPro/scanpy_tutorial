# scRNA-seq PBMC3k — Practice Notebook

Practice implementation of the [scanpy PBMC3k tutorial](https://scanpy-tutorials.readthedocs.io/en/latest/pbmc3k.html), reproducing the full single-cell RNA-seq analysis pipeline from raw counts to annotated cell types.

## Pipeline

1. **Quality control** filter low-quality cells (mitochondrial content, gene count thresholds) and lowly expressed genes
2. **Normalization & log-transform** normalize to 10k counts per cell, log1p transform
3. **Highly variable genes** select top 2000 HVGs (Seurat v3)
4. **Dimensionality reduction** PCA => KNN graph => UMAP
5. **Clustering** Leiden algorithm
6. **Annotation** marker gene dotplots, manual cell type labeling

## Dataset

PBMC3k — 2,700 peripheral blood mononuclear cells from a healthy donor (10x Genomics).

Download the raw data:
```python
import scanpy as sc
adata = sc.datasets.pbmc3k()
adata.write_h5ad("data/pbmc3k_raw.h5ad")
```

## Usage

```bash
pip install -r requirements.txt
jupyter notebook ssRNAseq_pbmc3k_practice.ipynb
```

Create the output directory before running:
```bash
mkdir -p write
```
