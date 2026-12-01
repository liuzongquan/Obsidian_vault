---
title: "Explainability-Guided History Distillation for Efficient Sequential Recommendation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40045"
tags: ["序列推荐", "可解释蒸馏", "推理加速"]
---

# Explainability-Guided History Distillation for Efficient Sequential Recommendation

用事后归因分数离线压缩用户交互历史，免重训降低推理FLOPs且优于近期截断11.5%。

[阅读原文](https://arxiv.org/abs/2611.40045)

## 内容

arXiv:2611.40045v1 Announce Type: cross
Abstract: Sequential recommendation models, spanning self-attention based Transformer architectures to state-space models, rely on processing complete interaction histories, incurring inference costs that scale with sequence length. While efficient attention variants and heuristic truncation mitigate this computational footprint, they overlook internal model attribution signals and neglect the efficiency gains achievable by distilling the raw interaction sequence itself. To bridge this gap, we propose explainability-driven sequence distillation, a retraining-free framework that leverages post-hoc attribution methods to score each interaction's predictive contribution. By retaining only the highest-scoring positions, our framework compresses user histories offline, enabling shorter sequences to accelerate online inference without altering underlying model parameters. Across four dataset configurations and four architectural paradigms, including autoregressive, bidirectional, state-space, and long-sequence backbones, Integrated Gradient-based sequence distillation preserves or improves ranking quality while substantially reducing inference GFLOPs, outperforming recency-based truncation by an average of 11.5% across all evaluated settings. Crucially, even on benchmarks with extreme temporal recency bias, our approach matches or exceeds recency truncation in the performance-efficiency trade-off, an advantage that widens under noisy input sequences. These findings demonstrate that post-hoc explainability, traditionally restricted to model interpretation, serves as a general, retraining-free principle for distilling raw input contexts and reducing online serving costs in sequential recommendation.
