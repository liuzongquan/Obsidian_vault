---
title: "SCROLL: Lightweight Visual Indexing for On-Demand Evidence Exploration for Streaming Video Understanding"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39323"
tags: ["SCROLL", "流式视频理解", "视觉索引"]
---

# SCROLL: Lightweight Visual Indexing for On-Demand Evidence Exploration for Streaming Video Understanding

提出免训练SCROLL分离轻量流式索引与查询时证据探索，在OVO-Bench上总体准确率达74.00%，回溯提升13.16点。

[阅读原文](https://arxiv.org/abs/2611.39323)

## 内容

arXiv:2611.39323v1 Announce Type: new
Abstract: Streaming video understanding seeks to answer questions about unfolding video streams, including events observed long before a query arrives. This requires continuously processing incoming frames while keeping historical evidence accessible. Existing approaches construct semantic memories through repeated generative vision-language model (VLM) inference or maintain visual memories through compression and selection. The former incurs recurring streaming-time overhead, while both may discard visual evidence needed for unforeseen queries. We argue that streaming memory should make historical visual evidence efficiently accessible during streaming, enabling exploration and interpretation on demand. To this end, we propose SCROLL, a training-free streaming video understanding framework that separates lightweight streaming-time indexing from adaptive query-time evidence exploration. SCROLL-Index incrementally maintains a source-linked visual index without generative VLM inference, while SCROLL-Explorer uses an iterative Assess-Search-Keep (ASK) process to assess evidence sufficiency, retrieve historical observations, and selectively retain visual context. On OVO-Bench with Qwen3-VL-8B, SCROLL achieves 74.00% overall accuracy, averaged over real-time perception and backward tracing, improving overall and backward-tracing accuracy by 6.94 and 13.16 percentage points, respectively, over the Recent8 baseline. SCROLL also achieves 84.47% on StreamingBench, while SCROLL-Index maintains an average frame-ingestion latency of around 0.25 seconds under continuous 1 FPS input on a single RTX A5000 GPU. The source code will be released.
