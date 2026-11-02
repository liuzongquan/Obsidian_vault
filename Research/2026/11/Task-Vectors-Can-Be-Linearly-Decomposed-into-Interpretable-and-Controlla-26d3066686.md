---
title: "Task Vectors Can Be Linearly Decomposed into Interpretable and Controllable Components"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.41743"
tags: ["Task Vectors", "任务识别", "可解释控制"]
---

# Task Vectors Can Be Linearly Decomposed into Interpretable and Controllable Components

将任务向量分解为任务识别、任务学习与残差分量，用贝叶斯优化搜索干预方向，效果优于原始任务向量。

[阅读原文](https://arxiv.org/abs/2610.41743)

## 内容

arXiv:2610.41743v1 Announce Type: cross
Abstract: Task Vectors (TVs) provide a compact way to steer large language models, but they are typically treated as atomized directions merely extracted from hidden states, leaving their internal functional structure poorly understood. Motivated by prior work that decomposes in-context learning into Task Recognition (TR) and Task Learning (TL), we ask whether a single TV can likewise be decomposed into functionally meaningful components. We formulate a TR/TL-based decomposition from candidate-label unembeddings, separating each TV into TR, TL, and residual components, and try to optimize the TR and TL coefficients using Bayesian optimization for more effective intervention. We evaluate this formulation across multiple model families, classification tasks, and both instruction- and demonstration-based TVs. Across these settings, TR/TL-based optimization identifies intervention directions that outperform the original TVs. Although optimization over random directions can also improve performance, TR/TL-based search yields more reliable gains, particularly for instruction-based TVs. Moreover, isolated interventions on the decomposed components produce distinct logit-level effects that are consistent with their intended functional roles. Together, these results suggest that TVs are not monolithic steering directions, but can be decomposed into functionally meaningful components that support both interpretation and control.
