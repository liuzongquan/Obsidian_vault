---
title: "ResVision: Spectrum-Matched Resizing and Context-Preserving Inspection for VLMs"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.26318"
tags: ["ResVision", "VLM", "频谱匹配缩放"]
---

# ResVision: Spectrum-Matched Resizing and Context-Preserving Inspection for VLMs

论文提出免训练的光谱匹配缩放与上下文保留检查，在 29 个多模态基准上较 VISTA 基线提升 1.5-4.83 分。

[阅读原文](https://arxiv.org/abs/2611.26318)

## 内容

arXiv:2611.26318v3 Announce Type: replace
Abstract: Even on information-complete tasks, where the input image contains all the evidence needed to answer, a vision-language model can benefit from seeing the same pixels at a different scale. Bicubic upscaling of the whole image narrows the accuracy gap between single-pass inference and multi-turn crop-and-zoom, suggesting that the way pixels are mapped to tokens affects which details the model can use. We trace this dependence at three levels. (1) Within a token. The vision encoder attenuates high spatial frequencies, making fine patterns with opposite phases harder to distinguish. (2) Across neighboring tokens. Grid boundaries split patterns, and objects become harder to count separately when they share token positions. (3) Across turns. Re-encoding a zoomed crop in isolation resets its positional origin and changes its token scale, making it harder to relate the crop to the full scene. These findings motivate two training-free components. Spectrum-Matched Resizing (SMR) uses the image's spatial spectrum to bring fine detail into the encoder's passband. Context-Preserving Inspection (CPI) returns each enlarged crop together with the full working image in the same turn. ResVision (SMR+CPI) combines the two for agentic inference. Across 29 MM400 benchmarks (11,221 items), SMR raises Macro-29 by 0.73-2.66 percentage points over native-resolution Direct inference. On the same metric, ResVision scores 1.50-4.83 points above the existing VISTA baseline, reaching 79.20% on Kimi-K3, 77.84% on Qwen3.8-Flash-Next, 75.45% on GLM-5.3-Flash, and 74.93% on DeepSeek-V4.1-Flash.
