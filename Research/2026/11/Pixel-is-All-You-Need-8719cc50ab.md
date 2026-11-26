---
title: "Pixel is All You Need"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 85
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22820"
tags: ["像素空间生成", "视觉推理", "缩放律"]
---

# Pixel is All You Need

训练无文本通路的纯像素空间生成模型，直接在画布上读写与推理，呈现随规模幂律提升和逐帧写中间步骤的链式推理效应。

[阅读原文](https://arxiv.org/abs/2611.22820)

## 内容

arXiv:2611.22820v2 Announce Type: replace
Abstract: Text, images, audio, touch, and even robot actions can, in principle, all be rendered onto a single canvas, suggesting an ambitious goal of unifying all modalities within vision. Language provides the natural first test. To subsume it, a visual model must reason directly over text in pixels. Across a wide range of image, video, and unified multimodal generators, however, we find that their visual generation modules cannot perform symbolic reasoning over text on the canvas. They succeed only when an underlying text module or prompt rewriter already supplies the answer, effectively reducing the generator to a mere renderer, a limitation that post-training does little to resolve. To test whether this failure stems from pixels themselves or from current training paradigms, we train a family of purely pixel-space generative models from scratch without any text pathway. With images as their sole input and output, these models read questions, write intermediate steps, and produce answers directly on the canvas. Remarkably, they exhibit hallmark behaviors of large language models. Performance improves predictably with scale following a power law. Writing intermediate steps frame by frame substantially outperforms single-frame answering, echoing chain-of-thought, while reinforcement-learning post-training further strengthens reasoning. Moreover, sharing one canvas allows the same model to reason across modalities, a capability that text-only language models lack. To the best of our knowledge, this is the first systematic study of these phenomena in purely pixel-space generative models free of text tokens.
