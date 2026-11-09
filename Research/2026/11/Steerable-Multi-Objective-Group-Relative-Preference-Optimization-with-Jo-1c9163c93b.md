---
title: "Steerable Multi-Objective Group-Relative Preference Optimization with Jointly Trained Low-Rank Adapters"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.09634"
tags: ["LambdaMix", "多目标优化", "LoRA混合"]
---

# Steerable Multi-Objective Group-Relative Preference Optimization with Jointly Trained Low-Rank Adapters

提出LambdaMix，联合训练多个按目标划分的LoRA，用偏好向量在推理时选择策略混合。

[阅读原文](https://arxiv.org/abs/2611.09634)

## 内容

arXiv:2611.09634v1 Announce Type: cross
Abstract: Language model deployment often requires different trade-offs between competing objectives as user preferences change, yet standard post-training methods typically produce a single policy for a fixed objective weighting. We introduce LambdaMix, a new parameter efficient method for learning a preference conditioned family of policies with group-relative online reinforcement learning. LambdaMix jointly trains one low-rank adapter per objective over a frozen base model. One preference vector selects the adapter mixture that generates responses and weights the separately normalized rewards used to update the adapters. A single training run supports changing preferences at inference without further optimization. We experiment with four models on helpfulness and harmlessness and on solving math problems while following instructions. We also evaluate the two largest models on rewriting comments to preserve wording while reducing clues about personal attributes. On the first two tasks, LambdaMix achieves higher hypervolume than all evaluated conditioned and policy merging baselines across all four models. LambdaMix uses fewer training completions and stores fewer adapter parameters than a set of GRPO specialist policies. With architecture and initialization fixed, varying adapter mixtures and objective weights together gives wider score ranges and higher coverage than varying either alone.
