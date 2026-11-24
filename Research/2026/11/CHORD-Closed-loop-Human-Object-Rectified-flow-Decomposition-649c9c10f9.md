---
title: "CHORD: Closed-loop Human-Object Rectified-flow Decomposition"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28682"
tags: ["CHORD", "人-物交互生成", "rectified flow"]
---

# CHORD: Closed-loop Human-Object Rectified-flow Decomposition

提出两阶段rectified-flow框架CHORD，先规划物体6-DoF轨迹与接触状态，再补全人体关节，在InterAct上FID降33%、手部接触F1升至0.834。

[阅读原文](https://arxiv.org/abs/2611.28682)

## 内容

arXiv:2611.28682v1 Announce Type: new
Abstract: Text-driven 3D human-object interaction (HOI) generation requires synthesizing whole-body human and object motions that stay coupled through contact. Yet existing generators either entangle the core variables that govern an interaction (object pose, contacting regions, and limb posture) with dozens of subordinate joints, or plan only end-effectors or coarse trajectories. No stage of generation holds the interaction in a form that is both settled and observed, which leaves contact to external guidance, post-hoc refiners, or internal guidance without a surface measurement. We present CHORD, a two-stage rectified-flow framework that settles the interaction in a compact plan and observes that plan against the object surface while it is being generated. First, Draft uses twelve part tokens per temporal patch to jointly plan the 6-DoF object trajectory, contact states, and the end and middle joints of every kinematic chain. At each flow step, Draft decodes the expected interaction from the closed-form clean estimate, measures it against the object surface, and routes this feedback to the responsible part token with zero extra network evaluations. Second, Full keeps this plan unchanged and infills the remaining body and finger joints. On InterAct, CHORD reduces FID by 33% and lifts hand contact F1 from 0.730 to 0.834, while its feedback improves contact on unseen objects and transfers plug-and-play to existing HOI generators.
