---
title: "Same Clip, Different Moment: Temporal Twins for Contextual Safety in Multimodal Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38047"
tags: ["时间孪生", "视频安全监控", "反事实剪辑"]
---

# Same Clip, Different Moment: Temporal Twins for Contextual Safety in Multimodal Models

用207个反事实时间孪生剪辑审计六个前沿模型视频安全监控，危险移除后预警最多下降77个百分点。

[阅读原文](https://arxiv.org/abs/2611.38047)

## 内容

arXiv:2611.38047v1 Announce Type: new
Abstract: Frontier multimodal models are increasingly evaluated as real-time video safety monitors, yet standard benchmarks score warnings only against retrospective onset timestamps on unedited clips. Such evaluation cannot distinguish genuine hazard recognition from scene priors or indiscriminate alarming. We address this gap by auditing six frontier models across 925 real dashcam and everyday clips through two lenses: full temporal warning and risk trajectories anchored against human raters viewing identical frames, and 207 counterfactual temporal twins that generatively erase or recolour the implicated road user alongside matched editing controls. Our evaluation reveals that annotated onsets lag human perception, with raters already warning before onset on 29% of hazard clips, while all six models trail human onset discrimination by 0.06-0.18 AUC and fail in opposite ways: warning chronically during benign lead-up or staying silent as impact approaches. An independent edit audit and blinded human observer confirm that hazard removal cuts pre-impact warnings by up to 77 percentage points where removal succeeds and has no effect where edits fail, yet over-sensitive monitors continue warning without visible cues a person would act on. We release our evaluation code, counterfactual twins, and anonymized annotations for auditing future video safety monitors.
