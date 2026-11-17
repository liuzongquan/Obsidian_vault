---
title: "Image Rotation Angle Estimation: Five Circular-Aware Methods Across Sixteen Architectures"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 66
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.25351"
tags: ["旋转角估计", "圆形损失", "CSL标注"]
---

# Image Rotation Angle Estimation: Five Circular-Aware Methods Across Sixteen Architectures

系统比较五种圆形感知图像旋转角估计方法在16种架构上的表现，圆形平滑标签分类法误差最低。

[阅读原文](https://arxiv.org/abs/2603.25351)

## 内容

arXiv:2603.25351v2 Announce Type: replace
Abstract: Automatic image rotation estimation is a key preprocessing step in many vision pipelines, yet challenging because angles have circular topology, creating boundary discontinuities that hinder standard regression. We present a comprehensive study of five circular-aware methods for global orientation estimation: three regression based (direct angle with circular loss, unit vector, phase-shifting coder) and two classification based (angular binning, circular Gaussian distribution). Using transfer learning from ImageNet-pretrained models, we evaluate them across sixteen modern architectures and two data regimes of natural images, small-scale DRC-D and large-scale COCO. Classification approaches are the stronger family, attaining the lowest error on thirteen of the sixteen DRC-D backbones. The decisive ingredient is supervision that encodes angular neighborhood structure: plain cross-entropy lacks it and fails intermittently, while circular smooth labels (CSL) eliminate every observed training failure and reach the lowest DRC-D error, 0.81{\deg} mean absolute error (MAE). On COCO, the common rotate-and-crop protocol leaks the applied angle through the rotated JPEG block grid, a shortcut that the classification heads learned and the regression heads largely did not. Re-encoding every training view after rotation suppresses it. Under this trace-free protocol and on re-encoded test views, classification again leads on all three backbones tested, and the circular Gaussian distribution (CGD) with ConvNeXt V2 Base reaches 3.76{\deg} on COCO 2017 (three-run mean), against 6.09{\deg} for the strongest prior model on the same views. CSL and CGD are also the cheapest methods to train.
