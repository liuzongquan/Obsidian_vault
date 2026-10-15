---
title: "YOUDrive: Driving Style as a Composable Direction for End-to-End Autonomous Driving"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.14802"
tags: ["YOUDrive", "驾驶风格控制", "端到端自动驾驶"]
---

# YOUDrive: Driving Style as a Composable Direction for End-to-End Autonomous Driving

提出视觉-语言-动作规划器YOUDrive，通过任务向量实现可组合的连续驾驶风格控制，NAVSIM上PDMS达0.954。

[阅读原文](https://arxiv.org/abs/2610.14802)

## 内容

arXiv:2610.14802v1 Announce Type: cross
Abstract: End-to-end driving policies can achieve strong task performance while offering limited control over their driving style. Driving style describes how a vehicle accelerates, brakes, and maintains distance. Policies trained without explicit preference conditioning lack a direct mechanism for adjusting these behaviors at inference. We propose YOUDrive, a vision--language--action planner for continuous and composable driving-style control. Each teacher's behavior is distilled into a task vector, a learned parameter update that induces a style direction in the planner's representation. These directions can be scaled and combined at inference without retraining the backbone. Conditioned on these directions, a flow-matching decoder models a multimodal trajectory distribution and generates kinematically feasible motion alternatives. We introduce the Style Alignment Score (SAS) to describe human-referenced kinematic behavior after safety and task gating. On NAVSIM navtest, a single coefficient monotonically controls assertiveness across six teacher-derived personas, while PDMS remains above 0.90 across the tested individual and blended configurations, reaching 0.954. Further analyses reveal systematic policy-specific kinematics after controlling for scene context, whereas the evaluated discrete style labels provide limited additional explanatory power. Code, checkpoints, and the metric will be released.
