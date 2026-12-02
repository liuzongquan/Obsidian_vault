---
title: "AirAlign: Geometry-Aware Relative Pose Alignment for UAV Last-Meter Navigation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 68
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.21926"
tags: ["AirAlign", "无人机", "相对位姿"]
---

# AirAlign: Geometry-Aware Relative Pose Alignment for UAV Last-Meter Navigation

以预训练视觉几何重建模型为骨干做RGB图像对相对位姿对齐，用场景不相交分折交叉验证与模型集成提升鲁棒性。

[阅读原文](https://arxiv.org/abs/2608.21926)

## 内容

arXiv:2608.21926v2 Announce Type: replace
Abstract: Unmanned aerial vehicle (UAV) navigation in modern low-altitude environments requires more accurate pose alignment in the final approach stage for target information acquisition or manipulation, making "last-meter" navigation increasingly important. However, severe viewpoint and appearance variations make this task challenging. To tackle this problem, we propose AirAlign, a framework for RGB-only image-pair relative pose alignment for UAVs. AirAlign uses a pretrained visual geometry reconstruction model as the backbone to extract geometry-aware features from source-target image pairs. In addition, to better utilize the limited training data, we split the training set into multiple scene-disjoint folds for unseen cross-validation and model selection. During inference, the predictions of the selected models are averaged to form the ensemble output of the overall framework. Experiments on the PairUAV challenge at the ACMMM 2026 Workshop on UAVs in Multimedia demonstrate the effectiveness and robustness of our method, while comprehensive ablation studies validate the contribution of each component.
