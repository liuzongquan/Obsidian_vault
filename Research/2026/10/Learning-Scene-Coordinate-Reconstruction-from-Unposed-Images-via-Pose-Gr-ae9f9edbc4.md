---
title: "Learning Scene Coordinate Reconstruction from Unposed Images via Pose Graph Optimization"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.35501"
tags: ["位姿图优化", "SfM", "不确定性加权"]
---

# Learning Scene Coordinate Reconstruction from Unposed Images via Pose Graph Optimization

在ACE-Zero基础上引入位姿图优化与不确定性加权，抑制无位姿SfM的位姿漂移。

[阅读原文](https://arxiv.org/abs/2610.35501)

## 内容

arXiv:2610.35501v1 Announce Type: new
Abstract: Learning-based structure-from-motion methods such as ACE-Zero have demonstrated strong performance in estimating cameraposes and scene coordinates from unordered image collections without requiring ground truth supervision. However, the lack of global and multi-view consistency constraints in ACE-Zero can lead to pose drift and misalignment, particularly in complex or ambiguous scenes. In this work, we propose a hybrid framework that integrates pose graph optimization (PGO) into ACE-Zero to refine camera poses and suppress incorrect refinements. We construct pose graphs directly from ACE-Zero outputs by extracting relative pose constraints from predicted scene coordinates. Furthermore, we introduce an uncertainty-aware optimization strategy by estimating confidence scores using geometric priors, including epipolar and optical flow consistencies across views. Our approach improves the robustness and accuracy of pose estimation, demonstrating that global geometric reasoning can effectively complement learning-based inference in structure-from-motion.
