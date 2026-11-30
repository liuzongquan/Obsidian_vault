---
title: "W$^3$Gaze VQA: Do Vision Large Language Models Know Who Looks at What, and When?"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36731"
tags: ["W3Gaze VQA", "社交注视", "视频基准"]
---

# W$^3$Gaze VQA: Do Vision Large Language Models Know Who Looks at What, and When?

发布首个手工标注社交与时序注视推理视频基准W3Gaze VQA，16个VLLM最高仅答对41%。

[阅读原文](https://arxiv.org/abs/2611.36731)

## 内容

arXiv:2611.36731v1 Announce Type: new
Abstract: Social gaze understanding goes beyond the prediction of gaze direction. It requires knowing who is looking at what and how shared attention changes among people over time. Vision Large Language Models (VLLMs) can answer such questions. However, current gaze benchmarks do not test their capability since they mainly concentrate on gaze localisation in static images or use automatically annotated datasets, while overlooking the temporal nature of attention changes. In this work, we introduce W$^3$Gaze VQA, the first manually annotated video benchmark for social and temporal gaze reasoning, asking who looks at what and when. The dataset consists of 381 video clips, with around 7K manually annotated key frames that yield around 640K frame-level QA pairs across nine question types with around 16K video-level temporal questions. All appearance, gaze, and social attention annotations were created and verified by human annotators. We also provide ground truth corrections for the gaze annotations of 50 ChildPlay videos. Finally, we introduce a training-free gaze tracking agent that needs 85% fewer estimator calls than estimating gaze in every frame. Across 16 VLLMs, the strongest model answers only 41% of the questions correctly, and average accuracy falls from 32% on frame-level questions to 21% on temporal questions, showing that following gaze attention through time remains an open challenge. The code is publicly available at https://github.com/shayan137/GazeVQA.
