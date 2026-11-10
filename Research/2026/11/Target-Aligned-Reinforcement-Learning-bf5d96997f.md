---
title: "Target-Aligned Reinforcement Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 71
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.29501"
tags: ["目标网络", "强化学习", "TARL"]
---

# Target-Aligned Reinforcement Learning

提出TARL优先更新目标与在线网络估计对齐的样本，在Atari-10取得38.18%中位峰值提升。

[阅读原文](https://arxiv.org/abs/2603.29501)

## 内容

arXiv:2603.29501v3 Announce Type: replace-cross
Abstract: Many value-based deep reinforcement learning algorithms rely on target networks - lagged copies of the online network - to stabilize training. While effective, this mechanism introduces a fundamental stability-recency trade-off: slower target updates improve stability but reduce the recency of learning signals, hindering convergence speed. We propose Target-Aligned Reinforcement Learning (TARL), a simple drop-in refinement for existing algorithms that emphasizes transitions for which the target and online network estimates are highly aligned. By focusing updates on well-aligned targets, TARL mitigates the adverse effects of stale target estimates while retaining the stabilizing benefits of target networks. We empirically demonstrate consistent improvements within discrete and continuous control algorithms across various benchmark environments without any hyperparameter tuning, including a 38.18% median peak score gain on Atari-10, while incurring less than a 4% increase in wall-clock time.
