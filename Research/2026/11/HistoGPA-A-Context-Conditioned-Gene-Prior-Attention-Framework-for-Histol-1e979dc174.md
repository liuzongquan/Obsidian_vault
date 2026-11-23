---
title: "HistoGPA: A Context-Conditioned Gene-Prior Attention Framework for Histology-Based Spatial Gene Expression Prediction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.24364"
tags: ["HistoGPA", "空间基因表达", "基因先验"]
---

# HistoGPA: A Context-Conditioned Gene-Prior Attention Framework for Histology-Based Spatial Gene Expression Prediction

提出HistoGPA，用切片级组织表征调制预训练基因嵌入；HEST-1k十项任务基因Pearson达0.300，高于基线0.260。

[阅读原文](https://arxiv.org/abs/2607.24364)

## 内容

arXiv:2607.24364v2 Announce Type: replace
Abstract: Spatial transcriptomics is costly, motivating the prediction of spatial gene expression from routine hematoxylin and eosin (H&E) slides. Existing methods use tissue context to refine visual features but keep pretrained gene priors fixed across specimens. Since the relevance of such a prior may vary with tissue context, we propose HistoGPA, which conditions the gene prior itself on the slide being analyzed. A slide-level histological representation modulates a memory of pretrained gene embeddings before each spatial location queries it through cross-attention, and also gates context into the local features. Across ten cancer-specific tasks from HEST-1k, HistoGPA achieves a macro-averaged gene-wise Pearson correlation of 0.300 on the HEST-Bench genes, compared with 0.260 for the strongest of four recent methods. Capacity-matched ablations demonstrate the importance of slide-specific information and show that conditioning the gene prior provides benefits beyond visual context modulation, while pretrained gene embeddings outperform random tokens.
