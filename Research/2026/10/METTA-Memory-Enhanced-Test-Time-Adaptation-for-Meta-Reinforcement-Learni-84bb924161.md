---
title: "METTA: Memory-Enhanced Test-Time Adaptation for Meta-Reinforcement Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.31656"
tags: ["METTA", "元强化学习", "神经记忆"]
---

# METTA: Memory-Enhanced Test-Time Adaptation for Meta-Reinforcement Learning

提出双时间尺度记忆增强测试时自适应框架METTA，在未见Meta-World ML10/45上成功率超50%，长程稀疏奖励任务探索更结构化。

[阅读原文](https://arxiv.org/abs/2610.31656)

## 内容

arXiv:2610.31656v1 Announce Type: cross
Abstract: Meta-reinforcement learning aims to train agents that adapt quickly to unseen tasks from limited interaction, but this requires representing task evidence over long interaction histories. Classical recurrent agents compress experience into hidden states, while transformer-based agents retrieve from past trajectories at quadratic memory and computation cost. In this work, we propose Memory-Enhanced Test-Time Adaptation (METTA) for meta-reinforcement learning. It decomposes the fast adaptation phase into two temporal scales: a causal neural memory performs fine-grained within-episode adaptation with linear sequence complexity, while compact episode-level summaries support long-range cross-episode task inference without attending over the full interaction history. Moreover, equipping agents with neural memory provides sufficient expressive capacity and test-time training capability, enabling effective adaptation to unseen held-out tasks and task families at meta-test time. On unseen held-out Meta-World ML10/45 test environments, METTA achieves a success rate over $50\%$ while maintaining a low training budget and short wall-clock time. On long-context sparse-reward PointMaze tasks, it outperforms transformer-based baselines by exhibiting more structured exploration behavior. These results show that METTA provides an efficient path toward more adaptive and scalable long-context meta-RL.
