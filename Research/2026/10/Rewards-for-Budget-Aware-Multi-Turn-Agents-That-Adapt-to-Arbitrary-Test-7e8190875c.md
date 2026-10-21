---
title: "Rewards for Budget-Aware Multi-Turn Agents That Adapt to Arbitrary Test-Time Constraints"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.28409"
tags: ["预算感知", "多轮Agent", "奖励设计"]
---

# Rewards for Budget-Aware Multi-Turn Agents That Adapt to Arbitrary Test-Time Constraints

在AppWorld与BabyAI上训练Qwen3.5 4B/9B智能体，比较十一种奖励目标，发现惩罚超支的奖励显著提升预算内成功率，且可泛化到未见预算与新基准。

[阅读原文](https://arxiv.org/abs/2610.28409)

## 内容

arXiv:2610.28409v1 Announce Type: cross
Abstract: Large language model agents are often given an inference budget and asked to maximise success within it. A multi-turn agent has to allocate this budget across many environment interactions. An external harness can enforce the budget, but it remains unclear whether the agent itself can learn when and how much to spend. We ask whether agents can learn this allocation across dynamically specified budgets and which rewards best teach this behaviour. We adapt existing length penalties to budget constraints spanning multiple resource types, introduce new reward formulations, and compare eleven objectives in a shared training pipeline. We train Qwen3.5 models at 4B and 9B on AppWorld with budgets over tokens, API calls, and environment steps, and on the BabyAI gridworld with turn budgets. We train a separate policy for each environment and resource type, with each policy trained across budget values. Training with rewards that penalise overspending substantially improves within-budget success and natural compliance over untrained models and over training on task success alone, with agents learning to adapt their resource use to stated budgets and task difficulty. These gains extend to unseen budgets and, zero-shot, to a shifted task distribution and a new benchmark. Reward objectives trade off success within budget and natural compliance. A sigmoid penalty for overspending most often achieves the highest within-budget success at an individual budget, while a fixed negative reward for overspending generally yields the strongest natural compliance. Combining penalties for overspend frequency and magnitude gives the smallest average gap to the best method at each budget. Overall, we show that a single agent can learn to allocate resources across turns and adapt its behaviour to user-specified budgets using budget feedback without external budget-allocation controllers.
