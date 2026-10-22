---
title: "RL-IF: Tracking Non-local Training Data Influence for Online Reinforcement Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.28883"
tags: ["RL-IF", "数据归因", "RINSE过滤"]
---

# RL-IF: Tracking Non-local Training Data Influence for Online Reinforcement Learning

提出RL-IF一阶估计器追踪在线RL跨轮次数据影响，并衍生RINSE数据过滤方法提升训练效率与最终性能。

[阅读原文](https://arxiv.org/abs/2610.28883)

## 内容

arXiv:2610.28883v1 Announce Type: cross
Abstract: Online reinforcement learning (RL) has achieved significant success in decision-making tasks, but modern online RL remains highly sensitive to the quality of training experience. Understanding the contribution of individual training instances is therefore central to data-centric RL, with applications ranging from experience selection to policy interpretation. Existing data attribution methods for online RL primarily focus on local influence within a single training round, overlooking the non-local data influence across multiple training rounds. In this work, we formalize data attribution in online RL through a trajectory-level leave-one-out quantity, RL-LOO, which measures how one training sample influences a downstream target after subsequent online updates have taken place. We then derive RL-IF, a first-order estimator that propagates data influence through both optimization effects and policy-induced sampling effects, and provide theoretical guarantees on its approximation accuracy under smoothness assumptions. Our analysis further disentangles these two effects and shows both theoretically and empirically that the full RL-IF estimator can often be well approximated using the optimization effect alone. Building on this observation, we develop RINSE, a practical data filtering method for online RL. Experiments on standard control benchmarks and an RLHF-style toxicity-mitigation setting show that RINSE improves training efficiency and final performance over standard PPO and local attribution baselines. These results suggest that RL-IF provides a practical and principled framework for understanding and improving online RL.
