---
title: "Reconstructing Gene Expression Fields from Histology"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36376"
tags: ["Carta", "空间转录组", "基因表达场"]
---

# Reconstructing Gene Expression Fields from Histology

Carta把组织学预测空间基因表达建模为形态条件表达场重建，在16个器官任务提升平均PCC。

[阅读原文](https://arxiv.org/abs/2611.36376)

## 内容

arXiv:2611.36376v1 Announce Type: new
Abstract: Spatial transcriptomics links gene expression to tissue morphology, but sequencing-based assays remain too costly and labor-intensive for routine profiling at scale. This has motivated a growing line of work on inferring spatial expression from standard hematoxylin-and-eosin (H&E) histology. Current methods, however, remain largely tied to assay-indexed prediction: they estimate expression at measured locations, with spatial context primarily used to inform predictions defined at those locations. This view is misaligned with how molecular signal is organized in tissue. Gene expression is not a set of isolated measurements, but a morphology-conditioned expression field shaped by regional tissue structure and resolved through local transcriptional variation. We formulate histology-based spatial gene expression prediction as field reconstruction. Carta reconstructs a morphology-conditioned expression field over the measured spatial coordinates of a spatial transcriptomics assay. It first estimates regional expression states from histology and then refines local expression by propagating information across nearby measured locations. To move beyond losses evaluated independently at sampled coordinates, Carta employs a bidirectional conditional transport objective to shape gene-expression distributions across the reconstruction hierarchy, improving the preservation of sparse expression signals and heterogeneity. Across 16 organ-specific prediction tasks, Carta improves average PCC over the UNI baseline and the strongest baseline. It is particularly effective for sparse genes and spatially localized expression patterns, whose weak but structured variations can be under-represented by coordinate-level regression. These results show that morphology-conditioned field reconstruction provides a principled formulation for spatial expression prediction when direct molecular profiling is impractical.
