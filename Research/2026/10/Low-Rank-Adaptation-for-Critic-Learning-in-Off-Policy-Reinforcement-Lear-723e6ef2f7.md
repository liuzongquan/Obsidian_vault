---
title: "Low-Rank Adaptation for Critic Learning in Off-Policy Reinforcement Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2604.18978"
tags: ["LoRA", "critic正则", "离策略RL"]
---

# Low-Rank Adaptation for Critic Learning in Off-Policy Reinforcement Learning

冻结随机初始化基矩阵、只训练低秩适配器作为critic结构正则，降低critic损失并提升策略表现。

[阅读原文](https://arxiv.org/abs/2604.18978)

## 内容

arXiv:2604.18978v3 Announce Type: replace-cross
Abstract: Scaling critic capacity is a promising direction for improving off-policy reinforcement learning (RL). However, recent work shows that larger critics are prone to overfitting and instability in replay-based bootstrapped training. In this paper, we propose using Low-Rank Adaptation (LoRA) as a structural regularizer for critic learning from scratch. Our approach freezes randomly initialized base matrices and optimizes only the corresponding low-rank adapters, thereby constraining the learned weight changes to low-rank residuals. We evaluate our method on state-based continuous-control tasks, using SAC with SimbaV2 and BRC on DMC-Hard, and FastTD3 with its SimbaV2 variant on IsaacLab. Empirically, LoRA reduces critic loss during training and improves overall policy performance, achieving the best or competitive results on most tasks. Extensive experiments demonstrate that our low-rank updates provide a simple and effective form of structural regularization for critic learning in off-policy RL.
