---
title: "MIPS: Mitigating Mode Collapse in Reinforcement Learning for Large Outcome Spaces"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19457"
tags: ["MIPS", "模式崩溃", "强化学习"]
---

# MIPS: Mitigating Mode Collapse in Reinforcement Learning for Large Outcome Spaces

提出MIPS用边际评估改进IPS，在Hypergrid和分子合成中缓解大结果空间模式崩溃。

[阅读原文](https://arxiv.org/abs/2610.19457)

## 内容

arXiv:2610.19457v1 Announce Type: cross
Abstract: Expected-reward maximization in reinforcement learning concentrates probability mass on a few outcomes, even in tasks that require many distinct, high-quality solutions, a failure known as mode collapse. Inverse Probability Scaling (IPS) counters this in group-based policy gradients such as GRPO by dividing each reward by the outcome's probability, estimated from its frequency within the sampled group. When the outcome space is large relative to the group, outcomes rarely repeat and these estimates become uninformative. Since an outcome can be constructed along many trajectories, its probability is a sum over all of them, and computing it directly is intractable. We propose Marginal IPS (MIPS), which performs marginal evaluation by combining the sampled trajectory with a learned model of the trajectories that lead to each outcome. On Hypergrids, where the exact sampling distribution is computable, MIPS stays near the reward-distribution target as the outcome space grows relative to the rollout group, while frequency-based IPS degrades. In molecular synthesis and phylogenetic inference, MIPS sustains diverse, high-quality sampling where GRPO and frequency-based IPS collapse, showing that MIPS serves as a reliable solution to mode collapse in RL.
