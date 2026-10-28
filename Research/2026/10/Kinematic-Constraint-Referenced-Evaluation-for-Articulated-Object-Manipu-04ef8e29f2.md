---
title: "Kinematic Constraint-Referenced Evaluation for Articulated Object Manipulation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.37550"
tags: ["CRS", "铰接物体", "策略评估"]
---

# Kinematic Constraint-Referenced Evaluation for Articulated Object Manipulation

提出约束参照评估指标，将末端运动投影到关节轴，区分沿约束进度与偏离约束的浪费。

[阅读原文](https://arxiv.org/abs/2610.37550)

## 内容

arXiv:2610.37550v1 Announce Type: cross
Abstract: Manipulation policies are evaluated predominantly by binary task success, which cannot tell whether the commanded gesture is the one the object's kinematics admit. We introduce Constraint-Referenced Strategy (CRS), which projects the commanded end-effector twist onto the object's joint axis, separating progress along the joint from off-constraint waste. CRS requires a joint model and a joint-following scripted controller derived from it, but no recorded demonstration or learned judge. On 74 simulated articulated objects, success registers three transfer failures as lower rates but attributes none, while the two CRS channels give each a distinct signature. A door-trained behavior-cloning policy opens drawers in 59 of 110 episodes, and in these passes it commands about $40\times$ the off-axis rotation of a drawer-trained policy's passes ($1.27$ vs.\ $0.032$~rad/s). Relative to a scripted controller scored with the same axis, CRS verdicts are unchanged under joint-axis errors up to $30^\circ$; absolute thresholds tolerate about $8^\circ$.
