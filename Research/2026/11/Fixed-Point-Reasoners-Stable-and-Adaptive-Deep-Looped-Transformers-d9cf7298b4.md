---
title: "Fixed-Point Reasoners: Stable and Adaptive Deep Looped Transformers"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.18206"
tags: ["FPRM", "循环Transformer", "不动点停机"]
---

# Fixed-Point Reasoners: Stable and Adaptive Deep Looped Transformers

提出以不动点收敛作端到端停机机制的循环Transformer模型FPRM，可按题目难度自适应计算量。

[阅读原文](https://arxiv.org/abs/2606.18206)

## 内容

arXiv:2606.18206v2 Announce Type: replace
Abstract: Looped architectures provide an inductive bias toward learning step-by-step procedures for tasks that require compositional reasoning. Increasing the effective layers of looped architectures can improve their reasoning capabilities. Similar to deep architectures, looped architectures are prone to a signal propagation problem induced by depth as the halting decision is postponed. In this paper, we address the signal propagation issue by using pre-norm layers and residual scaling. By improving signal propagation, we achieve competitive performance without hierarchical looping, resulting in a simpler architecture than previous state-of-the-art models evaluated on puzzle reasoning tasks. Building on these modifications, we propose FPRM: a Transformer-based Fixed-Point Reasoning Model that uses fixed-point convergence as an end-to-end halting mechanism in a looped architecture. We show that fixed-point halting allows FPRM to adapt its compute to the difficulty of the task. FPRM proves effective on common reasoning benchmarks, namely sudoku, maze, state-tracking and ARC-AGI.
