---
title: "MosaicAttention: Dual-Pooled Sparse Attention for Accelerating Multi-View 3D Geometry Transformers"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05940"
tags: ["MosaicAttention", "稀疏注意力", "3D几何Transformer"]
---

# MosaicAttention: Dual-Pooled Sparse Attention for Accelerating Multi-View 3D Geometry Transformers

提出融合2D均值/最大值池化块路由的稀疏注意力框架，用于多视图3D几何Transformer，128视图下最高2.81倍推理加速且精度持平。

[阅读原文](https://arxiv.org/abs/2612.05940)

## 内容

arXiv:2612.05940v1 Announce Type: new
Abstract: Feed-forward multi-view geometry Transformers estimate camera poses and scene geometry from input images in a single forward pass, leveraging global attention to integrate information across views. However, the quadratic computational complexity of global attention poses a substantial bottleneck for long-sequence inference. Block-sparse attention naturally alleviates this computational burden by reducing the number of attention interactions. Existing approaches often flatten visual tokens into 1D sequences and represent each block through only average statistics with uniform sparsity across all layers, which neglects the 2D spatial layout, salient variations within each block, and layer-dependent sensitivity to block removal, leading to inaccurate block-importance estimation and potential performance loss. Based on these limitations, we propose MosaicAttention, a sparse attention framework that integrates spatially structured 2D average- and maximum-pooled representations to enable more reliable block routing. Theoretically, average pooling preserves regional mean attention logits, and max pooling captures complementary variations within regions, supporting their combination as coarse-grained proxies for token-level interactions over 2D visual regions. Building upon these proxies, we calibrate block importance through dense value-weighted output to obtain block priorities and allocate compute budgets based on both block importance and layer-wise sparsification sensitivity. Extensive experiments across multiple geometry Transformers and 3D prediction tasks demonstrate that MosaicAttention achieves competitive accuracy-efficiency trade-offs compared with existing approaches. At 128 input views, it achieves up to 2.81$\times$ end-to-end inference speedup with 50% sparsity while maintaining competitive performance.
