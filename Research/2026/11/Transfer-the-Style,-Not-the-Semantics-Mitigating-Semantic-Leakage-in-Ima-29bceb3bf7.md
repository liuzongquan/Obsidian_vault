---
title: "Transfer the Style, Not the Semantics: Mitigating Semantic Leakage in Image-Guided Stylization"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2511.06365"
tags: ["SuRe", "语义泄漏", "风格迁移"]
---

# Transfer the Style, Not the Semantics: Mitigating Semantic Leakage in Image-Guided Stylization

提出SuRe，通过时间步感知的键值调控缓解图像引导风格迁移中的语义泄漏。

[阅读原文](https://arxiv.org/abs/2511.06365)

## 内容

arXiv:2511.06365v2 Announce Type: replace
Abstract: Image-guided zero-shot style transfer enables training-free stylization of arbitrary content images using a reference style. Despite recent progress, existing methods commonly rely on self-attention manipulation to inject style information, which may transfer semantic content from the style image, leading to semantic leakage. In this work, we revisit this phenomenon from the perspective of key--value coupling in the self-attention of diffusion models. Our analysis shows that the native correspondence between style keys and values plays an important role in transferring semantic information from the style image. Motivated by this observation, we propose SuRe, a timestep-aware key--value regulation framework that mitigates semantic leakage by disrupting the native key--value correspondence while progressively restoring it for faithful style transfer. Specifically, we present value shuffle to decouple style keys and values while preserving the empirical distribution of the values, together with a progressive recoupling mechanism that gradually recouples them throughout the stylization process. Experiments against 18 representative methods demonstrate that SuRe maintains competitive style similarity while consistently improving content similarity across SD1.5, SDXL, SD3, and FLUX.1-dev, with natural generalization to multi-style transfer. The code will be publicly available at https://github.com/XinR-Tang/SuRe.
