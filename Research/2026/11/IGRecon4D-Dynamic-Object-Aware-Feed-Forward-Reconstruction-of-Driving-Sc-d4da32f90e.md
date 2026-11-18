---
title: "IGRecon4D: Dynamic-Object-Aware Feed-Forward Reconstruction of Driving Scenes"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 68
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.21126"
tags: ["IGRecon4D", "4D重建", "自动驾驶"]
---

# IGRecon4D: Dynamic-Object-Aware Feed-Forward Reconstruction of Driving Scenes

论文提出 IGRecon4D，用实例先验蒸馏与 LiDAR 锚定高斯位置改进驾驶场景前馈 4D 重建。

[阅读原文](https://arxiv.org/abs/2611.21126)

## 内容

arXiv:2611.21126v2 Announce Type: replace
Abstract: Feed-forward 4D driving-scene reconstruction enables efficient modeling of dynamic autonomous-driving scenes, but current methods suffer from two complementary failure modes: semantic leakage of traffic participants into the static representation and geometric drift of Gaussian locations across viewpoints. We propose \textbf{IGRecon4D}, a feed-forward dynamic scene reconstruction framework that addresses these failures with training-time instance-prior distillation and LiDAR-anchored Gaussian positioning. Specifically, an instance-level semantic branch provides a potentially dynamic participant prior, which is distilled into dynamic-mask learning through the Instance-Dynamic Consistency Constraint to encourage high-recall localization of traffic-participant regions prone to dynamic-static leakage. In parallel, sparse LiDAR measurements guide dense depth estimation, and the resulting depths are back-projected to anchor Gaussian positions for improved multi-view geometric consistency. Experiments on the Waymo Open Dataset and zero-shot evaluation on nuScenes demonstrate improved full-image reconstruction on the main benchmark and stronger traffic-participant-region reconstruction under cross-dataset evaluation.
