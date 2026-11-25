---
title: "Repairing Reward Functions with Feedback to Mitigate Reward Hacking"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2510.13036"
tags: ["PBRR", "奖励修复", "偏好学习"]
---

# Repairing Reward Functions with Feedback to Mitigate Reward Hacking

提出PBRR从偏好学习转移相关修正项修复代理奖励，在奖励黑客基准以更少偏好数据优于基线。

[阅读原文](https://arxiv.org/abs/2510.13036)

## 内容

arXiv:2510.13036v3 Announce Type: replace
Abstract: Human-designed reward functions for reinforcement learning (RL) agents are frequently misaligned with the humans' true, unobservable objectives, and thus act only as proxies. Optimizing for a misspecified proxy reward function often induces reward hacking, resulting in a policy misaligned with the human's true objectives. An alternative is to perform RL from human feedback, which involves learning a reward function from scratch by collecting human preferences over pairs of trajectories. However, building such datasets is costly. To address the limitations of both approaches, we propose Preference-Based Reward Repair (PBRR): an automated iterative framework that repairs a human-specified proxy reward function by learning an additive, transition-dependent correction term from preferences. A manually specified reward function can yield policies that are highly suboptimal under the ground-truth objective, yet corrections on only a few transitions may suffice to recover optimal performance. To identify and correct for those transitions, PBRR uses a targeted exploration strategy and a new preference-learning objective. We prove in tabular domains PBRR has a cumulative regret that matches, up to constants, that of prior preference-based RL methods. In addition, on a suite of reward-hacking benchmarks, PBRR consistently outperforms baselines that learn a reward function from scratch from preferences or modify the proxy reward function using other approaches, requiring substantially fewer preferences to learn high performing policies.
