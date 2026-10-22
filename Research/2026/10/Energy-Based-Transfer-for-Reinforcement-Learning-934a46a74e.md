---
title: "Energy-Based Transfer for Reinforcement Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2506.16590"
tags: ["能量模型", "迁移RL", "OOD检测"]
---

# Energy-Based Transfer for Reinforcement Learning

提出基于能量的迁移强化学习方法，用分布外检测选择性接受教师指导以提升样本效率。

[阅读原文](https://arxiv.org/abs/2506.16590)

## 内容

arXiv:2506.16590v2 Announce Type: replace-cross
Abstract: Reinforcement learning remains sample inefficient, particularly when agents must adapt over time to related but distinct tasks, as in continual learning settings. Efficiency can be improved by transferring knowledge from a pretrained teacher policy to guide exploration in new but related tasks. However, if the new task sufficiently differs from the teacher's training task, the transferred guidance may be sub-optimal and bias exploration toward low-reward behaviors. We propose an energy-based transfer learning method that uses out-of-distribution detection to selectively issue guidance, enabling the teacher to intervene only in states within its training distribution. We theoretically link energy scores to state-visitation patterns under on-policy reinforcement learning. Empirically, our method improves sample efficiency and performance across both single-task and multi-task settings.
