---
title: "Probabilistic Transformers for Generative Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05810"
tags: ["ProbFormer", "不确定性传播", "视觉生成"]
---

# Probabilistic Transformers for Generative Models

提出ProbFormer将token表示为高斯并解析传播不确定性，用于图像/视频精修与多样化。

[阅读原文](https://arxiv.org/abs/2612.05810)

## 内容

arXiv:2612.05810v1 Announce Type: new
Abstract: Transformers process information through deterministic token representations, leaving their associated uncertainty implicit. We introduce Probabilistic Transformers (ProbFormer), which explicitly represent and propagate token-level uncertainty without additional training. Each probabilistic token is modeled as a Gaussian centered at its original deterministic representation, with variance characterizing its uncertainty. We then analytically propagate this uncertainty through pretrained Transformer blocks as an auxiliary state while preserving the original deterministic operations. In visual generation, this propagated uncertainty enables fine-grained control across three tasks: image refinement, video refinement, and image diversification. Empirically, we observe that high-uncertainty regions closely align with visible artifacts, suggesting that token-level uncertainty faithfully captures localized instability. ProbFormer consistently outperforms state-of-the-art baselines across diverse benchmarks, confirming that its propagated uncertainty provides informative signals beyond deterministic features.
