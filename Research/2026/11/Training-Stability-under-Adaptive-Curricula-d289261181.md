---
title: "Training Stability under Adaptive Curricula"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.08787"
tags: ["UED", "自适应课程", "训练稳定性"]
---

# Training Stability under Adaptive Curricula

在多种UED机制下识别参数增长、价值排序退化与表征多样性丧失等学习方病理，干预可改善长时程表现与零样本泛化。

[阅读原文](https://arxiv.org/abs/2611.08787)

## 内容

arXiv:2611.08787v1 Announce Type: cross
Abstract: Unsupervised Environment Design (UED) approaches train reinforcement learning (RL) agents on diverse curricula that may evolve with their capabilities. While prior work has largely focused on how these curricula are constructed, we study whether their students remain trainable under the resulting distributions. Across multiple UED mechanisms, environment complexities, and extended training horizons, we identify recurring learner-side pathologies, including parameter growth, degraded value--outcome ordering, and loss of representational diversity, that accompany stagnation and performance degradation. These findings connect limitations in UED to optimization failures previously identified in conventional deep RL, while showing how adaptive curricula couple the learner's optimization state to its future training distribution. Controlled interventions show that mitigating selected pathologies improves learning. Stabilizing the learner improves long-horizon performance and zero-shot generalization without changing the curriculum rule or increasing environment interaction. Our results establish learner trainability as a complementary design principle for UED. Effective curricula require students that remain capable of learning from the distributions they produce.
