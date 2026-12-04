---
title: "Gated Fusion of DINOv3 and Radiomics for Clear Cell Renal Carcinoma Classification"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05576"
tags: ["DINOv3", "影像组学", "肾癌分类"]
---

# Gated Fusion of DINOv3 and Radiomics for Clear Cell Renal Carcinoma Classification

评估DINOv3与影像组学门控融合用于透明细胞肾癌CT分类，外部AUC 0.862。

[阅读原文](https://arxiv.org/abs/2612.05576)

## 内容

arXiv:2612.05576v1 Announce Type: new
Abstract: We evaluated patient-specific gated fusion of frozen DINOv3 features and radiomics for distinguishing clear cell renal cell carcinoma from other renal histologies on CT. A KiTS23-derived cohort of 396 patients provided training, validation and internal test sets of 237, 99 and 60 patients, with 111 external patients. Modality weights combined 32 image components and 73 radiomic features before classification. Gated fusion and a matched concatenation comparator used equal tuning budgets and eight seeds. DINOv3+R gated fusion achieved a mean area under the receiver operating characteristic curve (AUC) of 0.779 internally and 0.862 externally, compared with 0.685 and 0.761 for DINOv3 alone. Concatenation achieved 0.775 and 0.865. Radiomics-only logistic regression achieved 0.751 and 0.860. Other comparators included RadioDINO and a frozen three-dimensional ResNet18. Across backbones and cohorts, gating produced small changes of mixed direction relative to concatenation. Permutation and attribution analyses indicated substantial radiomics dependence. Adding radiomics improved discrimination in terms of AUC point estimates and supported model interpretability.
