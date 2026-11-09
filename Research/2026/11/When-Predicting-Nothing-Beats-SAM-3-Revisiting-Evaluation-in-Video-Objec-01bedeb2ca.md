---
title: "When Predicting Nothing Beats SAM 3: Revisiting Evaluation in Video Object Segmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.02946"
tags: ["FaVOS", "视频目标分割", "体积J&F"]
---

# When Predicting Nothing Beats SAM 3: Revisiting Evaluation in Video Object Segmentation

发布FaVOS基准，揭示J&F指标在低可见度下失效，并提出Volumetric J&F。

[阅读原文](https://arxiv.org/abs/2610.02946)

## 内容

arXiv:2610.02946v2 Announce Type: replace
Abstract: Video Object Segmentation (VOS) in complex and long videos is increasingly important for real-world applications, where target objects often appear only intermittently within long temporal horizons. However, existing benchmarks largely focus on temporally salient objects that remain visible for most of the video. To address this gap, we introduce FaVOS (A Benchmark for Video Object Segmentation with Fractional Temporal Visibility), a benchmark designed to evaluate VOS methods under low temporal visibility. We show that, in this regime, the standard J&F metric can collapse VOS evaluation into absence classification, because empty predictions receive high rewards on target-absent frames. Consequently, even a trivial empty-mask predictor can outperform strong models such as SAM 3, revealing a fundamental mismatch between current metrics and practical VOS performance. To mitigate this issue, we propose Volumetric J&F, which evaluates mask sequences as spatio-temporal volumes and reduces the dominance of target-absence rewards while preserving sensitivity to segmentation quality and temporal structure. Project page: https://aidaslab.github.io/FaVOS.
