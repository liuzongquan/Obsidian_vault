---
title: "WildFlow: Monocular Dynamic SLAM via Online Flow Residual Learning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03881"
tags: ["WildFlow", "动态SLAM", "光流残差"]
---

# WildFlow: Monocular Dynamic SLAM via Online Flow Residual Learning

WildFlow在线从光流残差学习逐像素不确定性以抑制动态物体，四个数据集上相机跟踪平均最优。

[阅读原文](https://arxiv.org/abs/2612.03881)

## 内容

arXiv:2612.03881v1 Announce Type: new
Abstract: Most visual SLAM systems assume a static scene, which can limit tracking and reconstruction accuracy in dynamic environments. We present WildFlow, a monocular dynamic SLAM pipeline that learns per-pixel uncertainty online from optical flow. The predicted uncertainty reduces the influence of dynamic object on camera tracking. We robustly fit rigid flow to optical flow and define the differences between them as flow residuals. We use these noisy residuals from multiple keyframes to train a predictor conditioned on pretrained visual features, rather than to identify dynamic regions directly. This allows motion evidence from other keyframes to inform uncertainty predictions at pixels with similar visual features. The predicted uncertainty rescales correspondence confidence in bundle adjustment. Our system uses monocular RGB input without predefined semantic categories. Across Bonn, TUM, Wild-SLAM, and DROID-W, WildFlow achieves the best average camera tracking accuracy among the compared methods. Ablations show that learning uncertainty from flow residuals yields lower tracking error than using the residuals directly. The system processes the evaluated indoor benchmarks at around 10 FPS.
