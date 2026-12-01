---
title: "GenLPO: Generation-Informed Local Preference Optimization for Driving World Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38965"
tags: ["GenLPO", "驾驶世界模型", "偏好优化"]
---

# GenLPO: Generation-Informed Local Preference Optimization for Driving World Models

提出GenLPO局部偏好优化，用物体错位和几何不一致定位生成区域，在nuScenes上使FVD分别降低17.5%和18.8%。

[阅读原文](https://arxiv.org/abs/2611.38965)

## 内容

arXiv:2611.38965v1 Announce Type: new
Abstract: Driving world models enable controllable synthesis of evolving traffic scenes for autonomous driving. While preference optimization offers a promising way to refine these models, video-level comparisons do not explicitly distinguish regions needing refinement, and random local selection ignores discrepancies in generated content. In generated driving scenes, object mismatches involving dynamic traffic participants and cross-frame geometric inconsistencies in static surroundings provide complementary cues for targeted region selection. Therefore, we propose GenLPO, a localized preference optimization framework that uses the model's own generations to guide both region selection and preference construction. Specifically, we introduce Object Mismatch Localization (OML) to identify missing or displaced traffic participants through object-level spatial correspondence, and Geometric Inconsistency Localization (GIL) to localize static-scene discrepancies through cross-frame geometric analysis. Generation-Informed Preference Construction (GIPC) constructs verified local preference pairs by replacing selected real-video regions with model-generated content while preserving surrounding context. These preferences drive region-aware direct preference optimization within an iterative generation-feedback loop. Experiments on nuScenes demonstrate consistent improvements across multiple metrics on MagicDrive-V2 and UniMLVG, including FVD reductions of 17.5% and 18.8%, respectively. Qualitative results further reveal clearer scene structures, more complete traffic content, and improved object-level visual fidelity.
