---
title: "Cheap Retrieval and Observation Credit Assignment from One Quantity: The Value of Information"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.40030"
tags: ["信息价值", "记忆检索", "信用分配"]
---

# Cheap Retrieval and Observation Credit Assignment from One Quantity: The Value of Information

提出用信息价值统一记忆检索与观测信用分配，从存档rollout估计并给出最优检索集与TD下界。

[阅读原文](https://arxiv.org/abs/2610.40030)

## 内容

arXiv:2610.40030v1 Announce Type: new
Abstract: Memory in reinforcement learning raises two problems. Attention finds the relevant item by scoring the whole store, which is costly for robots under latency and energy limits. When a retrieved memory pays off, credit for acquiring it must cross the whole sequence. We argue that both are governed by one quantity, the value of information, and propose to estimate it from archived rollouts with a learned world model. We obtain that, when read at the observation, it yields a provable lower bound on the optimal value of the acquiring action, which floors its TD target and attributes this floor to the observation that earned it. Read at the decision, it defines the optimal retrieval set. A pilot retrieval system, to be trained and improved with this signal, solves a memory task with reduced context.
