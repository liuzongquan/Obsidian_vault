---
title: "Semantic Guidance for Joint Infrared-Visible Video Fusion and Frame Interpolation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.24277"
tags: ["SAFI", "红外可见光融合", "帧插值"]
---

# Semantic Guidance for Joint Infrared-Visible Video Fusion and Frame Interpolation

提出SAFI，用目标时刻语义引导红外与可见光视频联合插值和融合，在三个数据集上提升视觉质量并保持跟踪性能。

[阅读原文](https://arxiv.org/abs/2611.24277)

## 内容

arXiv:2611.24277v1 Announce Type: new
Abstract: Infrared and visible video fusion at high frame rates requires recovering missing observations when camera rates differ or fall below the desired output rate. Cascading interpolation and fusion can accumulate errors and cause brightness fluctuations. Motion and occlusion further complicate content selection, particularly when missing visible frames also remove direct semantic guidance. We propose SAFI, which uses semantics at the target time to guide joint interpolation and fusion. When the visible frame rate exceeds the infrared rate, available visible frames provide semantic context directly. At times without visible observations, motion guides local matching, and propagation recovers semantics from neighboring frames. Semantic context complements aligned image features at the target time, while matching confidence helps select reliable infrared and visible information. Reconstruction and fusion share source selection within each scale, allowing supervision on missing frames to guide fusion. To preserve visible appearance and reduce flicker, we bound thermal enhancement and penalize brightness inconsistencies across frames while accounting for changes in thermal contrast. Experiments on three datasets show improved visual quality with less computation than cascaded baselines and consistent temporal gains when input rates differ. SAFI maintains strong downstream tracking performance despite missing frames. The code is available at https://github.com/XylonXu01/SAFI.
