---
title: "CoDA: Co-Evolution of Data Engines and Action Policies"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-17T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.22362"
tags: ["CoDA", "数据引擎", "LIBERO-Pro"]
---

# CoDA: Co-Evolution of Data Engines and Action Policies

CoDA让仿真数据引擎与动作策略共同进化，LIBERO-Pro上15轮训练将位置扰动成功率从25%提升到84%。

[阅读原文](https://arxiv.org/abs/2610.22362)

## 内容

arXiv:2610.22362v1 Announce Type: cross
Abstract: Generative simulation can automate robot environment construction, but physically valid environments are not necessarily useful for training. The challenge is to identify environments that address a policy's failures and supervision that helps it overcome them. We introduce CoDA, a framework in which a simulation data engine and an action policy co-evolve through a shared heterogeneous memory of environment construction, policy failures, and learning progress. The memory compiles validated diagnoses from a vision-language critic into generation programs that recreate difficulties and training programs that help the policy overcome them. We further propose Text2potential to convert these diagnoses into staged potentials for action-chunk value learning, providing dense supervision for policy updates while preserving the task's optimal policy under standard shaping assumptions. Measured learning progress guides further generation and program refinement. Across four manipulation task families, CoDA improves out-of-distribution success from 5.3% after supervised fine-tuning to 27.6%, exceeding the strongest closed-loop baseline by 9.5 percentage points with the same generation budget. On LIBERO-Pro, 15 rounds of generation and training raise success from 25% to 84% under position perturbations and from 1% to 76% under instruction perturbations.
