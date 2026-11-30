---
title: "SPRM: From Cooperative Games to Marginal-Contribution Process Reward Modeling"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37191"
tags: ["SPRM", "过程奖励", "Shapley"]
---

# SPRM: From Cooperative Games to Marginal-Contribution Process Reward Modeling

提出SPRM，把推理轨迹视为时序合作博弈，用Aumann-Shapley式步值积分从结果奖励分配过程信用，并训练双头过程奖励模型，优于现有开源PRM。

[阅读原文](https://arxiv.org/abs/2611.37191)

## 内容

arXiv:2611.37191v1 Announce Type: new
Abstract: Process reward models provide step-level feedback for reasoning, but reliable process supervision remains difficult to obtain: human annotations are costly, Monte Carlo rollouts require large sampling budgets, and LLM judges can introduce prompt-sensitive biases. We introduce SPRM, an outcome-only framework that constructs process rewards directly from terminal correctness signals. SPRM views a reasoning trajectory as a temporally ordered cooperative game, where reasoning steps act as participants and the final outcome reward is the shared payoff. Following this allocation view, SPRM learns a differentiable trajectory value function from outcomes and distributes the baseline-relative payoff difference to steps through Aumann-Shapley-style Step Value Integration. We further analyze its Shapley properties under the temporal and causal structure of reasoning trajectories. To stabilize supervision, SPRM incorporates model-counterfactual consistency and estimates a cross-trajectory inherent score that captures each step's context-independent value from semantically similar steps. These signals train a dual-head process reward model that jointly represents trajectory-specific marginal credit and cross-trajectory inherent step value. Across ProcessBench, PRMBench, and Best-of-N reranking on AceMath-RewardBench, SPRM improves first-error localization, marginal-contribution-sensitive evaluation, and test-time reasoning selection over existing open PRMs trained from human, rollout, curated, or outcome-broadcast supervision. These results suggest that marginal-contribution-based credit redistribution offers an effective and scalable route to process supervision from outcome-only data. Our code is available at https://github.com/by0214/sprm-open.
