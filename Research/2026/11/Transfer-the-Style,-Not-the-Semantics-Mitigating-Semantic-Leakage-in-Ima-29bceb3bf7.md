---
title: "Transfer the Style, Not the Semantics: Mitigating Semantic Leakage in Image-Guided Stylization"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2511.06365"
tags: ["SuRe", "风格迁移", "语义泄漏"]
---

# Transfer the Style, Not the Semantics: Mitigating Semantic Leakage in Image-Guided Stylization

提出SuRe，通过打乱并渐进恢复自注意力键值对应，减少图像引导风格迁移的语义泄漏。

[阅读原文](https://arxiv.org/abs/2511.06365)

## 内容

arXiv:2511.06365v3 Announce Type: replace
Abstract: Image-guided zero-shot style transfer enables training-free stylization of arbitrary content images using a reference style. Despite recent progress, existing methods commonly rely on self-attention manipulation to inject style information, which may transfer semantic content from the style image, leading to semantic leakage. In this work, we revisit this phenomenon from the perspective of key--value coupling in the self-attention of diffusion models. Our analysis shows that the native correspondence between style keys and values plays an important role in transferring semantic information from the style image. Motivated by this observation, we propose SuRe, a timestep-aware key--value regulation framework that mitigates semantic leakage by disrupting the native key--value correspondence while progressively restoring it for faithful style transfer. Specifically, we present value shuffle to decouple style keys and values while preserving the empirical distribution of the values, together with a progressive recoupling mechanism that gradually recouples them throughout the stylization process. Experiments against 18 representative methods demonstrate that SuRe maintains competitive style similarity while consistently improving content similarity across SD1.5, SDXL, SD3, and FLUX.1-dev, with natural generalization to multi-style transfer. The code will be publicly available at https://xinr-tang.github.io/SuRe-homepage/.
