---
title: "ExCellRep: Explicit Cellular Representations for Biologically Grounded Molecular Prediction from Histology"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.06177"
tags: ["ExCellRep", "细胞表征", "分子标志物预测"]
---

# ExCellRep: Explicit Cellular Representations for Biologically Grounded Molecular Prediction from Histology

提出用显式细胞微环境属性与层次图神经网络从H&E切片预测分子标志物，TCGA-COAD等三数据集MSI AUROC为0.906/0.824/0.850，与病理基础模型相当。

[阅读原文](https://arxiv.org/abs/2612.06177)

## 内容

arXiv:2612.06177v1 Announce Type: new
Abstract: Molecular biomarkers such as microsatellite instability (MSI) and somatic mutations in BRAF and KRAS guide treatment in colorectal cancer. Predicting them from routine H&E slides could offer a faster, low-cost alternative to molecular testing. State of the art approaches rely on high-dimensional visual embeddings, obscuring which cellular and spatial properties drive their decisions. We ask whether such embeddings are necessary at the prediction stage. We introduce ExCellRep, which predicts molecular status from explicit cellular micro environments. Each nucleus is described by named attributes: its type, size, local cellular composition, tissue compartment, and distance to the tumour boundary. Nuclei are connected by contour-aware edges encoding physical proximity, and a hierarchical graph neural network aggregates these local cell graphs into whole-slide predictions. We use pretrained vision models for upstream measurement tools such as cell and tissue detection; no latent image embedding enters the molecular biomarker predictor. ExCellRep achieves MSI AUROCs of 0.906, 0.824, and 0.850 on TCGA-COAD, CPTAC-COAD, and SurGen, performing on par with pathology foundation-model baselines and attaining the highest AUROC on CPTAC-COAD. The same representation remains competitive for BRAF V600E and KRAS mutation prediction. Explicit inputs enable targeted interrogation through graph edits. Matched cell-type deletion produces contrasting control-adjusted responses, while composition-preserving identity swaps demonstrate sensitivity to cellular arrangement. These findings support explicit cellular representations as a competitive basis for molecular prediction with directly testable input dependencies.
