---
title: "Think Before You Score: Thinking Reward Model for Visual Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.37372"
tags: ["TRM", "视觉奖励模型", "PD-GRPO"]
---

# Think Before You Score: Thinking Reward Model for Visual Generation

提出Thinking Reward Model，先为每个样本生成自适应评分标准再打分，并用PD-GRPO缓解分数极化，作为强化学习奖励可稳定提升多种视觉生成模型。

[阅读原文](https://arxiv.org/abs/2609.37372)

## 内容

arXiv:2609.37372v2 Announce Type: replace
Abstract: Visual reward models are essential for evaluating and improving visual generation models, yet existing approaches typically map task conditions and candidate outputs directly to scalar rewards, leaving implicit what should be evaluated for each individual case. We introduce Think Before You Score, a paradigm that explicitly determines what matters for each case before judging how well the candidate performs. Following this principle, we propose the Thinking Reward Model (TRM), which formulates case-adaptive rubrics, performs rubric-guided assessment, and produces fine-grained pointwise rewards. We further observe that conventional pairwise preference optimization can induce score polarization, and introduce Pairwise Dual-Group Relative Policy Optimization (PD-GRPO), which leverages pairwise supervision to improve reward discrimination while preserving fine-grained pointwise scoring. Extensive experiments on image generation and editing reward-modeling benchmarks demonstrate that TRM achieves state-of-the-art performance among open-source reward models while remaining highly competitive with proprietary alternatives. Moreover, using TRM as a reward for reinforcement learning consistently improves diverse visual generation models, demonstrating that its fine-grained, case-adaptive rewards translate into effective optimization signals for visual generation.
