---
title: "Hierarchical Distance Decomposition for Minimum-Action-Distance Estimation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36430"
tags: ["最小动作距离", "分层分解", "规划"]
---

# Hierarchical Distance Decomposition for Minimum-Action-Distance Estimation

论文提出分层距离分解，用稀疏地标图组合本地预测来改进长程最小动作距离估计，并给出误差界与序保持理论结果。

[阅读原文](https://arxiv.org/abs/2611.36430)

## 内容

arXiv:2611.36430v1 Announce Type: new
Abstract: Estimating how many actions are needed for an agent to move between distant states is difficult. The Minimum Action Distance (MAD) formalizes this quantity, but approximations learned from experience can be locally accurate yet unreliable over long horizons. We introduce hierarchical distance decomposition, a post-hoc method that improves long-range estimates by composing local predictions through a sparse graph of landmark states. It can be applied to any existing learned distance model without retraining. We present theoretical results that bound errors in the resulting distance estimates and establish order preservation for sufficiently separated state pairs. Empirically, the method improves both long-range distance estimation accuracy and downstream planning performance.
