---
title: "Visual Marking as a Native Reasoning Capability for Multimodal LLMs"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.20278"
tags: ["SelfMark", "视觉标记", "多模态推理"]
---

# Visual Marking as a Native Reasoning Capability for Multimodal LLMs

让多模态大模型在原生视觉特征空间内定位并绘制视觉标记，六个基准上超越任务专用方法。

[阅读原文](https://arxiv.org/abs/2611.20278)

## 内容

arXiv:2611.20278v1 Announce Type: new
Abstract: Visual reasoning often requires maintaining intermediate spatial states that are difficult to express in text. Existing approaches either rely on external drawing tools or image generators, or encode these states in latent tokens without explicit spatial correspondence to the input image. We introduce SelfMark, which enables MLLMs to construct and use visual marks directly in their native visual feature space. By treating the visual token grid as a canvas, SelfMark establishes explicit spatial correspondence between marks and images. This is achieved through a locate-mark-read procedure, where the model identifies relevant locations, constructs task-dependent mark features, and reads the resulting visual features to guide its reasoning. We jointly train a single model on spatial planning, dense counting, high-resolution VQA, and line tracing. Across six benchmarks, SelfMark outperforms state-of-the-art MLLM-based methods specialized for individual tasks. These improvements also persist with a stronger backbone, demonstrating the effectiveness of visual marking across different model capabilities. Overall, SelfMark provides a unified approach to visual reasoning by integrating spatially grounded marks directly into the visual feature space of MLLMs.
