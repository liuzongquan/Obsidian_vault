---
title: "Entropogram-guided Visual Realignment Decoding: Capturing the Rhythm of Multimodal Reasoning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.06415"
tags: ["熵引导解码", "多模态推理幻觉", "视觉重对齐"]
---

# Entropogram-guided Visual Realignment Decoding: Capturing the Rhythm of Multimodal Reasoning

分析MLLM解码熵动态识别幻觉模式，提出熵感知自省框架在检出可疑状态时进行视觉重对齐，六个基准稳定提升。

[阅读原文](https://arxiv.org/abs/2611.06415)

## 内容

arXiv:2611.06415v1 Announce Type: new
Abstract: Multimodal large language models (MLLMs) have demonstrated remarkable progress on cross-modal reasoning tasks, yet they continue to suffer from hallucinations in long-chain reasoning processes. In this work, we revisit hallucination in MLLMs from the perspective of reasoning generation dynamics. We argue that entropy is not merely a static measure of uncertainty but a structured signal that reflects how modality information is integrated throughout decoding. Through systematic analysis, we identify two characteristic entropy patterns associated with hallucination behaviors: (1) a generally high-confidence regime corresponds to premature convergence to inappropriate multimodal interactions; and (2) local abrupt entropy transitions are associated with reasoning instability and hallucination onset. Building on these observations, we propose an entropy-aware self-introspective framework for MLLM reasoning. Our method continuously tracks entropy dynamics during decoding and performs targeted visual re-alignment when suspicious hallucination states are detected, encouraging the model to re-examine salient visual evidence at critical reasoning stages. Extensive experiments across six multimodal reasoning benchmarks spanning nine distinct evaluation settings demonstrate that our approach delivers robust improvements in reasoning accuracy and hallucination robustness, while providing new insights into the generation dynamics underlying MLLM failures. The code is available at: https://github.com/jden4524/SelfRetrospectiveDecoding.
