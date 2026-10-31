---
title: "Towards Batch-to-Streaming Deep Reinforcement Learning for Continuous Control"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2603.08588"
tags: ["流式RL", "S2AC", "连续控制"]
---

# Towards Batch-to-Streaming Deep Reinforcement Learning for Continuous Control

提出S2AC与SDAC流式深度RL算法，实现在线更新并研究批量到流式迁移。

[阅读原文](https://arxiv.org/abs/2603.08588)

## 内容

arXiv:2603.08588v3 Announce Type: replace-cross
Abstract: State-of-the-art deep reinforcement learning (RL) methods have achieved remarkable performance in continuous control tasks, yet their computational complexity is often incompatible with the constraints of resource-limited hardware, due to their reliance on replay buffers, batch updates, and target networks. The emerging paradigm of streaming deep RL addresses this limitation through purely online updates, achieving strong empirical performance on standard benchmarks. In this work, we propose two novel streaming deep RL algorithms, Streaming Soft Actor-Critic (S2AC) and Streaming Deterministic Actor-Critic (SDAC), explicitly designed to be compatible with state-of-the-art batch RL methods, making them particularly suitable for on-device finetuning applications such as Sim2Real transfer. Both algorithms achieve performance comparable to state-of-the-art streaming baselines on standard benchmarks without requiring tedious per-environment hyperparameter tuning. We further investigate the batch-to-streaming transition, showing that a naive transition does not guarantee preservation of pre-trained policy performance, and propose a principled approach to address this challenge.
