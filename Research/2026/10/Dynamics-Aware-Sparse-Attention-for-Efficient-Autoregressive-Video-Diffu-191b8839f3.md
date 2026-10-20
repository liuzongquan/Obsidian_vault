---
title: "Dynamics-Aware Sparse Attention for Efficient Autoregressive Video Diffusion"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.26262"
tags: ["DASA", "自回归视频扩散", "稀疏注意力"]
---

# Dynamics-Aware Sparse Attention for Efficient Autoregressive Video Diffusion

论文提出动力学感知稀疏注意力DASA，按运动动静区域压缩KV缓存与分配算力，自回归视频生成加速2.16倍。

[阅读原文](https://arxiv.org/abs/2610.26262)

## 内容

arXiv:2610.26262v1 Announce Type: new
Abstract: Autoregressive Diffusion Transformers have emerged as a powerful paradigm for long video generation. However, they are often constrained by prohibitive computational overhead and substantial memory footprints. This inefficiency arises from dense computation mechanisms that allocate uniform processing resources across all spatiotemporal regions, failing to leverage the inherent temporal redundancy of video where motion is typically confined to sparse areas. In this paper, we propose Dynamics-Aware Sparse Attention (DASA), a unified framework that shifts from dense computation to sparse, motion-driven generation to eliminate both storage and computational redundancies. Inspired by video codec principles, our approach explicitly decouples video content into dynamic and static regions. To mitigate memory bottlenecks, we selectively compress the historical KV cache by retaining only dynamic features within the generated chunk. Furthermore, to reduce computational overhead, we employ a region-level computation allocation strategy based on localized dynamics. Additionally, a dynamics-guided distillation method is introduced to enhance performance via a lightweight distillation training process. Experiments on VBench demonstrate that our approach accelerates autoregressive video generation by 2.16x, while preserving high visual fidelity.
