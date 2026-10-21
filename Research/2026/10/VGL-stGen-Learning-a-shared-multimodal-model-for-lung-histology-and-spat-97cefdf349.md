---
title: "VGL-stGen: Learning a shared multimodal model for lung histology and spatial transcriptomics"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.28266"
tags: ["VGL-stGen", "空间转录组", "医学多模态"]
---

# VGL-stGen: Learning a shared multimodal model for lung histology and spatial transcriptomics

提出VGL-stGen，用配对肺H&E与空间转录组改造医学视觉语言模型，单检查点支持组织与细胞类型分类、基因预测及条件表达补全等十三项评测任务。

[阅读原文](https://arxiv.org/abs/2610.28266)

## 内容

arXiv:2610.28266v1 Announce Type: cross
Abstract: VGL-stGen is a multimodal large language model adapted from a pretrained medical vision-language model using paired lung H&E and spatial transcriptomics with single-cell references. Training integrates image-expression and expression-cell-type pairs, and gene-conditioned pseudo-labels transfer transcriptomic cell-type supervision to histology images. One deployed checkpoint supports thirteen evaluated tasks spanning tissue and cell-type classification, gene prediction and conditional expression completion from combinations of histology, cell identity and observed gene expression. Task-specific decoding produces categorical labels, gene lists and structured expression levels. For conditional completion, fixing queried gene identities and predicting their levels autoregressively improves structured prediction. Controlled adaptation shows that restricting supervision to requested expression-level tokens can further improve image-conditioned completion. Image-permutation experiments indicate that correctly paired histology adds information beyond observed expression. External classification relies partly on computational references with shared annotation lineage, and some H&E sources were exposed during cancer training or model development. Within these conditions, VGL-stGen demonstrates how a medical vision-language backbone can learn from spatial transcriptomics and histology to connect tissue morphology and molecular states through shared generative modeling.
