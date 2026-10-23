---
title: "MixPT: Point Transformer with Interleaved Window and Global Attention"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.31455"
tags: ["MixPT", "点云Transformer", "窗口注意力"]
---

# MixPT: Point Transformer with Interleaved Window and Global Attention

交错窗口与全局注意力，并仅对池化token做全局注意力以降低延迟。

[阅读原文](https://arxiv.org/abs/2610.31455)

## 内容

arXiv:2610.31455v1 Announce Type: new
Abstract: Point cloud transformers aim to capture detailed local geometry and relationships across a scene at a manageable computational cost. Two common approaches are window attention and global attention. They differ in how they enable scene-wide interaction, which refers to information exchange among tokens across a scene. Window attention reduces computational cost by restricting self-attention to groups of tokens called windows; in serialized designs, each window contains a fixed number of consecutive tokens from a spatially ordered sequence. Because each block only directly connects tokens within the same window, information exchange across windows relies on changes in window membership across blocks and hierarchical pooling. Global attention, in contrast, directly connects all tokens within a scene, but computing attention over all token pairs can be costly when the number of tokens is large. To balance computational cost and scene-wide interaction, we introduce MixPT, a point transformer that uses a mix of window and global attention blocks in an interleaved schedule, while retaining a single fixed serialization pattern for its window blocks. For scenes with a large number of tokens, MixPT applies global attention to spatially pooled tokens and returns residual updates to the original-resolution stream. Across indoor and outdoor benchmarks, MixPT achieves competitive accuracy with lower latency than representative window and global attention baselines. We further demonstrate the feasibility of scaling the attention stage in depth by repeating the interleaved pattern of window and global attention blocks.
