---
title: "Robot Learning with Visual Predicted Force"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.04741"
tags: ["视觉力预测", "机器人操作", "Fin Ray"]
---

# Robot Learning with Visual Predicted Force

提出用Fin Ray夹爪形变进行视觉力预测，并训练动作-力策略，在采摘、抓取和插接任务中验证。

[阅读原文](https://arxiv.org/abs/2610.04741)

## 内容

arXiv:2610.04741v2 Announce Type: replace-cross
Abstract: Force-aware manipulation typically relies on specialized force or tactile sensors. We show that force-aware manipulation can instead be achieved through visual force prediction from the deformation of a compliant Fin Ray gripper. Our approach trains two models. First, we train a visual force estimator on calibration data and use it to annotate task demonstrations with force estimates. Second, we train an action--force proposal policy on these force-augmented demonstrations to jointly generate candidate robot actions and their associated forces. At test time, we sample candidate actions and the forces they are expected to produce, then execute the action whose predicted force is closest to a target from the demonstrations. We evaluate our approach on berry picking, empty-can grasping, in-hand reorientation, and plug insertion. Our results show that visual force prediction can guide inference-time action selection for contact-rich manipulation without requiring force or tactile sensors at deployment.
