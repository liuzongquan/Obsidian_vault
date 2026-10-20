---
title: "Cognitively Decoupled Meta-Induction for Out-of-Distribution Generalization"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.25749"
tags: ["CoDI", "元归纳", "OOD泛化"]
---

# Cognitively Decoupled Meta-Induction for Out-of-Distribution Generalization

CoDI解耦任务级归纳表示与作答，跨任务元学习提升OOD表现。

[阅读原文](https://arxiv.org/abs/2610.25749)

## 内容

arXiv:2610.25749v1 Announce Type: cross
Abstract: In-context learning (ICL) tackles downstream tasks conditioned on demonstrations. This paradigm relies heavily on neighbor-based matching between queries and demonstrations, limiting out-of-distribution (OOD) performance. For better generalization, rule-based inductive reasoning derives task-level regularities, which we term task-level inductive representations (TIR), before directly answering. However, existing methods lack generalizable inductive ability across diverse tasks. Inspired by meta-learning, we propose Cognitive-Decoupling meta-Induction (CoDI) for TIR-based inductive reasoning on general tasks. CoDI comprises a Cognitive-Decoupling Framework for query-blind TIR induction, and a Dual-Loop Meta-Inductive Learning method for cross-task inducer optimization. Empirically, CoDI achieves substantial performance gains on five ID and OOD benchmarks, and preserves OOD gains without explicit induction at inference. Code is available at https://github.com/Yuqian-Wang2277/codi-meta-induction.
