---
title: "OmniAct: One Policy, One Million Embodiments"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 86
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.33158"
tags: ["OmniAct", "跨具身", "机器人策略"]
---

# OmniAct: One Policy, One Million Embodiments

提出OmniAct，以运动学图条件化跨具身操作策略，在2000个留出情节成功63.0%，优于π0.5的17.8%。

[阅读原文](https://arxiv.org/abs/2611.33158)

## 内容

arXiv:2611.33158v1 Announce Type: cross
Abstract: A single policy that controls diverse robots must not only transfer task knowledge across embodiments, but also adapt its behavior to each robot's capabilities. Existing approaches facilitate transfer through shared action representations, but these representations do not necessarily capture how differences in robot morphology should shape manipulation strategies. We introduce OmniAct, a cross-embodiment manipulation policy that conditions directly on each robot's kinematics in a specific scene to produce embodiment-specific behavior. This kinematic graph represents the robot's joint positions, motion axes, and connectivity to its visual observation, allowing the policy to account for how its embodiment related to objects and surfaces in the scene. A flow-matching policy predicts relative joint motions for each node, enabling control across robots with different degrees of freedom and kinematic configurations. To learn how physical structure shapes behavior at scale, we procedurally design and filter one million physically feasible robot embodiments; next, we develop algorithms to generate robot trajectories in simulation for all embodiments; finally, we train across diverse simulated manipulation tasks. On 2,000 embodiment-scene-held-out evaluation episodes, OmniAct achieves 63.0% success, compared to 17.8% for pi 0.5 and 57.9% for the strongest baseline; on the task families GPT-6 Astra was evaluated on, it achieves 64.7% against GPT-6 Astra's 41.1%. On a previously unseen real-world robot, it achieves nearly twice the success rate of the next best method, MolmoAct2. Beyond task success, we observe that OmniAct learns distinct manipulation strategies that exploit the capabilities and accommodate the limitations of different morphologies. Project: https://omniact.github.io/
