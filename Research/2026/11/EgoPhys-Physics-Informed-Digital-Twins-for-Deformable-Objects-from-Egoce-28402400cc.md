---
title: "EgoPhys: Physics-Informed Digital Twins for Deformable Objects from Egocentric Video"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.16202"
tags: ["EgoPhys", "可变形物体", "数字孪生"]
---

# EgoPhys: Physics-Informed Digital Twins for Deformable Objects from Egocentric Video

提出EgoPhys从单段第一人称RGB交互构建可变形物体物理孪生，用弹簧-质量模型与残差学习提升未来预测。

[阅读原文](https://arxiv.org/abs/2606.16202)

## 内容

arXiv:2606.16202v2 Announce Type: replace-cross
Abstract: Humans naturally understand object physics through everyday interactions, but predicting how deformable objects, such as soft objects and fabrics, respond to manipulation remains a major challenge for computer vision and robotics. Existing deformable physical twin methods typically rely on controlled multi-view or depth capture and costly per-object physical refinement. We present EgoPhys, a framework for constructing predictive deformable physical twins from a single egocentric RGB interaction. EgoPhys combines persistent correspondences with per-frame monocular 3D observations to fit a sequence-specific spring-mass model from moving-camera observations. Because a short interaction weakly constrains fine-grained local stiffness, EgoPhys amortizes this refinement across training interactions using a compact state-conditioned residual model that predicts bounded local corrections around the sequence-specific estimate and remains frozen at test time. Experiments show improved held-out future prediction over adapted deformable-twin baselines, with the amortized residual further improving prediction while reducing local-refinement cost by approximately 10-59x over dense per-spring optimization. The resulting twins also support deformable-object action selection, with representative physical robot manipulation providing a qualitative proof of concept.
