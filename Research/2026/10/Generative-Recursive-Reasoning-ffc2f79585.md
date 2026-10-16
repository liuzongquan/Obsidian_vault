---
title: "Generative Recursive Reasoning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.19376"
tags: ["GRAM", "递归推理", "概率多轨迹"]
---

# Generative Recursive Reasoning

提出GRAM将递归潜变量推理变为概率多轨迹计算，支持多假设与推理时扩展，在结构化推理与约束满足任务优于确定性基线。

[阅读原文](https://arxiv.org/abs/2605.19376)

## 内容

arXiv:2605.19376v4 Announce Type: replace
Abstract: How should future neural reasoning systems implement extended computation? Recursive Reasoning Models (RRMs) offer a promising alternative to autoregressive sequence extension by performing iterative latent-state refinement with shared transition functions. Yet existing RRMs are largely deterministic, following a single latent trajectory and converging to a single prediction. We introduce Generative Recursive reAsoning Models (GRAM), a framework that turns recursive latent reasoning into probabilistic multi-trajectory computation. GRAM models reasoning as a stochastic latent trajectory, enabling multiple hypotheses, alternative solution strategies, and inference-time scaling through both recursive depth and parallel trajectory sampling. This yields a latent-variable generative model supporting conditional reasoning via $p\_\theta(y \mid x)$ and, with fixed or absent inputs, unconditional generation via $p\_\theta(x)$. Trained with amortized variational inference, GRAM improves over deterministic recurrent and recursive baselines on structured reasoning and multi-solution constraint satisfaction tasks, while demonstrating an unconditional generation capability. https://ahn-ml.github.io/gram-website
