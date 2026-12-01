---
title: "ClayBench: Evaluating Text-to-Clay-to-Video Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40848"
tags: ["ClayBench", "文本到视频", "3D布局"]
---

# ClayBench: Evaluating Text-to-Clay-to-Video Generation

提出ClayBench，拆解文本到黏土到视频两阶段，诊断3D布局与渲染错误来源。

[阅读原文](https://arxiv.org/abs/2611.40848)

## 内容

arXiv:2611.40848v1 Announce Type: new
Abstract: Video generation models synthesize photorealistic shots, yet their 4D geometry frequently deviates from complex instructions governing subject staging, occlusion order, camera motion, and event timing. A two-stage code-then-paint pipeline addresses this gap: a coding agent first constructs an untextured 3D layout (Text-to-Clay, T2C), which a video generation model then renders into pixels (Clay-to-Video, C2V). When this pipeline fails, however, existing benchmarks cannot trace whether the error arises in T2C or C2V. We introduce ClayBench, an end-to-end diagnostic benchmark that disentangles both stages by scoring the clay videos and the final videos against a unified three-level checklist (Universal, Categorical, and Instance). Derived from real shots across four video types, ClayBench controls complexity via k difficulty knobs and compares Coarse, Detailed, and Depth-Semantic clay representations. Benchmarking three coding agents and three video generation models yields three key insights. First, generative rendering is a major bottleneck: video generation models lose 29 to 45% of the checks satisfied in the clay, shrinking the T2C quality gaps across coding agents after rendering, with Dynamic checks lost mainly in C2V and Temporal checks failing mainly in T2C. Second, clay conditioning outperforms Image-to-Video (I2V) at every difficulty level k. Third, higher clay scores do not guarantee better final videos: video generation models repair many clay errors, Depth-Semantic clay reaches the highest Overall despite the lowest T2C score, and the best representation depends on the video generation model and video type.
