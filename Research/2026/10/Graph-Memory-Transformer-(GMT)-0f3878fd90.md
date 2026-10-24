---
title: "Graph Memory Transformer (GMT)"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 75
published: "2026-10-24T12:00:00+08:00"
link: "https://arxiv.org/abs/2604.23862"
tags: ["Graph Memory Transformer", "记忆图", "FFN替代"]
---

# Graph Memory Transformer (GMT)

提出GMT，用学习到的质心记忆图与转移矩阵替换Transformer的FFN子层，82.2M参数下训练稳定且结构可解释，但验证困惑度仍落后更大的稠密基线。

[阅读原文](https://arxiv.org/abs/2604.23862)

## 内容

arXiv:2604.23862v4 Announce Type: replace-cross
Abstract: We investigate whether an explicit learned memory graph can replace the Feed-Forward Network (FFN) sublayer in a decoder-only transformer while preserving the surrounding autoregressive architecture. In the proposed graph Memory Transformer (GMT), a memory cell routes token representations over a learned bank of centroids connected by a learned directed transition matrix, while causal self-attention remains unchanged. In the base v7 instantiation, each of 16 transformer blocks contains 128 centroids and a 128 x 128 edge matrix. Each cell uses gravitational source routing and token-conditioned target selection to return a gated displacement from the estimated source memory state toward the target memory state, rather than a retrieved value. The resulting decoder-only language model has 82.2M trainable parameters and no dense FFN sublayers; the evaluated dense GPT-style baseline has 103.0M. It trains stably and exposes centroid usage, transition structure, and source-to-target movement for direct inspection in the forward computation. It trails the larger baseline in validation loss and perplexity (3.5995/36.58 vs. 3.2903/26.85), while showing close zero-shot benchmark behavior under the evaluated setting. These results support the viability and structural interpretability of replacing dense within-token transformation with graph-mediated memory navigation, without claiming state-of-the-art performance. Broader scaling, optimized kernels, and more extensive benchmark evaluation remain for future work.
