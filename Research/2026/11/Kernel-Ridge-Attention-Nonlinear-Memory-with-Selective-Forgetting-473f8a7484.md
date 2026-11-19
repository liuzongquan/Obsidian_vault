---
title: "Kernel Ridge Attention: Nonlinear Memory with Selective Forgetting"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.23896"
tags: ["KRA", "核岭回归", "非线性记忆"]
---

# Kernel Ridge Attention: Nonlinear Memory with Selective Forgetting

提出核岭注意力KRA，用协方差引导的递归岭回归实现选择性遗忘的非线性循环记忆。

[阅读原文](https://arxiv.org/abs/2611.23896)

## 内容

arXiv:2611.23896v1 Announce Type: cross
Abstract: Kernel Ridge Attention (KRA) is a recurrent sequence mixer that combines learned nonlinear features with covariance-guided memory updates. It stores associations through recursive ridge regression, using correlations among past keys to determine how new observations modify memory. A content-dependent Ornstein--Uhlenbeck transition controls retention and restores uncertainty for future writes. This construction admits an exact temporal-kernel interpretation and maintains an inference state whose size is independent of context length. Associative block maps and explicit adjoints support parallel training while preserving the recursive update. In controlled language-modeling experiments, KRA improves prediction quality over attention and recurrent baselines, strengthens natural associative recall over the evaluated recurrent models, and achieves practical distributed training throughput. These properties provide a principled foundation for nonlinear, adaptive sequence memory.
