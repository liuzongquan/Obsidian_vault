---
title: "LoRA Superposition across Pretrained Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.30691"
tags: ["LoRA叠加", "CLIP骨干", "跨模型适配"]
---

# LoRA Superposition across Pretrained Models

提出LoRA叠加：同任务在不同CLIP骨干上独立训练的LoRA可相加复用，56个骨干-任务对平均提升30.21点。

[阅读原文](https://arxiv.org/abs/2610.30691)

## 内容

arXiv:2610.30691v1 Announce Type: cross
Abstract: Low-rank adaptation (LoRA) is usually tied to the pretrained backbone on which it is learned. We ask whether LoRAs trained independently for the same task on different pretrained backbones can be summed and applied unchanged to all contributing backbones. We call this construction LoRA superposition. Across seven ViT-B/16 CLIP backbones and eight image-classification tasks, the exact sum improves all 56 backbone-task pairs and achieves a mean accuracy gain of 30.21 percentage points over the unadapted backbone. The exact sum achieves a mean accuracy only 0.28 percentage points below that of individually trained solo LoRAs. In contrast, a leave-one-model-out (LOMO) sum produces a mean gain of only 0.06 percentage points over the unadapted backbones. Backbone-specific solo LoRAs are nearly orthogonal in parameter space, while pairwise cross-backbone responses are strongly concentrated on the diagonal. These results support a component-wise non-interference hypothesis, under which the frozen backbone acts as an implicit selector of its own component without explicit routing or cross-model alignment.
