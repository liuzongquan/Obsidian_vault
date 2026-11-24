---
title: "Seeing 3D Occupancy Through Scene-Adaptive Projection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28629"
tags: ["3D占用预测", "场景自适应投影", "深度先验"]
---

# Seeing 3D Occupancy Through Scene-Adaptive Projection

用冻结深度先验构建场景自适应参考点与径向特征聚合，Occ3D上达SOTA。

[阅读原文](https://arxiv.org/abs/2611.28629)

## 内容

arXiv:2611.28629v1 Announce Type: new
Abstract: Vision-based 3D occupancy prediction infers voxel-wise geometry and semantics from multi-view images, where 2D-to-3D view transformation is a crucial step. Many existing methods adopt a backward-projection paradigm, projecting uniformly distributed 3D reference points onto image planes to aggregate multi-view features. However, their scene-agnostic sampling patterns overlook the non-uniform distribution of scene geometry, allocating many references to empty space and reducing sampling efficiency under a fixed sampling budget. To address this challenge, we propose SAP, a scene-adaptive projection framework that leverages depth-based geometric priors to guide view transformation. Specifically, we back-project metric depth maps predicted by a frozen depth model into 3D space to obtain geometric priors. To leverage these priors, we design a Scene-Adaptive Projection Encoder comprising two complementary components. First, Prior-Guided Reference Generation constructs a hybrid reference set for feature sampling, allocating references within prior-supported height regions and retaining full-range sampling where valid support is unavailable. Furthermore, to account for potential spatial misalignment caused by depth estimation errors, Radial-Structured Feature Aggregation explores multiple candidate locations through learned radial offsets to aggregate potentially displaced feature evidence. Extensive experiments on Occ3D demonstrate that SAP achieves state-of-the-art performance and consistently improves results across diverse occupancy frameworks.
