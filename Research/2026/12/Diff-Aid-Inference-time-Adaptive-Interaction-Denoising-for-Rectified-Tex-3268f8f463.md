---
title: "Diff-Aid: Inference-time Adaptive Interaction Denoising for Rectified Text-to-Image Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.13585"
tags: ["Diff-Aid", "文本图像交互", "推理时调制"]
---

# Diff-Aid: Inference-time Adaptive Interaction Denoising for Rectified Text-to-Image Generation

提出推理时轻量方法Diff-Aid按token、模块与时步自适应调整图文交互强度，可插拔用于SD 3.5与FLUX，提升提示遵循度并提供可解释调制模式。

[阅读原文](https://arxiv.org/abs/2602.13585)

## 内容

arXiv:2602.13585v4 Announce Type: replace
Abstract: Recent text-to-image (T2I) diffusion models have achieved remarkable advancement, yet faithfully following complex textual descriptions remains challenging due to insufficient interactions between textual and visual features. Prior approaches enhance such interactions via architectural design or handcrafted textual condition weighting, but lack flexibility and overlook the dynamic interactions across different blocks and denoising stages. To provide a more flexible and efficient solution to this problem, we propose Diff-Aid, a lightweight inference-time method that adaptively adjusts per-token text and image interactions across transformer blocks and denoising timesteps. Beyond improving generation quality, Diff-Aid yields interpretable modulation patterns that reveal how different blocks, timesteps, and textual tokens contribute to semantic alignment during denoising. As a plug-and-play module, Diff-Aid can be seamlessly integrated into downstream applications for further improvement, including style LoRAs, controllable generation, and zero-shot editing. Experiments on strong baselines (SD 3.5 and FLUX) demonstrate consistent improvements in prompt adherence, visual quality, and human preference across various metrics. Our code and models will be released.
