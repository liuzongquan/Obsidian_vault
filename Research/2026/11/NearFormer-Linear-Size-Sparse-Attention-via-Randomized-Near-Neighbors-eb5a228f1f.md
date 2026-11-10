---
title: "NearFormer: Linear-Size Sparse Attention via Randomized Near Neighbors"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.12186"
tags: ["NearFormer", "稀疏注意力", "图Transformer"]
---

# NearFormer: Linear-Size Sparse Attention via Randomized Near Neighbors

NearFormer将全局注意力限制在随机近邻图，实现线性规模的图Transformer。

[阅读原文](https://arxiv.org/abs/2611.12186)

## 内容

arXiv:2611.12186v1 Announce Type: cross
Abstract: Graph transformers can capture long-range interactions, but their quadratic attention cost limits their use on large graphs. We introduce \emph{NearFormer}, a graph transformer whose global attention is restricted to a randomized near-neighbor (NN) graph. NearFormer uses an efficient randomized construction to connect each node to a small number of near neighbors from a broader neighborhood defined by a label-independent feature or spectral geometry. For a fixed retained budget \(k\), the resulting attention support has linear size \(\mathcal{O}(|E|+nk)\). The NN graph is built once by within-bin search and then held fixed. We use these edges as sparse global-attention supports, with optional learned attention biases, while preserving the original graph for local message passing. Experiments on long-range graph benchmarks and synthetic structural tasks show that NearFormer provides a favorable accuracy--scalability trade-off relative to local message passing, dense and sparse attention.
