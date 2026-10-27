---
title: "SATFormer: Learning When to Use Early Value Residuals in Transformers"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.03953"
tags: ["SATFormer", "早期表示复用", "门控"]
---

# SATFormer: Learning When to Use Early Value Residuals in Transformers

用上下文相关门控控制首层value通路访问，130M-1.3B各规模验证损失与零样本准确率均优于基线。

[阅读原文](https://arxiv.org/abs/2605.03953)

## 内容

arXiv:2605.03953v3 Announce Type: replace-cross
Abstract: Recent Transformer architectures expose later layers to representations computed in earlier layers, motivated by the observation that low-level features can become harder to recover as the residual stream is transformed through depth. One such method adds static value residuals: learned mixing coefficients that expose the first-layer value projection V\_1 uniformly across tokens and heads. However, we theorize that the usefulness of $V\_1$ is unlikely to be constant across tokens, heads, and contexts, and therefore treat early-representation reuse as a retrieval problem. Here, we introduce Selective Access Transformer (SATFormer), which preserves the first-layer value pathway while controlling access with a context-dependent gate. Across models from 130M to 1.3B parameters, SATFormer improves validation loss over the static value-residual and Transformer baselines at every evaluated scale, and improves average zero-shot accuracy over both at all four scales. Its strongest gains appear on retrieval-intensive benchmarks, where it improves over static value residuals by approximately 1.5 average points, while maintaining near baseline throughput and memory. Mechanistic analyses suggest sparse, depth-dependent, head-specific, and category-sensitive access patterns, supporting the interpretation that SATFormer learns selective reuse of early representations rather than uniform residual copying. Our code is available at https://github.com/skyegunasekaran/satformer.
