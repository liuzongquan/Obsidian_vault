---
title: "EssentialGIN: a new approach for gene essentiality prediction based on graph isomorphism neural networks"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.07700"
tags: ["EssentialGIN", "基因必需性", "图同构网络"]
---

# EssentialGIN: a new approach for gene essentiality prediction based on graph isomorphism neural networks

提出EssentialGIN，用图同构网络融合PPI拓扑与基因表达等生物数据预测必需基因，在人类数据上优于基线。

[阅读原文](https://arxiv.org/abs/2606.07700)

## 内容

arXiv:2606.07700v3 Announce Type: replace-cross
Abstract: Background: Prediction of essential genes (proteins), is a basic and challenging problem but at the same time very costly and time-consuming in wet-lab experiments. Predicting essential genes, only based on computational methods (to introduce wet-lab candidates) using centrality measures are not accurate and result in large number of false positives; therefore, more complex models such as deep learning and also integration of biological information are used in recent research to identify essential genes.
Methods: In this work we focus on graph isomorphism networks, in order to embed proteins as a node in PPI network to conserve topological features of PPI network, and also integrate biological data such as gene expression data, gene orthology information and gene subcellular localization information, and introduced a deep architecture for predicting essential genes. Graph isomorphism network architecture is modified in this work for embedding node information.
Results: Our experiments proved that the proposed method outperforms baseline centrality-based methods and also machine learning based methods such as Node2Vec, MLP, and also graph attention networks (GAT).
Conclusion: In this paper we observed that using graph isomorphism networks that integrate biological data (as node attributes) and preserve network topology can significantly improve the essential gene prediction accuracy. In simpler organisms such as E. coli and D. melanogaster, methods such as multi-layer perceptron using Node2Vec embedding also performs very good, but in H. sapiens the introduced architecture significantly outperforms deep learning and other graph neural network solutions.
Keywords: Essential gene prediction, graph neural network, graph isomorphism network, PPI network, node embedding
