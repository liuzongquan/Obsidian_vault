---
title: "DynEoMT: Learning Object Dynamicity from Online Segmentation Queries"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.14466"
tags: ["DynEoMT", "目标动态性", "视频分割"]
---

# DynEoMT: Learning Object Dynamicity from Online Segmentation Queries

在既有分割查询上加轻量动态性头，无需显式运动输入即可预测目标是否独立于相机运动。

[阅读原文](https://arxiv.org/abs/2609.14466)

## 内容

arXiv:2609.14466v2 Announce Type: replace
Abstract: Video segmentation models delineate and associate regions over time, but do not explicitly indicate whether they move independently of the camera. Query-based architectures propagate region representations across frames, raising a central question: can existing segmentation queries also support dynamicity prediction? We introduce DynEoMT, which adds a lightweight dynamicity head to existing segmentation queries without altering the segmentation or query-propagation architecture. To supervise this additional task, we generate class-agnostic pseudo-labels offline from camera-compensated optical flow. At inference, DynEoMT requires only the current frame and propagated queries, without explicit motion or geometric inputs. On VIPSeg, an MLP probe trained on frozen ViT-L queries achieves conditional balanced accuracy within 0.05 percentage points of full fine-tuning, suggesting that dynamicity-relevant information is already accessible in these representations. Across VIPSeg, OVIS, YouTube-VIS 2022, and VSPW, the ViT-B variant achieves conditional balanced accuracies of 84.30%, 67.98%, 68.59%, and 87.64%, respectively, while largely preserving segmentation performance with minimal overhead in the measured inference path.
