---
title: "DreamCount: Imagine Before You Count"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39427"
tags: ["DreamCount", "开放词汇计数", "目标原型"]
---

# DreamCount: Imagine Before You Count

提出DreamCount用潜在Dream生成目标原型并用Lucid Guidance增强条件，在五个宿主和三个新基准上降低计数MAE。

[阅读原文](https://arxiv.org/abs/2611.39427)

## 内容

arXiv:2611.39427v1 Announce Type: new
Abstract: Text-guided open-vocabulary object counting (TOOC) methods perform well in familiar domains but struggle when the requested counting unit changes, when targets change in appearance, or when they blend into the background. A target state derived from text may only partly capture the target content (the category and intended counting unit) or the target's appearance in a particular image. We propose DreamCount, a model-agnostic framework for adapting a counting model's target state to the query and the image. Latent Dream generates target prototypes from Gaussian noise through conditional flow matching, using both text and image context. Lucid Guidance amplifies the difference between the text-conditioned and null-text velocities while keeping the image context fixed. Refine then adapts the prototypes to the observed target appearance using local visual evidence. We also introduce PolyCount, WaterCount, and CamoCount to evaluate granularity shifts, underwater appearance changes, and camouflage. Across five open-vocabulary hosts, DreamCount lowers mean absolute error (MAE) relative to the host baselines on the FSC-147 test split, on CARPK, and on all three new benchmarks. The largest reduction is 72.0% for CountSE on CARPK. On REC-8K, it reduces test MAE by 5.0% and 4.0% for GroundingREC and CAD-GD, respectively. An interactive demo accompanies this preprint.
