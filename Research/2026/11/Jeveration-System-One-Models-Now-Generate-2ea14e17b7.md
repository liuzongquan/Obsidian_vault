---
title: "Jeveration: System One Models Now Generate"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.24738"
tags: ["Jeveration", "单步图像生成", "System One"]
---

# Jeveration: System One Models Now Generate

提出Jeveration，在冻结VLM上用共享随机状态协调并行预测，单次前向78ms生成512x512图像，并统一文生图/图生图/稠密预测。

[阅读原文](https://arxiv.org/abs/2611.24738)

## 内容

arXiv:2611.24738v2 Announce Type: replace
Abstract: System One models such as Jev return decisions through fast, parallel prediction. In this paper, we introduce Jeveration, showing that the same decision paradigm can also generate high-quality images in a single forward pass. Jeveration builds on a frozen vision-language model, repurposing its visual-semantic knowledge for holistic image generation. The key challenge is to maintain global consistency. A single prompt admits many valid images, yet parallel predictions must converge on a coherent whole. We therefore condition all positions on a shared random state to coordinate parallel predictions, so that each draw yields a different but coherent image. Since the model tends to ignore this state under direct image supervision, we first learn a distribution over discrete image codes to guide single-pass generation. Beyond text-to-image generation, we further unify image-to-image generation and dense prediction within the same architecture, so that one checkpoint supports all three tasks, each in one forward pass. Experiments show that Jeveration generates a 512x512 image in 78 ms, up to 122x faster than existing unified models, while maintaining competitive image quality and dense prediction performance.
