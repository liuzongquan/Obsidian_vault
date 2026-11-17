---
title: "Cheap Retrieval and Observation Credit Assignment from One Quantity: The Value of Information"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 68
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.40030"
tags: ["信息价值", "信用分配", "强化学习"]
---

# Cheap Retrieval and Observation Credit Assignment from One Quantity: The Value of Information

提出用信息价值统一记忆检索与观测信用分配，属进行中工作，尚未实测该算法。

[阅读原文](https://arxiv.org/abs/2610.40030)

## 内容

arXiv:2610.40030v2 Announce Type: replace
Abstract: Memory in reinforcement learning raises two problems. Attention finds the relevant item by scoring the whole store, which is costly for robots under latency and energy limits. When a retrieved memory pays off, credit for acquiring it must cross the whole sequence. We argue that both are governed by one quantity, the value of information, and propose to estimate it from archived rollouts. We show that, read at the observation, it yields a lower bound on the optimal value of the acquiring action. This bound floors the action's TD target and credits the observation that earned it. Read at the decision, it defines the optimal retrieval set. This work-in-progress submission does not yet test this algorithm. Still, a pilot retrieval system learns to approximate an optimization problem introduced by the proposed algorithm.
