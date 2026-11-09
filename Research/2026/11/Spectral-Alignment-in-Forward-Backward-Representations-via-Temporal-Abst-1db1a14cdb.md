---
title: "Spectral Alignment in Forward-Backward Representations via Temporal Abstraction"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.20103"
tags: ["前向后向表示", "时间抽象", "谱对齐"]
---

# Spectral Alignment in Forward-Backward Representations via Temporal Abstraction

分析时间抽象作为低通滤波缓解谱失配，为高折扣因子下的前向后向表示学习提供误差界与实证支持。

[阅读原文](https://arxiv.org/abs/2603.20103)

## 内容

arXiv:2603.20103v5 Announce Type: replace-cross
Abstract: Forward-backward (FB) representations provide a powerful framework for learning the successor representation (SR) in continuous spaces by enforcing a low-rank factorization. However, a fundamental spectral mismatch often exists between the high-rank transition dynamics of continuous environments and the low-rank bottleneck of the FB architecture, making accurate low-rank representation learning difficult. In this work, we analyze temporal abstraction as a mechanism to mitigate this mismatch. By characterizing the spectral properties of the transition operator, we show that temporal abstraction acts analogously to a low-pass filter that suppresses high-frequency spectral components. This suppression reduces the effective rank of the induced SR while preserving a formal bound on the resulting value function error. Empirically, we show that this alignment is a key factor for stable FB learning, particularly at high discount factors where bootstrapping becomes error-prone. Our results identify temporal abstraction as a principled mechanism for shaping the spectral structure of the underlying MDP and enabling effective long-horizon representations in continuous control.
