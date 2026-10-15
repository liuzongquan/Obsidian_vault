---
title: "Dataset-Level Regularization for Joint-Embedding Self-Supervised Learning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.20158"
tags: ["自监督学习", "数据集级正则", "联合嵌入"]
---

# Dataset-Level Regularization for Joint-Embedding Self-Supervised Learning

提出批外正则化，在CPU内存维护数据集级状态，使正则化与批大小解耦，在分类、检索等任务上稳定提升。

[阅读原文](https://arxiv.org/abs/2610.20158)

## 内容

arXiv:2610.20158v1 Announce Type: new
Abstract: Self-supervised joint embedding learning aligns representations of augmented views while regularizing their distribution to prevent collapse. Regularization aims to shape the overall representation distribution, but most joint embedding methods restrict its computation to the active minibatch. We propose out-of-batch regularization, which maintains a dataset-level state in CPU memory and uses globally constructed per-instance targets during minibatch training. Evaluated on natural images and biomedical datasets, these anchors approximate the full-dataset regularization gradient more faithfully than conventional minibatch estimation at small batch sizes. Applications to contrastive (SimCLR) and non-contrastive (SIGReg) approaches show consistent improvement over the corresponding in-batch objectives for image classification, minority-class performance under controlled imbalance, instance retrieval, and continued self-supervised pretraining, with the largest gains at small batch sizes. These results suggest that dataset-level regularization can be decoupled from minibatch optimization, making batch size an optimization choice that does not affect the geometry of the regularizer.
