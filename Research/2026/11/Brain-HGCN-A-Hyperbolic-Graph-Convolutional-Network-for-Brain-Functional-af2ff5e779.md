---
title: "Brain-HGCN: A Hyperbolic Graph Convolutional Network for Brain Functional Network Analysis"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2509.14965"
tags: ["Brain-HGCN", "双曲图网络", "fMRI"]
---

# Brain-HGCN: A Hyperbolic Graph Convolutional Network for Brain Functional Network Analysis

提出基于洛伦兹模型的双曲图注意力网络Brain-HGCN，用符号聚合区分兴奋抑制连接，在两个fMRI数据集优于欧氏基线。

[阅读原文](https://arxiv.org/abs/2509.14965)

## 内容

arXiv:2509.14965v3 Announce Type: replace
Abstract: Functional magnetic resonance imaging (fMRI) reveals complex brain functional networks with hierarchical topologies crucial for cognitive processing. Standard Euclidean Graph Neural Networks (GNNs) often struggle to represent these hierarchical structures without high distortion due to inherent spatial constraints. We propose Brain-HGCN, a geometric deep learning framework based on hyperbolic geometry, which leverages negatively curved space to model brain network hierarchy with high fidelity. Grounded in the Lorentz model, our framework employs a novel hyperbolic graph attention layer with a signed aggregation mechanism to distinctly process excitatory and inhibitory connections. Furthermore, we learn robust graph-level representations via a geometrically principled Fr\'echet mean for graph readout. Experiments on two large-scale fMRI datasets for psychiatric disorder classification demonstrate that Brain-HGCN significantly outperforms state-of-the-art Euclidean baselines. This work highlights the potential of hyperbolic GNNs in computational psychiatry by pioneering a new geometric paradigm for fMRI analysis.
