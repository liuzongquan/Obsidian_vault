---
title: "Why and How: Knowledge-Guided Learning for Cross-Spectral Image Patch Matching"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 69
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2412.11161"
tags: ["KGL-Net", "跨光谱匹配", "难负样本挖掘"]
---

# Why and How: Knowledge-Guided Learning for Cross-Spectral Image Patch Matching

KGL-Net打通描述子与度量学习，引入度量分支难负样本挖掘，跨光谱匹配达SOTA。

[阅读原文](https://arxiv.org/abs/2412.11161)

## 内容

arXiv:2412.11161v2 Announce Type: replace
Abstract: Recently, cross-spectral image patch matching based on feature relation learning has attracted extensive attention. However, existing methods focus on mining richer feature relations by building complex relation extraction structures. Meanwhile, performance bottlenecks have gradually emerged. To address this, we make the first attempt to explore a stable and efficient bridge between descriptor learning and metric learning, and construct a Knowledge-Guided Learning Network (KGL-Net), which achieves significant performance improvements while abandoning complex network structures. Specifically, we find that there is feature extraction consistency between metric learning based on feature difference learning and descriptor learning based on Euclidean distance. This provides the foundation for bridge building. To ensure the stability and efficiency of the constructed bridge, on the one hand, we conduct an in-depth exploration of 20 combined network architectures. On the other hand, a feature-guided loss is constructed to achieve mutual guidance of features. In addition, unlike existing methods, we consider that the feature mapping ability of the metric branch should receive more attention. Therefore, a hard negative sample mining for metric learning (HNSM-M) strategy is constructed. To the best of our knowledge, this is the first time that hard negative sample mining for metric networks has been implemented and brings significant performance gains. Extensive experimental results show that our KGL-Net achieves SOTA performance in multiple cross-spectral image patch matching datasets. Our code is available at https://github.com/YuChuang1205/KGL-Net
