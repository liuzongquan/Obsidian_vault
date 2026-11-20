---
title: "The Stability Gap in Continual Reinforcement Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.26252"
tags: ["稳定性差距", "持续RL", "基准"]
---

# The Stability Gap in Continual Reinforcement Learning

提出持续强化学习基准并揭示稳定性差距：新任务引入后旧任务性能先降后部分恢复。

[阅读原文](https://arxiv.org/abs/2611.26252)

## 内容

arXiv:2611.26252v1 Announce Type: cross
Abstract: Continual reinforcement learning (CRL) aims to enable agents to adapt to changing tasks while preserving previously acquired capabilities. Evaluation often relies on final aggregate metrics that can hide temporary performance degradation during adaptation. This work introduces a simple CRL benchmark that varies observation representations while preserving environment dynamics and rewards, supporting proof-of-concept demonstrations, inexpensive experimentation, and easily reproducible sanity checks. Using this benchmark, we demonstrate the stability gap in CRL: a substantial drop in prior-task performance after the introduction of new tasks, followed by partial or complete recovery. This pattern occurs despite the agent having complete access to past tasks.
