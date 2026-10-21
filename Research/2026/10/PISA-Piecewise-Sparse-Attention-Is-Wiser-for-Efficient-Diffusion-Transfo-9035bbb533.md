---
title: "PISA: Piecewise Sparse Attention Is Wiser for Efficient Diffusion Transformers"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2602.01077"
tags: ["PISA", "稀疏注意力", "扩散Transformer"]
---

# PISA: Piecewise Sparse Attention Is Wiser for Efficient Diffusion Transformers

提出免训练的分段稀疏注意力PISA，对非关键块用Taylor展开近似，在Wan2.1-14B与Hunyuan-Video上分别提速1.91倍和2.57倍。

[阅读原文](https://arxiv.org/abs/2602.01077)

## 内容

arXiv:2602.01077v3 Announce Type: replace
Abstract: Diffusion Transformers are fundamental for video and image generation, but their efficiency is bottlenecked by the quadratic complexity of attention. While block sparse attention accelerates computation by attending only critical key-value blocks, it suffers from degradation at high sparsity by discarding context. In this work, we discover that attention scores of non-critical blocks exhibit distributional stability, allowing them to be approximated accurately and efficiently rather than discarded, which is essentially important for sparse attention design. Motivated by this key insight, we propose PISA, a training-free Piecewise Sparse Attention that covers the full attention span with sub-quadratic complexity. Unlike the conventional keep-or-drop paradigm that directly drop the non-critical block information, PISA introduces a novel exact-or-approximate strategy: it maintains exact computation for critical blocks while efficiently approximating the remainder through block-wise Taylor expansion. This design allows PISA to serve as a faithful proxy to full attention, effectively bridging the gap between speed and quality. Experimental results demonstrate that PISA achieves 1.91 times and 2.57 times speedups on Wan2.1-14B and Hunyuan-Video, respectively, while consistently maintaining the highest quality among sparse attention methods. Notably, even for image generation on FLUX, PISA achieves a 1.2 times acceleration without compromising visual quality. Code is available at: https://github.com/xie-lab-ml/piecewise-sparse-attention.
