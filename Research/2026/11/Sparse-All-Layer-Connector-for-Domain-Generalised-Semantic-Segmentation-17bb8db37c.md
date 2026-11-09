---
title: "Sparse All-Layer Connector for Domain Generalised Semantic Segmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.15660"
tags: ["SALC", "域泛化分割", "稀疏连接"]
---

# Sparse All-Layer Connector for Domain Generalised Semantic Segmentation

提出SALC稀疏全层连接器，跨不同深度融合基础模型特征，提升域泛化语义分割。

[阅读原文](https://arxiv.org/abs/2610.15660)

## 内容

arXiv:2610.15660v2 Announce Type: replace
Abstract: Domain generalised semantic segmentation (DGSS) has recently benefited from combining multiple foundation models, such as vision-language and vision foundation models, to leverage their diverse representations for generalisation. Existing multi-model approaches share a common design choice: cross-model fusion is restricted to depth-aligned layers, implicitly assuming that mutually beneficial information resides at the same depth across models. However, foundation models pretrained under different objectives may develop distinct representation hierarchies, making the optimality of depth-aligned fusion questionable. Moreover, we observe that the foundation models exhibit different depth-wise domain sensitivity. Motivated by these observations, we propose a Sparse All-Layer Connector (SALC) that enables each layer to access information from preceding layers of another model. As the number of accessible layers grows with depth, dense aggregation may hurt generalisation. SALC therefore learns to adaptively select a sparse subset of informative layers. We further introduce a candidate dropout regularisation that strengthens sparsity and encourages SALC to explore diverse layers, leading to more robust selection. Across four foundation model combinations and three DGSS evaluation settings, the proposed design demonstrates stronger generalisation than conventional depth-aligned fusion. The code is available at https://github.com/RuoyuGuo/SALC.
