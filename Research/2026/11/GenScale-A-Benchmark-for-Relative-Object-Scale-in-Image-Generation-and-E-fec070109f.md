---
title: "GenScale: A Benchmark for Relative Object Scale in Image Generation and Editing"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.00525"
tags: ["GenScale", "相对尺度", "图像生成基准"]
---

# GenScale: A Benchmark for Relative Object Scale in Image Generation and Editing

发布GenScale基准评测生成与编辑中的物体相对尺度，并提出模型无关的后处理校正代理Rescale。

[阅读原文](https://arxiv.org/abs/2609.00525)

## 内容

arXiv:2609.00525v2 Announce Type: replace
Abstract: Modern image generation and editing systems can produce photorealistic, prompt-aligned images, but still often render familiar objects at implausible relative sizes. To measure this failure mode, we introduce GenScale, a benchmark and evaluation protocol for real-world relative object scale in image generation and editing. GenScale contains 900 image-level entries and 1,643 pairwise anchor-target scale relations across common-object generation, human-product generation with metric dimensions, and scale correction from failed generations. We further design a human-calibrated ordinal judge for scalable pairwise scale evaluation. Last but not least, we introduce Rescale, a model-agnostic post-processing agent for localized scale correction without modifying the source generator. Experiments reveal that state-of-the-art image generators and editors do not reliably render plausible relative scale, while Rescale consistently improves scale plausibility across generated and edited images. Together, GenScale establishes relative object scale as a distinct, measurable, and actionable capability for image generation systems.
