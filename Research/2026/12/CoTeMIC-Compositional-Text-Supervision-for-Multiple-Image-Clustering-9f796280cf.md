---
title: "CoTeMIC: Compositional Text Supervision for Multiple Image Clustering"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38510"
tags: ["多图像聚类", "文本监督", "CoTeMIC"]
---

# CoTeMIC: Compositional Text Supervision for Multiple Image Clustering

CoTeMIC用组合文本监督训练文本路由器学习准则选择性表示变换，实现多图像聚类最优性能。

[阅读原文](https://arxiv.org/abs/2611.38510)

## 内容

arXiv:2611.38510v1 Announce Type: cross
Abstract: Multiple image clustering aims to discover diverse partitions of an unlabeled image set according to different semantic criteria. Without explicit supervision, existing vision-language model (VLM)-based methods obtain criterion-specific representations for clustering through simple cross-modal mapping mechanisms, which struggle to selectively capture criterion-relevant semantics from VLM image embeddings with entangled attributes. To address this limitation, we explore the potential of text as supervision beyond its conventional role as a semantic reference and propose CoTeMIC, a compositional text-supervised framework for multiple image clustering. Specifically, we construct Full-Target text pairs as compositional text supervision, enabling a text router to learn criterion-selective representation transformations. We further introduce a consistency-guided image adapter to facilitate the application of the text router to the visual domain. Finally, a criterion-specific clustering head is employed to predict cluster assignments. Extensive experiments on diverse datasets demonstrate that CoTeMIC achieves state-of-the-art performance in multiple image clustering.
