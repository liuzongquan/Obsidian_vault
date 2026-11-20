---
title: "Thinking in Streams: Proactive Spatial Reasoning with Vision-Language Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25865"
tags: ["ProSpace-VLM", "流式空间推理", "主动响应"]
---

# Thinking in Streams: Proactive Spatial Reasoning with Vision-Language Models

提出ProSpace-VLM向VLM中间层注入因果几何编码，在流式视频中判断空间条件何时成立并响应。

[阅读原文](https://arxiv.org/abs/2611.25865)

## 内容

arXiv:2611.25865v1 Announce Type: new
Abstract: Recognizing when a requested spatial condition holds in streaming video can require maintaining and updating spatial knowledge across changing viewpoints. We study this capability through proactive spatial reasoning, where a model receives a query in advance and determines whether and when to respond as the stream unfolds. We introduce ProSpace-Bench, comprising nine tasks across object, camera, and scene reasoning, and ProSpace-Train for supervised training. To support spatial decisions, we propose ProSpace-VLM, which injects explicit geometric encodings estimated causally from incoming frames into intermediate VLM layers, using the existing KV cache as spatial memory and spatial token selection for efficient streaming. Experiments reveal a substantial gap between VLMs and humans, while ProSpace-VLM improves timely responses and correct abstention over fine-tuned baselines. Analyses examine how ProSpace-VLM represents previously observed spatial information across changing viewpoints.
