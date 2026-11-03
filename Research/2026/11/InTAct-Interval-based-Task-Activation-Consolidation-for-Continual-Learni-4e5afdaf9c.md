---
title: "InTAct: Interval-based Task Activation Consolidation for Continual Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2511.17439"
tags: ["InTAct", "持续学习", "域增量"]
---

# InTAct: Interval-based Task Activation Consolidation for Continual Learning

提出InTAct通过约束激活区间保持共享表征功能，无需冻结参数或存历史数据，在域增量基准匹配或超越SOTA。

[阅读原文](https://arxiv.org/abs/2511.17439)

## 内容

arXiv:2511.17439v3 Announce Type: replace-cross
Abstract: Continual learning seeks to acquire new knowledge while preserving previously learned representations. Despite the success of prompt-based methods, they remain fragile in domain-incremental learning scenarios, where shifts in the input distribution cause representation drift in shared layers and lead to forgetting. We introduce InTAct, a method that preserves functional behavior in shared representations without freezing parameters or retaining past data. InTAct constrains updates within activation regions associated with prior domains, while allowing flexible adaptation elsewhere, thereby stabilizing neuron functionality rather than directly restricting parameter values. The approach is architecture-agnostic, integrates seamlessly with existing prompt-based frameworks, and matches or outperforms state-of-the-art methods on domain-incremental benchmarks.
