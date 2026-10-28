---
title: "Training-Free Inference Acceleration for Video Large Language Models: Methods, Trade-offs, and Evaluation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.36327"
tags: ["视频LLM", "免训练加速", "推理优化"]
---

# Training-Free Inference Acceleration for Video Large Language Models: Methods, Trade-offs, and Evaluation

综述视频大模型免训练推理加速方法，按推理阶段分析精度-延迟权衡。

[阅读原文](https://arxiv.org/abs/2610.36327)

## 内容

arXiv:2610.36327v1 Announce Type: new
Abstract: Video Large Language Models (VLMs) have demonstrated strong capabilities in video understanding and reasoning, but processing long visual sequences incurs substantial computational, latency, and memory overhead. This survey examines training-free inference acceleration, focusing on reducing inference costs while preserving task-relevant spatiotemporal evidence. We organize existing methods by their intervention stages in the inference pipeline, covering input, visual encoding, projector, prefill, and decoding. Post-training quantization (PTQ) is discussed separately as a cross-stage extension with varying calibration requirements. We analyze how intervention position affects evidence preservation and computational savings, and why local efficiency improvements may not translate into end-to-end acceleration. We complement this analysis with quantitative evidence from prior studies and our own experiments under a shared evaluation setting to assess accuracy-latency trade-offs.
