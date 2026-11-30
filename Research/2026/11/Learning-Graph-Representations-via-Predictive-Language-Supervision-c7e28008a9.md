---
title: "Learning Graph Representations via Predictive Language Supervision"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35168"
tags: ["GL-JEPA", "图表示学习", "语言监督"]
---

# Learning Graph Representations via Predictive Language Supervision

提出GL-JEPA，以冻结文本编码器的连续表示为目标从图状态预测，避免受制于表层语言实现。

[阅读原文](https://arxiv.org/abs/2611.35168)

## 内容

arXiv:2611.35168v1 Announce Type: cross
Abstract: Graph-language pretraining typically relies on autoregressive token prediction or graph-text alignment. Token prediction ties supervision to a particular linguistic realization, while alignment may suppress information that is unnecessary for matching but useful for downstream graph tasks. We introduce GL-JEPA, which uses a frozen Text Encoder to define a continuous target for each description and a Predictor to reconstruct this target from graph states. Predicting the full description latent reduces dependence on surface form while encouraging graph states to capture description information that may otherwise be suppressed by alignment. For downstream adaptation, query conditioning allows the Predictor to extract task-relevant information from frozen graph representations. Compared with token prediction, GL-JEPA improves by 25.2-43.8 percentage points the rate at which two valid descriptions both outrank a negative. In a controlled diagnostic, latent prediction achieves 95.6% probe accuracy on a target-relevant factor, versus 12.7% for alignment with easy negatives. GL-JEPA also outperforms direct alignment on node-, link-, and graph-level tasks and supports query-conditioned graph question answering across nine tasks with a frozen Graph Encoder.
