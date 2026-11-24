---
title: "Particle Belief Representations for Reinforcement Learning under Partial Observability"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.29884"
tags: ["粒子滤波", "信念表示", "部分可观测"]
---

# Particle Belief Representations for Reinforcement Learning under Partial Observability

比较统计摘要、CGF特征和置换不变集合编码作为RL策略输入，Set Transformer配预训练表现最佳。

[阅读原文](https://arxiv.org/abs/2611.29884)

## 内容

arXiv:2611.29884v1 Announce Type: new
Abstract: Particle filters flexibly represent complex, multimodal beliefs but expose them as weighted, unordered sets incompatible with conventional fixed-dimensional policies. We study particle-belief encodings as inputs to reinforcement-learning policies while holding belief estimation and policy optimization fixed. We compare statistical summaries, cumulant-generating-function (CGF) features, and permutation-invariant set encoders. Trainable encoders are learned end-to-end or pretrained through belief reconstruction or task-specific prediction. Across eight tasks, pooling-based set encoders and gradient CGF features are reliable end-to-end, while the Set Transformer achieves the highest performance with appropriate pretraining. Task-specific pretraining helps when its target captures decision-relevant belief structure, whereas reconstruction pretraining and latent alignment provide more selective benefits. For selecting and training particle-belief encoders in partially observable Markov decision processes, our results show that an encoding that reconstructs the belief well is not necessarily a good input for control.
