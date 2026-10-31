---
title: "AB-Attention: Accurate Block Attention for Accelerating Video Diffusion Transformers"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.39663"
tags: ["AB-Attention", "块稀疏", "视频扩散"]
---

# AB-Attention: Accurate Block Attention for Accelerating Video Diffusion Transformers

提出AB-Attention免训练块稀疏注意力，在高稀疏度下加速视频扩散Transformer。

[阅读原文](https://arxiv.org/abs/2610.39663)

## 内容

arXiv:2610.39663v1 Announce Type: new
Abstract: Video diffusion transformers generate high-quality videos, but the quadratic cost of 3D full attention dominates their inference. Dynamic block-sparse attention reduces this cost by computing exact attention only on key/value blocks selected from current activations. However, its fidelity degrades under aggressive sparsity: blocks are scored from coarse summaries or formed by costly global clustering, pruned blocks vanish from the softmax, and whole tiles are kept or dropped even when only a few of their keys matter. To address these limitations, we propose Accurate Block Attention (AB-Attention), a training-free method that accurately approximates dense attention at high sparsity. Its Intra-Block Clustering Selector (IBCS) estimates block importance faithfully yet cheaply by clustering queries only within each query block, without permuting tokens. Sampling with Inclusion-Probability Weighting (SIP) then samples blocks in proportion to these estimates and reweights them by inverse inclusion probability, so that one pass estimates dense attention rather than truncating it. Finally, its kernel gathers key/value blocks much smaller than a tile into full tensor-core tiles, refining selection at no extra tensor-core cost. On Wan2.1 and HunyuanVideo, AB-Attention skips 89--92\% of attention, whereas the baselines compute 1.8--3.6$\times$ as much, yet it still improves PSNR by up to 4.4~dB over the strongest baseline and achieves up to 2.23$\times$ end-to-end speedup. Our code is available at https://github.com/InfRec-Cardinal/AB-Attention.
