---
title: "The Price of Imperfect Process Rewards: Bias Floors and Finite-Budget Reversals"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01277"
tags: ["过程奖励模型", "极小极大遗憾", "预算反转"]
---

# The Price of Imperfect Process Rewards: Bias Floors and Finite-Budget Reversals

理论分析不完美过程奖励的代价，给出小预算过程反馈占优、大预算结果反馈占优的反转与偏差下界。

[阅读原文](https://arxiv.org/abs/2612.01277)

## 内容

arXiv:2612.01277v1 Announce Type: cross
Abstract: A learned process reward model (PRM) provides feedback at each step, whereas its reward estimates may be inaccurate, which can lead to suboptimal policies. We compare policy learning from a fixed PRM with learning from unbiased outcome feedback under the same downstream rollout budget. On task families where the PRM preserves most preferences, we establish a reversal through matching bounds: process feedback has lower minimax regret at small positive budgets, while outcome feedback has lower minimax regret at large budgets. With an unknown transition model, the minimax regret of the process learner decreases toward an exact bias floor. Our lower bound accounts for the transition estimation error, establishing the reversal even when actions have an arbitrarily small effect on transition probabilities. In the known-transition family, for trajectories of $H$ steps, the crossover budget scales as $\Theta(H^2/b^2)$ for the largest process regret $b$ over a range of per-stage reward gap. For finite tabular MDPs with compact convex occupancy sets, we give exact bounds on the loss in cumulative true reward under policy comparisons with a specified tolerance in PRM value. These bounds account for potential shaping and reward scale, and policy constraints can make these class-specific certificates arbitrarily smaller than the corresponding global STARC guarantees. For a weighted combination of process and outcome rewards, the bias term in the regret bound is proportional to the PRM weight. Our tabular experiments vary PRM accuracy at a fixed true reward, examining how horizon length and transition estimation affect policy regret.
