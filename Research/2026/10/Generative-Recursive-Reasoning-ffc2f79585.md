---
title: "Generative Recursive Reasoning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-17T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.19376"
tags: ["GRAM", "递归推理", "潜变量生成"]
---

# Generative Recursive Reasoning

GRAM把递归潜状态推理变为多轨迹概率计算，支持推理深度与并行采样扩展，在结构化推理任务上优于确定性基线。

[阅读原文](https://arxiv.org/abs/2605.19376)

## 内容

arXiv:2605.19376v4 Announce Type: replace
Abstract: How should future neural reasoning systems implement extended computation? Recursive Reasoning Models (RRMs) offer a promising alternative to autoregressive sequence extension by performing iterative latent-state refinement with shared transition functions. Yet existing RRMs are largely deterministic, following a single latent trajectory and converging to a single prediction. We introduce Generative Recursive reAsoning Models (GRAM), a framework that turns recursive latent reasoning into probabilistic multi-trajectory computation. GRAM models reasoning as a stochastic latent trajectory, enabling multiple hypotheses, alternative solution strategies, and inference-time scaling through both recursive depth and parallel trajectory sampling. This yields a latent-variable generative model supporting conditional reasoning via $p\_\theta(y \mid x)$ and, with fixed or absent inputs, unconditional generation via $p\_\theta(x)$. Trained with amortized variational inference, GRAM improves over deterministic recurrent and recursive baselines on structured reasoning and multi-solution constraint satisfaction tasks, while demonstrating an unconditional generation capability. https://ahn-ml.github.io/gram-website
