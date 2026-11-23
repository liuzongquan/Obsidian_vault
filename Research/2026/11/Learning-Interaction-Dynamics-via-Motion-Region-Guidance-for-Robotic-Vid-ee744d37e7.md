---
title: "Learning Interaction Dynamics via Motion-Region Guidance for Robotic Video World Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.27344"
tags: ["MoReWorld", "机器人世界模型", "交互动态"]
---

# Learning Interaction Dynamics via Motion-Region Guidance for Robotic Video World Models

提出MoReWorld，以运动区域引导机器人视频世界模型，在WorldSimProbe提升交互动态保真度。

[阅读原文](https://arxiv.org/abs/2611.27344)

## 内容

arXiv:2611.27344v1 Announce Type: cross
Abstract: Action-conditioned video world models imagine future observations under candidate robot actions, providing a promising visual tool for robot policy evaluation and interaction simulation. However, existing video world models often optimize global reconstruction errors instead of emphasizing interaction-relevant regions. As a result, they may preserve overall scene appearance but overlook local interaction details, leading to physically implausible outcomes such as hallucinated contact effects and inconsistent robot-object interactions. We introduce MoReWorld, a unified motion-region-guided framework that uses a shared motion region, the part of the environment that moves in response to the robot's actions, to focus dynamics learning and video generation on interaction-relevant regions. The same motion region guides local motion prediction, region-aware supervision, and motion-gated future-feature conditioning. At inference time, the motion region is predicted as a motion probability map from visual history and robot actions, without requiring future observations or ground-truth motion labels. On WorldSimProbe, MoReWorld achieves the highest overall simulator-faithfulness score, with the strongest performance on local consistency, global consistency, and interaction dynamics. These results indicate that motion-region guidance helps the model preserve scene-level consistency while more faithfully predicting action-conditioned interaction dynamics.
