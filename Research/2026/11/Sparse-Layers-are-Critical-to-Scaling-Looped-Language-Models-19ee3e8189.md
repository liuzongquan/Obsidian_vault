---
title: "Sparse Layers are Critical to Scaling Looped Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 83
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.09165"
tags: ["Looped-MoE", "稀疏层", "早退"]
---

# Sparse Layers are Critical to Scaling Looped Language Models

对比循环Transformer发现Looped-MoE扩展性更优，循环边界适合作为早退点以降低推理成本。

[阅读原文](https://arxiv.org/abs/2605.09165)

## 内容

arXiv:2605.09165v3 Announce Type: replace-cross
Abstract: Looped language models repeat a set of transformer layers through depth, reducing memory costs and providing natural early-exit points at loop boundaries. However, looped models do not scale as favorably as standard transformers with unique layers. We compare standard and Mixture-of-Experts (MoE) transformers, with and without looping, and find two main results. First, we find Looped-MoE models scale better than the standard baseline while dense looped models do not. We trace this to routing divergence between loops: in Looped-MoE models, different experts are activated on each pass through the same shared layers, recovering expressivity without additional parameters. Our second finding is that looped models have better compute-quality trade-offs with early exits than standard models. Because each loop ends with the same layers that produce the final output, loop boundaries are superior exit points, as confirmed by earlier output convergence at these points. In sum, we provide a clear direction for scaling looped models: a Looped-MoE model with early exits can not only beat standard transformers at scale, but also enable significant memory and inference savings with minimal degradation in quality.
