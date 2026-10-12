---
title: "Beyond State-Wise Mirror Descent: Offline Policy Optimization with Parametric Policies"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2602.23811"
tags: ["离线RL", "参数化策略", "镜像下降"]
---

# Beyond State-Wise Mirror Descent: Offline Policy Optimization with Parametric Policies

研究通用函数逼近下离线RL理论，将镜像下降扩展到参数化策略并给出新保证与算法洞察。

[阅读原文](https://arxiv.org/abs/2602.23811)

## 内容

arXiv:2602.23811v5 Announce Type: replace-cross
Abstract: We investigate the theoretical aspects of offline reinforcement learning (RL) under general function approximation. While prior works (e.g., Xie et al., 2021) have established the theoretical foundations of learning a good policy from offline data via pessimism, existing algorithms that are computationally tractable (often in an oracle-efficient sense), such as PSPI, only apply to finite and small action spaces. Moreover, these algorithms rely on state-wise mirror descent and require actors to be implicitly induced from the critic functions, failing to accommodate standalone policy parameterization which is ubiquitous in practice. In this work, we address these limitations and extend the theoretical guarantees to parameterized policy classes over large or continuous action spaces. When extending mirror descent to parameterized policies, we identify contextual coupling as the core difficulty, and show how connecting mirror descent to natural policy gradient leads to novel analyses, guarantees, and algorithmic insights, including a surprising unification between offline RL and imitation learning.
