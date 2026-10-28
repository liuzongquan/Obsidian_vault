---
title: "Hy-Nomas: Towards Free-form Interactive World Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 84
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.36729"
tags: ["Hy-Nomas", "交互世界生成", "8B扩散"]
---

# Hy-Nomas: Towards Free-form Interactive World Generation

提出8B扩散视频世界模型Hy-Nomas，支持自由文本和多轮相机控制，生成可变长交互片段。

[阅读原文](https://arxiv.org/abs/2610.36729)

## 内容

arXiv:2610.36729v1 Announce Type: new
Abstract: Interactive world generation requires models to follow successive commands while preserving relevant history and action consequences. We present Hy-Nomas, a video world model with an 8B diffusion backbone that supports free-form text instructions and continuous camera control across multiple interaction turns. It generates variable-length segments conditioned on current inputs and cached history. Our central design aligns structured video captions with action-aware causal attention: descriptive context remains accessible across segments, while action instructions are restricted to their intended temporal windows. A vision-language Prompt Enhancer (PE) translates user requests and multimodal interaction histories into structured conditions for the next segment. A multi-stage curriculum progressively introduces causal generation, text interaction, camera control, and training on model-generated histories, followed by diffusion distillation. In human evaluation, Hy-Nomas shows superior performance over existing world models. We release model weights, code and benchmarks, together with a lightweight adaptation workflow, to support reproducible research on interactive world generation.
