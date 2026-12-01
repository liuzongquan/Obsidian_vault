---
title: "Clustering-Friendly Image Representations via Fusion of Global Semantic and Local Relational Embeddings"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.41055"
tags: ["FSRC", "图像聚类", "局部关系"]
---

# Clustering-Friendly Image Representations via Fusion of Global Semantic and Local Relational Embeddings

提出FSRC，融合全局语义与局部关系嵌入，先适配无标签结构再优化图像聚类。

[阅读原文](https://arxiv.org/abs/2611.41055)

## 内容

arXiv:2611.41055v1 Announce Type: new
Abstract: Image-text models such as CLIP provide powerful pre-trained visual features that enable strong zero-shot transfer and have been widely adopted in unsupervised learning. However, for image clustering on specific datasets, representations extracted from foundation models are not always well-suited to the target data distribution, thereby limiting their effectiveness. To address this issue, we propose FSRC, a deep clustering framework that introduces a new paradigm of adapting pretrained representations to unlabeled data structures before optimizing cluster assignments. Specifically, FSRC introduces a Local Relation Encoder (CNN+GAT) to capture relational cues among image patches and generate local relational embeddings, which complement the global semantic embeddings extracted from foundation visual models. These two types of embeddings are integrated through a mutual distillation mechanism that jointly optimizes the global and local clustering heads using distillation, alignment, and entropy losses, promoting consistency and enhancing representational separability. Based on the fused representations, a lightweight clustering classifier is trained with cross-entropy and entropy losses to generate and iteratively refine pseudo-labels, yielding the final clustering assignments. Extensive experiments on 18 benchmark datasets demonstrate that modeling local relational information significantly improves representation separability, as measured by triplet accuracy. FSRC achieves state-of-the-art clustering performance with strong stability across 7 different visual models. Project page: https://zizhjiu.github.io/FSRCPage/
