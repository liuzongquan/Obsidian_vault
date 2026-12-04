---
title: "StableVG: Maintaining Language-Target Correspondence for Robust Remote Sensing Visual Grounding"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 67
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05066"
tags: ["遥感视觉定位", "多模态MoE", "TriS-RSVG"]
---

# StableVG: Maintaining Language-Target Correspondence for Robust Remote Sensing Visual Grounding

StableVG用物理启发MoE与目标索引记忆保持语言-目标对应，三模态36种设置平均mIoU达41.69%。

[阅读原文](https://arxiv.org/abs/2612.05066)

## 内容

arXiv:2612.05066v1 Announce Type: new
Abstract: Remote sensing visual grounding localizes an object specified by attributes, location, or contextual relations in a natural-language description. However, imaging modalities, description detail, and observation conditions alter the evidence used to identify a target, making language-target correspondence difficult to maintain. To this end, we introduce StableVG, an adaptation framework designed to maintain this correspondence through feature adaptation and prediction constraints. The physics-inspired mixture of experts (PI-MoE) combines shared features with modality-specific cues from optical, SAR, and infrared imagery. The target-indexed memory associates localization predictions across three description levels and provides historical references for target identity. To regularize sensitivity to appearance changes, we perturb the statistics of the adapted visual features and attenuate the perturbations at locations sensitive to the target's text-conditioned score. The perturbed predictions are constrained by both clean predictions and cross-description memory, linking robustness training to the same target references used for language consistency. Meanwhile we construct TriS-RSVG (Tri-Axis Stability Benchmark for Remote Sensing Visual Grounding), a ship-focused benchmark, and evaluate StableVG in 36 settings spanning three modalities, three description levels, and clean or modality-specific degraded conditions. On GroundingDINO, StableVG updates 1.54 million parameters and achieves 41.69% mIoU, averaged equally over the 36 settings, exceeding LoRA by 11.43 percentage points. The code will be released at https://github.com/KIKYOUWY/StableVG.
