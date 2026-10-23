---
title: "Short-to-Long: Detached Features for Long-Horizon Value Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.30461"
tags: ["S2L", "价值学习", "Atari"]
---

# Short-to-Long: Detached Features for Long-Horizon Value Learning

提出Short-to-Long方法，用更小折扣的源网络提供特征并隔离梯度，在57款Atari游戏中40款提升配对终值中位数。

[阅读原文](https://arxiv.org/abs/2610.30461)

## 内容

arXiv:2610.30461v1 Announce Type: cross
Abstract: Learning useful representations from continually changing value targets remains a challenge in deep reinforcement learning. We study the temporal horizon of this supervision: smaller discounts make these targets less sensitive to distant bootstrap changes, but using them for behavior changes the control objective. We introduce Short-to-Long (S2L), which supplies a long-horizon behavior learner with features trained by smaller-discount source networks. Detached connections prevent the behavior value loss from updating the sources, allowing each source to follow its own value objective while the behavior discount remains unchanged. Across Atari, online continuous control, and offline continuous control, the approach yields aggregate performance gains, improving the paired terminal median on 40 of 57 Atari games. Matched Atari ablations support the roles of feature transfer, smaller source discounts, and gradient isolation. Fixed-trajectory measurements further show reduced drift in source value targets with mixed discounts.
