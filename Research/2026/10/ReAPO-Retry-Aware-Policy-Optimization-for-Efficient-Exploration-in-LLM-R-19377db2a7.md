---
title: "ReAPO: Retry-Aware Policy Optimization for Efficient Exploration in LLM Reasoning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.28770"
tags: ["ReAPO", "重试感知", "强化学习推理"]
---

# ReAPO: Retry-Aware Policy Optimization for Efficient Exploration in LLM Reasoning

提出ReAPO将重试信用分配引入GRPO，提升LLM首答推理表现并减少生成token。

[阅读原文](https://arxiv.org/abs/2610.28770)

## 内容

arXiv:2610.28770v1 Announce Type: cross
Abstract: RLVR improves language-model reasoning, but commonly relies on independent stochastic rollouts for exploration, which can repeatedly sample similar failed strategies. Prior work has seen success with approaches that guide exploration by introducing dependence into the sampling process by including incorrect solutions in the context for subsequent attempts. Still, these methods introduce the additional question of how to assign credit to each attempt. We propose to view the credit assignment through the lens of Stochastic Shortest Paths, a framework in classical reinforcement learning that seeks to minimize the expected cumulative cost to reach a terminal state (in our case, a verified successful response). We show that, under suitable simplifying assumptions, this perspective naturally leads to a simple modification to GRPO, which we call Retry-Aware Policy Optimization (ReAPO). ReAPO allocates additional generation to failed trajectories, allowing successful retries to be reinforced without rewarding preceding failures, and assigns credit in a theoretically principled way to each attempt. Across Qwen3 and OLMo-2 models from 0.6B to 4B and eight mathematical and scientific reasoning benchmarks, ReAPO improves first-attempt performance over GRPO as well as natural recent baseline algorithms, while additional ablations demonstrate the utility of both serial sampling and ReAPO's credit assignment. On Qwen3-0.6B, ReAPO also outperforms GRPO with twice the group size or twice the training steps, reaching their peak accuracy with 39% and 31% fewer generated tokens, respectively. Taken together, our results suggest that ReAPO is a simple yet effective approach for improving LM reasoning performance through improved exploration and retry-aware credit assignment.
