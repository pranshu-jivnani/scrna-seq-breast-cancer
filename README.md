# scRNA-seq Analysis of PBMC3k Dataset Using Seurat

## Overview
Single-cell RNA sequencing (scRNA-seq) analysis of the 10x Genomics PBMC3k dataset 
using Seurat in R. This project identifies distinct immune cell populations from 
2,700 peripheral blood mononuclear cells through unsupervised clustering and 
marker gene analysis.

## Research Question
What distinct immune cell populations exist within human peripheral blood, 
and can we identify them computationally from gene expression alone?

## Tools & Technologies
- **Language:** R
- **Key Packages:** Seurat 5.4.0, ggplot2, dplyr, patchwork
- **Dataset:** PBMC3k — 10x Genomics (2,700 cells, 13,714 genes)

## Workflow
1. Data loading and Seurat object creation
2. QC filtering — removed low quality and dying cells (percent.mt > 5%, nFeature < 200 or > 2500)
3. Normalisation — LogNormalize method
4. Highly variable gene selection — top 2,000 genes
5. Scaling and PCA
6. Neighbour graph construction and clustering
7. UMAP dimensionality reduction
8. Marker gene identification with FindAllMarkers
9. Cell type annotation

## Results

### Cell Populations Identified
| Cluster | Cell Type | Key Markers |
|---------|-----------|-------------|
| 0 | Naive CD4+ T cells | CCR7, LEF1 |
| 1 | Monocytes | S100A12, FOLR3 |
| 2 | Memory CD4+ T cells | AQP3, CD40LG |
| 3 | B Cells | LINC00926, VPREB3 |
| 4 | CD8+ T Cells | GZMK, GZMH |
| 5 | NK Cells | CKB, CDKN1C |
| 6 | CD8+/NK Cells | AKR1C3, SH2D1B |
| 7 | Dendritic Cells | SERPINF1, FCER1A |
| 8 | Platelets | LY6G6F |

### UMAP — Annotated Cell Types
![UMAP](outputs/umap_annotated.png)

### Marker Gene Expression
![Dotplot](outputs/dotplot_markers.png)

## Key Findings
- 9 distinct immune cell populations identified from 2,638 high-quality cells
- Clean separation of T cell subsets (Naive CD4+, Memory CD4+, CD8+)
- Rare populations including Dendritic Cells and Platelets successfully identified
- Marker genes align with established literature for each cell type

## Repository Structure
