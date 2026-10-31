---
title: "SelfThinker: Self-Evolving Reasoning via Reliability-Verified Intrinsic Visual Thoughts"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 85
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.40115"
tags: ["SelfThinker", "视觉思维", "自演化"]
---

# SelfThinker: Self-Evolving Reasoning via Reliability-Verified Intrinsic Visual Thoughts

提出SelfThinker自演化框架，用自生成视觉思维监督统一多模态模型理解。

[阅读原文](https://arxiv.org/abs/2610.40115)

## 内容

arXiv:2610.40115v1 Announce Type: new
Abstract: Unified multimodal models can both generate and understand images within a single set of weights, offering an opportunity to use image synthesis as training supervision for visual comprehension. However, existing visual chain-of-thought methods rely on human-annotated helper images during training and require slow image generation at test time. We present SelfThinker, the first self-evolving framework that turns a unified model's self-generated visual thoughts into stronger understanding without human image annotations. Given a visual problem, SelfThinker samples candidate helper images from its generation pathway and uses its frozen understanding pathway to score each candidate via conditional pointwise mutual information. High-utility visual thoughts then refine the generator via flow matching and serve as privileged teacher context for on-policy self-distillation. At inference, SelfThinker reasons directly from the original image in text without generating intermediate images. Although trained only on small synthetic visual-search and navigation datasets, SelfThinker transfers broadly to natural-image and spatial benchmarks, raising the seven-benchmark average of ThinkMorph-7B from 52.7 to 64.0 (+11.3 points). Controlled image-perturbation probes further show that SelfThinker surpasses ThinkMorph-7B by up to 40.4 points and its pretrained BAGEL-7B backbone by up to 23.2 points across fine-grained and spatial perception tasks. Our code is available at https://github.com/zhangquanchen/SelfThinker.
