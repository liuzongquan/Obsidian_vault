---
title: "Outcome-Based RL Provably Leads Transformers to Reason, but Only With the Right Data"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2601.15158"
tags: ["策略梯度", "思维链", "理论分析"]
---

# Outcome-Based RL Provably Leads Transformers to Reason, but Only With the Right Data

证明仅用结果奖励的策略梯度可让单层线性Transformer收敛到逐点遍历算法，并揭示简单样本比例的关键作用。

[阅读原文](https://arxiv.org/abs/2601.15158)

## 内容

arXiv:2601.15158v5 Announce Type: replace-cross
Abstract: Transformers trained via Reinforcement Learning (RL) with outcome-based supervision can spontaneously develop the ability to generate intermediate reasoning steps (Chain-of-Thought). Yet the mechanism by which sparse rewards drive policy gradient to discover such systematic reasoning remains poorly understood. We address this by analyzing the policy gradient dynamics of single-layer linear Transformers on a synthetic graph traversal task that cannot be solved without Chain-of-Thought but admits a simple iterative solution. We prove that despite training solely on final-answer correctness, policy gradient drives the Transformer to converge to a structured, interpretable algorithm that iteratively traverses the graph vertex-by-vertex. We characterize the distributional properties required for this emergence, identifying the critical role of "simple examples": instances requiring fewer reasoning steps. When the training distribution places sufficient mass on these simpler examples, the Transformer learns a generalizable traversal strategy that extrapolates to longer chains; when this mass vanishes, policy gradient learning becomes infeasible. We corroborate our theoretical results through experiments on synthetic data and with real-world language models on mathematical reasoning tasks, validating that our theoretical findings carry over to practical settings.
