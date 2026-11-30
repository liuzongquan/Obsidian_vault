---
title: "MGOE: Mask-Guided Object Exclusion for Feed-Forward 3D Reconstruction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37560"
tags: ["MGOE", "物体排除", "前馈3D重建"]
---

# MGOE: Mask-Guided Object Exclusion for Feed-Forward 3D Reconstruction

提出MGOE掩码引导框架，让前馈3D重建排除指定物体并恢复被遮挡背景几何。

[阅读原文](https://arxiv.org/abs/2611.37560)

## 内容

arXiv:2611.37560v1 Announce Type: new
Abstract: We introduce MGOE, a mask-guided framework that enables feed-forward 3D reconstruction to exclude user-specified objects and recover background geometry supported by other input views. Dynamic objects can disrupt reconstruction, while even static objects may be unwanted in scene representations used by downstream applications. Deleting unwanted points after reconstruction does not itself recover the occluded background or correct camera pose errors caused by object motion. We train the model through geometry-guided synthetic occlusion, masking surfaces observed in other views while retaining their original geometric supervision. We study feature-wise linear modulation (FiLM) and attention bias as alternative mask-conditioning mechanisms, yielding MGOE(FiLM) and MGOE(AttnBias), respectively. The FiLM variant yields stronger object exclusion on real dynamic scenes, reducing median background depth AbsRel from 0.2457 to 0.0257 and median foreground leakage from 84.01\% to 2.74\% on Bonn relative to a controlled fine-tuning baseline. Evaluations on four clean-scene benchmarks further demonstrate that this configuration preserves general-purpose geometric reconstruction performance while improving selected metrics over a controlled fine-tuning baseline. Code is available at https://github.com/witsir/MGOE.
