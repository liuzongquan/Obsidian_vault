---
title: "Solver-Aware Decompositions for Programming-by-Example: When Dividing Requires Knowing how to Conquer"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 82
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2608.03461"
tags: ["Solver-Aware", "程序合成", "分解"]
---

# Solver-Aware Decompositions for Programming-by-Example: When Dividing Requires Knowing how to Conquer

提出Solver-Aware Decomposition，用求解器反馈优化分解器，避免仅模仿真实分解导致不可解。

[阅读原文](https://arxiv.org/abs/2608.03461)

## 内容

arXiv:2608.03461v2 Announce Type: replace
Abstract: Decomposition-based Programming-by-example (PBE) scales performance by splitting tasks into subtasks that a learned synthesizer solves: a decomposer predicts intermediate subgoals, and a synthesizer generates programs conditioned on them. Execution-decomposition approaches such as ExeDec train the decomposer to imitate ground-truth (GT) subgoals, implicitly treating decomposition quality as intrinsic to the task. We challenge this assumption: for bounded solvers with fixed inductive biases, GT decompositions reflect the annotator's factorization choices - not the solver's search dynamics. A decomposer trained to match GT decompositions may therefore propose subgoals that are logically valid yet intractable for the solver. We propose Solver-Aware Decomposition (SAD), a training framework that retains supervised training on GT subgoals as a structural scaffold, while additionally optimizing the decomposer online with policy gradients against a frozen learned synthesizer. Each sampled subgoal is rewarded by the synthesizer's cross-entropy loss on the target program - a continuous signal of subtask difficulty that encourages decompositions the solver can act on. Our experiments reveal an accuracy paradox: higher agreement with GT decompositions does not improve synthesis success - even though the synthesizer was trained on the very same GT data the decomposer is optimized to mimic. SAD instead learns decompositions that trade GT alignment for solver tractability, yielding consistent gains in synthesis and end-to-end task accuracy across two PBE domains and under zero-shot transfer to an external list-processing benchmark. Moreover, SAD solves tasks that a GT decomposition oracle fails - empirical evidence, under an identical synthesizer and search procedure, that GT decompositions are not universally optimal for bounded solvers.
