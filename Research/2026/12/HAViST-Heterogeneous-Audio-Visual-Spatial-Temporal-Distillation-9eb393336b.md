---
title: "HAViST: Heterogeneous Audio-Visual Spatial-Temporal Distillation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02732"
tags: ["HAViST", "音视频蒸馏", "MLLM先验"]
---

# HAViST: Heterogeneous Audio-Visual Spatial-Temporal Distillation

论文提出异构音视频时空蒸馏HAViST，把冻结MLLM的时空与语义知识蒸馏到轻量适配器，仅3.5%可训练参数即在AVE达83.0%。

[阅读原文](https://arxiv.org/abs/2612.02732)

## 内容

arXiv:2612.02732v1 Announce Type: new
Abstract: Efficient audio-visual perception is essential for real-time multimodal understanding in resource-constrained applications. To this end, audio-visual adaptation offers a lightweight solution, yet they typically learn cross-modal interactions separately for each task. Meanwhile, multimodal large language models (MLLMs) offer rich priors but are costly to deploy. We propose Heterogeneous Audio-Visual Spatial-Temporal distillation (HAViST), which distills a frozen MLLM's spatial-temporal and semantic knowledge into lightweight adapters and LoRA on frozen unimodal encoders. Direct distillation is difficult because teacher and student tokens differ in context and granularity. We place one bottleneck adapter per encoder stage to model cross-modal spatial interactions and temporal dependencies. Learnable resamplers reconcile token granularity, while spatial, temporal, and fusion losses align token features, inter-segment relations, and joint clip representations. After distillation, the same pretrained student is adapted with task-specific heads, without the teacher or resamplers. HAViST achieves 83.0% accuracy on AVE with 3.5% trainable parameters. The same distilled initialization transfers to segmentation and question answering, suggesting that MLLM priors can be reused across tasks with different spatial and semantic demands.
