---
title: "RVG-Bench: A Benchmark for Reasoning-Driven Audio-Visual Temporal Grounding"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-10-26T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.32268"
tags: ["RVG-Bench", "时序定位", "音视频推理"]
---

# RVG-Bench: A Benchmark for Reasoning-Driven Audio-Visual Temporal Grounding

发布推理驱动的音视频时序定位基准，含1255个视频、1890个查询区间，最强模型mIoU仅49.6。

[阅读原文](https://arxiv.org/abs/2610.32268)

## 内容

arXiv:2610.32268v1 Announce Type: new
Abstract: Existing temporal video grounding (TVG) benchmarks primarily focus on localizing target video segments according to descriptive text queries of the visual content. However, real-world queries are more diverse and often require the model to first understand the user's intent before localization, such as finding visual evidence, identifying the cause of an event, or recalling a remembered moment, yet such queries remain largely overlooked. To mitigate this gap, we introduce RVG-Bench, a benchmark for reasoning-driven audio-visual temporal grounding, where every query is constructed such that the target segment can only be identified through reasoning about the query's underlying intent. We carefully construct the benchmark and rigorously verify its data quality to ensure models truly comprehend the audio-visual content. RVG-Bench comprises 1,255 videos and 1,890 query-interval pairs across eight reasoning types. We evaluate 22 models and find that the strongest, Qwen3.8-Omni-Flash, achieves only 49.6 mIoU. Through a series of controlled analyses, including oracle-grounding probes and test-time scaling experiments, we systematically examine where and why current models struggle, providing insights for future model development.
