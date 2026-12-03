---
title: "PACR: Physics-Aware Constraint Regularization for Bridging the Planning-to-Execution Gap in End-to-End Autonomous Driving"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03194"
tags: ["PACR", "自动驾驶", "物理约束"]
---

# PACR: Physics-Aware Constraint Regularization for Bridging the Planning-to-Execution Gap in End-to-End Autonomous Driving

提出即插即用物理感知约束正则化框架，对齐轨迹与车辆道路能力，减少物理违规并提升闭环驾驶表现。

[阅读原文](https://arxiv.org/abs/2612.03194)

## 内容

arXiv:2612.03194v1 Announce Type: cross
Abstract: Imitation learning teaches end-to-end autonomous driving planners where to go, but does not force their predicted motions to stay within vehicle and road capabilities. Consequently, geometrically accurate trajectories can still demand accelerations or steering actions that the execution system cannot realize. Existing remedies are typically architecturally intrusive and environment-rigid, altering inference pipelines while overlooking varying vehicle platforms and road friction. To bridge this planning-to-execution gap, we propose PACR (Physics-AwareConstraintRegularization), a plug-and-play framework that explicitly aligns trajectory demands with vehicle--road capability limits. By normalizing analytically reconstructed motion and actuation demands against target capability limits, PACR establishes a unified feasibility boundary at $\rho=1$. Rather than suppressing motion indiscriminately, PACR selectively penalizes only local violations, preserving full driving agility within the capability while guiding the planner toward physically executable plans. To verify its closed-loop benefits across diverse execution environments, we further build Bench2Drive-PACR across multiple vehicle platforms and road-friction conditions. Experiments on Bench2Drive-PACR and NAVSIM show that PACR reduces physical violations and relieves controller saturation, translating improved planning feasibility into superior trajectory tracking and higher driving scores.
