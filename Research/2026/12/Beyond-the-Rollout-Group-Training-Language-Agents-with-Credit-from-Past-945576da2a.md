---
title: "Beyond the Rollout Group: Training Language Agents with Credit from Past Decisions"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 71
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03272"
tags: ["CRISP", "信用分配", "语言Agent"]
---

# Beyond the Rollout Group: Training Language Agents with Credit from Past Decisions

CRISP用历史轮次的动作—结果关系为当前动作生成有符号信用，在三个基准上有竞争力。

[阅读原文](https://arxiv.org/abs/2612.03272)

## 内容

arXiv:2612.03272v1 Announce Type: new
Abstract: In reinforcement learning for language agents, the current rollout group can provide too few comparable actions for informative step-level credit assignment. Past rollouts offer additional references, but their outcomes must be interpreted in relation to the current decision context and action. We introduce CRISP, which turns past action--outcome relationships into signed credit for current responses. Inspired by instance-based learning theory, CRISP retrieves comparable past turns using the decision question and decision conditions, and relates their actions to the current choice through a policy-conditioned action kernel. Credit reflects whether the current action aligns more strongly with actions from successful or failed rollouts, allowing the same historical references to support different update directions for different current actions. Our analyses show that these historical comparisons complement current-group supervision and provide informative evaluations of newly sampled responses. Experiments on WebShop, ALFWorld, and Search QA demonstrate that CRISP achieves competitive performance across all three benchmarks.
