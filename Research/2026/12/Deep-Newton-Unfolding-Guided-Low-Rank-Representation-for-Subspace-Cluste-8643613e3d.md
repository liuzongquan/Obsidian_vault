---
title: "Deep Newton Unfolding Guided Low-Rank Representation for Subspace Clustering"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05296"
tags: ["LRRDNN", "低秩表示", "子空间聚类"]
---

# Deep Newton Unfolding Guided Low-Rank Representation for Subspace Clustering

提出半光滑牛顿深度展开网络LRRDNN/LRRDNN+求解低秩表示，用于子空间聚类。

[阅读原文](https://arxiv.org/abs/2612.05296)

## 内容

arXiv:2612.05296v1 Announce Type: new
Abstract: Low-rank representation (LRR) has been widely recognized as a powerful tool for image processing and machine learning tasks. Nevertheless, conventional LRR solvers suffer from tedious manual parameter tuning and enormous iterative optimization, while existing data-driven LRR networks are predominantly deep unfolding architectures guided by first-order methods. To address these limitations, this paper develops two efficient semismooth Newton-based deep unfolding networks for solving LRR. Technically, we first derive an efficient semismooth Newton algorithm within the augmented Lagrangian framework, which is subsequently unfolded into an end-to-end trainable deep network, dubbed LRRDNN, to enable automatic parameter learning. On this basis, we further present an enhanced variant called LRRDNN+, where iterative Newton-direction solvers with proximal mappings are replaced by lightweight learnable modules. Extensive experiments demonstrate that the proposed LRRDNN and LRRDNN+ achieve competitive performance in subspace clustering. The source code is publicly available at https://github.com/xianchaoxiu/LRRDNN
