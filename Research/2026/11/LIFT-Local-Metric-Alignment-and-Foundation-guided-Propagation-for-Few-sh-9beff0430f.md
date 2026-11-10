---
title: "LIFT: Local Metric Alignment and Foundation-guided Propagation for Few-shot Depth Completion"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.10729"
tags: ["LIFT", "少样本深度补全", "基础模型"]
---

# LIFT: Local Metric Alignment and Foundation-guided Propagation for Few-shot Depth Completion

提出LIFT利用冻结单目深度基础模型的尺度与特征先验，在NYUv2/KITTI少样本深度补全达SOTA。

[阅读原文](https://arxiv.org/abs/2611.10729)

## 内容

arXiv:2611.10729v1 Announce Type: new
Abstract: Few-shot depth completion aims to recover dense metric depth from sparse measurements using only a small number of target-domain annotations, offering a favorable balance between annotation cost and model adaptation. We propose LIFT, a framework that harnesses both depth and feature priors from a frozen pretrained monocular depth estimation (MDE) foundation model for few-shot depth completion. Specifically, LIFT first estimates local scale and shift parameters on a coarse grid and interpolates them into smooth, dense parameter fields, providing a spatially adaptive metric depth initialization. It then progressively refines this initialization through multi-scale depth propagation guided by foundation features. Finally, a lightweight residual decoder combines multi-level foundation features with propagation correction to refine the metric depth. Extensive experiments on NYUv2 and KITTI-DC demonstrate that our proposed method achieves state-of-the-art few-shot performance. The source code will soon be released.
