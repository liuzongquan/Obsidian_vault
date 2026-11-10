---
title: "Task Vector Geometry Underlies Dual Modes of Task Inference in Transformers"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.03780"
tags: ["任务向量", "任务推断", "OOD泛化"]
---

# Task Vector Geometry Underlies Dual Modes of Task Inference in Transformers

在受控合成任务上训练小型Transformer，发现分布内行为由任务向量凸组合的贝叶斯任务检索实现，OOD行为通过近正交子空间外推实现。

[阅读原文](https://arxiv.org/abs/2605.03780)

## 内容

arXiv:2605.03780v2 Announce Type: replace-cross
Abstract: Transformers are effective at inferring the latent task from context via two inference modes: recognizing a task seen during training, and adapting to a novel one. Recent interpretability studies have identified from middle-layer representations task-specific directions, or task vectors, that steer model behavior. However, a lack of rigorous foundations hinders connecting internal representations to external model behavior: existing work fails to explain how task-vector geometry is shaped by the training distribution, and what geometry enables out-of-distribution (OOD) generalization. In this paper, we study these questions in a controlled synthetic setting by training small transformers from scratch on latent-task sequence distributions, which allows a principled mathematical characterization. We show that two inference modes can coexist within a single model. In-distribution behavior is governed by Bayesian task retrieval, implemented internally through convex combinations of learned task vectors. OOD behavior, by contrast, arises through extrapolative task learning, whose representations occupy a subspace nearly orthogonal to the task-vector subspace. Taken together, our results suggest that task-vector geometry, training distributions, and generalization behaviors are closely related.
