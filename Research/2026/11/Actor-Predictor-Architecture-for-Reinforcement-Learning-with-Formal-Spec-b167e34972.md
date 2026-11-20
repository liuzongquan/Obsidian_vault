---
title: "Actor-Predictor Architecture for Reinforcement Learning with Formal Specification Objectives"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.26313"
tags: ["Actor-Predictor", "形式化规范", "GRPO"]
---

# Actor-Predictor Architecture for Reinforcement Learning with Formal Specification Objectives

提出Actor-Predictor框架，学习逻辑进展的代理表示以执行形式化规范约束，在LTL任务上优于自动机基线。

[阅读原文](https://arxiv.org/abs/2611.26313)

## 内容

arXiv:2611.26313v1 Announce Type: new
Abstract: One fundamental challenge in reinforcement learning (RL) is enforcing temporal safety constraints, such as satisfying formal specifications. Existing methods often transform logic formulas into automata for state augmentation and reward shaping. However, this approach assumes that automaton construction is both feasible and tractable, which limits its applicability to small specifications and linear temporal logic (LTL). This paper proposes Actor-Predictor, a framework that learns a surrogate representation of logic progress without explicitly constructing an automaton. The predictor continuously estimates whether a partial trajectory will satisfy the formal specification in a later step, and its learned features are provided as auxiliary inputs to the actor, which is then optimized using GRPO and RWR. We show theoretically that, under sufficient predictive accuracy, the learned representation is equivalent to the automaton state. Experiments on grid world and robotic tasks in Isaac Lab demonstrate that Actor-Predictor outperforms automaton-based baselines on LTL-constrained tasks. It also performs well on non-regular formal specifications, such as $(a^n b^n)$, for which finite-automaton-based approaches are not applicable.
