---
title: "Off-Policy RL with Online Inference Tuning: 1st Place Solution to the CoRL 2026 RoboEval Challenge"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.11464"
tags: ["RoboEval", "离线强化学习", "π0.5"]
---

# Off-Policy RL with Online Inference Tuning: 1st Place Solution to the CoRL 2026 RoboEval Challenge

CoRL 2026 RoboEval挑战赛第一名方案：基于π0.5的离线RL加在线推理调优，官方种子RDS达0.987。

[阅读原文](https://arxiv.org/abs/2611.11464)

## 内容

arXiv:2611.11464v2 Announce Type: replace-cross
Abstract: The CoRL 2026 RoboEval challenge has eight bimanual tasks, and it ranks a policy not only on whether it succeeds but on how: every stage of the task, done safely, efficiently and with both arms in coordination, scored against human demonstrations. My solution has two parts. The generic part, carried over from my LeHome challenge solution, is off-policy RL on a $\pi\_{0.5}$-based policy that is also its own value function. It is trained with AWR and RECAP on advantages of the exact official score, in a loop where every rollout is at the same time a Thompson-sampling trial of about 20 inference parameters. Out of the box, it took the policy to 0.85 RDS on held-out seeds in two days (and it was still very far from convergence). The competition-specific part adds data that local exploration cannot find: generated demonstrations that reach the full reward, and recovery episodes that start from the policy's own failures. The submitted policy reaches 0.990 RDS on my held-out seeds and 0.987 on the official seeds, and it won first place in the challenge, with 0.988 in the organisers' final evaluation on 1,000 unpublished seeds per task.
