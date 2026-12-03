---
title: "SOM-Gold: Comparative Representation Learning Framework for Hyperspectral Mineral Exploration"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02464"
tags: ["自组织映射", "高光谱", "矿产勘探"]
---

# SOM-Gold: Comparative Representation Learning Framework for Hyperspectral Mineral Exploration

对比自组织映射与降维加k-means在高光谱矿物填图中的表现，前者平衡精度最高。

[阅读原文](https://arxiv.org/abs/2612.02464)

## 内容

arXiv:2612.02464v1 Announce Type: cross
Abstract: Unsupervised machine learning methods have played a prominent role in hyperspectral mineral exploration, where labelled geological data are scarce and expensive to acquire. A conventional approach in this setting is to apply dimensionality reduction followed by a separate clustering step. The Self-Organising Map (SOM) provides an alternative by learning a topology-preserving representation and grouping spectrally similar observations within a single unsupervised framework. In this paper, we present a comparative representation learning framework for hyperspectral mineral exploration, comparing SOMs with selected dimensionality reduction methods combined with $k$-means clustering. The dimensionality reduction methods include principal component analysis (PCA), canonical autoencoders (CAE), and stacked autoencoders (SAE). We utilise EnMAP hyperspectral imagery covering approximately 900~km$^2$ of the Tibooburra gold district in northwestern New South Wales, Australia. Our objective is to discriminate metamorphic Kanimblan basement from surrounding sedimentary cover, where known alluvial gold workings are concentrated around basement margins. The results show that overall accuracy favours the dimentionality reduction with $k$-means approaches (0.879--0.897), largely reflecting the dominance of the Cenozoic cover. In contrast, the SOM achieves the highest balanced accuracy (0.563) and Kanimblan basement recall (0.766), compared with the dimensionality-reduction approaches. These findings demonstrate the importance of exploration-oriented evaluation for unsupervised hyperspectral mapping and highlight the potential of topology-preserving representation learning for reconnaissance mineral exploration.
