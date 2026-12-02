---
title: "GeoGroup: Scalable Geometry-Preserving Dictionary Sharing for LLM Compression"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37838"
tags: ["GeoGroup", "字典共享", "Llama-3-8B"]
---

# GeoGroup: Scalable Geometry-Preserving Dictionary Sharing for LLM Compression

GeoGroup免训练跨层共享稀疏字典并保持各投影激活几何，Llama-3-8B压缩40%仍保留95.5%七任务精度。

[阅读原文](https://arxiv.org/abs/2611.37838)

## 内容

arXiv:2611.37838v2 Announce Type: replace
Abstract: Cross-layer redundancy offers a powerful opportunity to compress large language models, but sharing a representation across projections must account for the different inputs they receive. Existing approaches either fit all members using pooled input statistics, obscuring these differences, or retain projection-specific statistics while restricting sharing to pairs. We introduce GeoGroup, a training-free framework that shares sparse dictionaries across groups of arbitrary size and preserves each projection's activation geometry through a matrix-free preconditioned conjugate-gradient solver. Broader sharing spreads the cost of a dictionary across more projections, freeing storage for richer sparse coefficients. Ablations of grouping, storage allocation, and preconditioning identify consecutive grouping with Jacobi as an effective low-cost default, while pooled preconditioning offers further accuracy at higher cost. At 40% nominal compression of attention and MLP projections, consecutive groups of sixteen retain 95.5% and 97.7% of dense seven-task accuracy on Llama-3-8B and Qwen3.5-9B, improving on GeoPair, a state-of-the-art pairwise factorization method, by 6.11 and 10.01 percentage points. The gains extend to Llama-3.2-1B, Phi-4, and Gemma-3-4B, where GeoGroup improves on GeoPair by 5.23, 6.84, and 10.18 points at the same nominal compression. Selective gate-up compression of Qwen3.8-27B at CR 60% achieves an average accuracy of 74.04%, compared with 74.37% for the dense model, and accelerates full-model decode by 1.13x, demonstrating a practical quality-speed trade-off beyond the primary ablation models.
