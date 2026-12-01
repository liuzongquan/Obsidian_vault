---
title: "GeoRecall: Streaming Spatial Reasoning through Cross-Level Geometry and Historical Evidence Re-reading"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40597"
tags: ["GeoRecall", "流式空间推理", "历史证据重读"]
---

# GeoRecall: Streaming Spatial Reasoning through Cross-Level Geometry and Historical Evidence Re-reading

提出GeoRecall，在流式空间问答中耦合跨层几何交互与问题条件历史证据重读。

[阅读原文](https://arxiv.org/abs/2611.40597)

## 内容

arXiv:2611.40597v1 Announce Type: new
Abstract: Streaming spatial question answering requires vision-language models (VLMs) to reason over causally observed RGB streams, where relevant spatial evidence may precede a query. Despite progress in geometry-enhanced VLMs, integrating multilevel geometry during streaming observation and accessing corresponding historical geometry at answer time remain challenging. We propose GeoRecall, a streaming spatial reasoning framework that couples observation-time visual--geometric interaction with answer-time historical evidence re-reading. It comprises two complementary mechanisms: Cross-Level Visual--Geometric Interaction (CVGI) and Question-Conditioned Historical Evidence Re-reading (QHER). CVGI injects multilevel causal geometric features into evolving visual representations at multiple language-model layers. QHER separates question-agnostic evidence preservation during streaming observation from question-conditioned retrieval at answer time. When answer generation is triggered, the current question guides the construction of source-bound Evidence Tokens from retained observations. Geometry Readers use these tokens to progressively access the corresponding multilevel geometric features retained in memory, refining historical spatial evidence without re-encoding past frames. As an auxiliary training-free inference extension, Bounded Dual-KV Management (BDKM) independently manages the Geometry KV and Qwen KV caches under separate capacity budgets for long-stream inference. Experiments across four benchmarks show that GeoRecall achieves state-of-the-art overall performance on Stream3D-Bench and competitive results on three additional spatial benchmarks.
