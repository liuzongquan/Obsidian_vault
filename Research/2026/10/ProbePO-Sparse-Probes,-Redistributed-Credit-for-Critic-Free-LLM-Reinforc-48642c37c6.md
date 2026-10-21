---
title: "ProbePO: Sparse Probes, Redistributed Credit for Critic-Free LLM Reinforcement Learning"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.24515"
tags: ["ProbePO", "信用分配", "无critic RL"]
---

# ProbePO: Sparse Probes, Redistributed Credit for Critic-Free LLM Reinforcement Learning

提出ProbePO用有限探针预算估计部分解得预期奖励并重新分配轨迹级优势，18个模型基准对比中16个最优。

[阅读原文](https://arxiv.org/abs/2610.24515)

## 内容

arXiv:2610.24515v1 Announce Type: cross
Abstract: Reinforcement learning from verifiable rewards assigns one terminal reward to an entire reasoning trajectory, obscuring how individual reasoning steps contributed to the outcome. GRPO broadcasts a group-normalized advantage to every response token, while finer-grained approaches often rely on dense auxiliary rollouts or branching schemes that can also alter the data used for policy updates. We cast the missing middle as budgeted measurement: with a limited rollout budget, which partial solutions should be evaluated, and how should their value estimates refine credit? ProbePO selects partial-solution states with a reward-free uncertainty score and estimates their expected verifier rewards under a capped continuation budget. ProbePO redistributes, rather than replaces, GRPO's trajectory-level advantage across tokens while preserving each trajectory's mean token-level advantage; probe continuations serve only as measurements. Across three DeepSeekMath and Qwen-family models spanning 1.5B-7B parameters, ProbePO consistently outperforms GRPO and achieves the highest accuracy among the four evaluated methods in 16 of 18 model-benchmark comparisons. Against dense-probing VinePPO on DeepSeekMath-7B, ProbePO achieves higher accuracy on all six benchmarks with 76% less end-to-end training time.
