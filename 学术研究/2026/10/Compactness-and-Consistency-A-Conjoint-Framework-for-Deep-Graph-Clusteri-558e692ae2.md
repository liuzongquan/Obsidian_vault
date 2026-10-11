---
title: "Compactness and Consistency: A Conjoint Framework for Deep Graph Clustering"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 72
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.11506"
tags: ["CoCo", "图聚类", "低秩嵌入"]
---

# Compactness and Consistency: A Conjoint Framework for Deep Graph Clustering

提出联合紧凑性与一致性的深度图聚类框架CoCo，通过低秩嵌入去噪并在多数据集上超越SOTA。

[阅读原文](https://arxiv.org/abs/2610.11506)

## 内容

arXiv:2610.11506v1 Announce Type: cross
Abstract: Graph clustering is a fundamental task in data analysis, aiming at grouping nodes with similar characteristics in the graph into clusters. This problem has been widely explored using graph neural networks (GNNs) due to their ability to leverage node attributes and graph topology for effective cluster assignments. However, representations learned through GNNs typically struggle to capture global relationships between nodes via local message-passing mechanisms. Moreover, the redundancy and noise inherently present in graph data may easily result in node representations lacking compactness and robustness. To address these issues, we propose a conjoint framework CoCo, which captures compactness and consistency in the learned node representations for deep graph clustering. Technically, our CoCo leverages graph convolutional filters to learn robust node representations from both local and global views, and then encodes them into low-rank compact embeddings, thus effectively removing the redundancy and noise as well as uncovering the intrinsic underlying structure. To further enrich the node semantics, we develop a consistency learning strategy based on compact embeddings to facilitate knowledge transfer from the two perspectives. Our experimental results indicate that our CoCo outperforms state-of-the-art counterparts on various datasets.
