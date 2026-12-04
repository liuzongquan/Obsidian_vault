---
title: "Localizing Temporal Errors in AI-Generated Videos via JEPA Predictive Inconsistency"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05238"
tags: ["JEPA-Loc", "视频生成", "时序错误定位"]
---

# Localizing Temporal Errors in AI-Generated Videos via JEPA Predictive Inconsistency

提出JEPA-Loc，利用V-JEPA/I-JEPA预测不一致性定位AI生成视频的时序错误。

[阅读原文](https://arxiv.org/abs/2612.05238)

## 内容

arXiv:2612.05238v1 Announce Type: new
Abstract: Current video generation models produce various localized spatiotemporal defects, from low-level visual artifacts to high-level physically invalid motion. Existing evaluation metrics only measure global visual quality but fail to locate frame/segment-level errors, hindering fine-grained quality analysis and post-processing refinement. To resolve this gap, we define a binary temporal error localization task to identify localized generation flaws. We present JEPA-Loc, a lightweight reference-free framework utilizing V-JEPA/I-JEPA prediction surprises for temporal error localization. Instead of treating JEPA merely as a frozen encoder, we take its latent prediction discrepancies as core error cues and enhance them with multi-scale temporal aggregation and graph-based structural modeling for hierarchical fine-grained reasoning. Extensive experiments validate the effectiveness of our predictor-driven signals for temporal error localization. Our method establishes a robust lightweight baseline and provides practical insights for fine-grained quality assessment of synthetic videos.
