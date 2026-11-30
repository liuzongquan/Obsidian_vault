---
title: "Constraint-Aware Decision Support for Tactical Air Mission Planning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37335"
tags: ["HardNet-PPO", "空袭规划", "约束强化学习"]
---

# Constraint-Aware Decision Support for Tactical Air Mission Planning

提出CONCORD框架与HardNet-PPO，在CMO兵棋中把PPO限制在风险模型认可的行动集，是唯一在所有场景违规率均低于5%的学习器。

[阅读原文](https://arxiv.org/abs/2611.37335)

## 内容

arXiv:2611.37335v1 Announce Type: new
Abstract: Planning an air strike means choosing a course of action (COA) under limits that are not negotiable: crewed aircraft must survive, fuel reserves must hold, and closed airspace must not be entered. This paper presents CONCORD, a framework in which a learned policy generates a complete COA in a single decision, with standing down as an explicit option, and in which the word "constraint" has one of three precise meanings: a limit that can be checked before the mission is flown, a limit on the violation rate averaged over scenarios, or a limit on the violation rate in every scenario. For the limit in every scenario we propose HardNet-PPO, in which the HardNet enforcement layer confines a proximal policy optimization (PPO) policy to a certified set, the COAs that a learned and calibrated risk model admits. We compare it with unconstrained PPO and five constrained baselines in the Command: Modern Operations (CMO) wargame simulator, each with the same budget of 8,000 training missions, on five scenarios and three seeds. Every trained policy is tested on 200 held-out draws per scenario, for the COA it recommends and for COAs sampled from it, with a one-sided 95% Clopper-Pearson bound on every violation rate against a level of 5%. Unconstrained PPO earns the highest reward but violates a constraint in 44% of its test missions, and a baseline that constrains the average can meet its budget and still violate almost four times too often in a single scenario. HardNet-PPO is the only learner whose estimated violation rate stays within the level in every case, for recommended and sampled COAs alike. It also incurs the fewest violations during training, 4% of its missions, and its reward is on par with the best constrained baseline.
