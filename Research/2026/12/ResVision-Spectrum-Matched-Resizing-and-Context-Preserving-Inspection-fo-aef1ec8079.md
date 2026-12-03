---
title: "ResVision: Spectrum-Matched Resizing and Context-Preserving Inspection for Visual Reasoning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.26318"
tags: ["ResVision", "频谱匹配缩放", "视觉推理"]
---

# ResVision: Spectrum-Matched Resizing and Context-Preserving Inspection for Visual Reasoning

分析视觉token细节保留三个瓶颈，提出免训练的光谱匹配缩放与上下文保留检查，在MM400基准上提升Macro-29指标。

[阅读原文](https://arxiv.org/abs/2611.26318)

## 内容

arXiv:2611.26318v2 Announce Type: replace
Abstract: Tool-assisted inspection can improve visual reasoning even on information-complete tasks, where the original image already contains all the evidence needed to answer. In controlled comparisons on these tasks, bicubic upscaling of the whole image narrows the accuracy gap between single-pass inference and multi-turn crop-and-zoom. Both operations resample existing pixels, so we probe how visual tokens retain detail and how the language model retrieves it. We identify three bottlenecks. (1) Within a token. The vision encoder acts as a low-pass filter with an empirical cutoff of 0.77 cycles per token. Final tokens become less sensitive to phase reversals in fine patterns. (2) Across neighboring tokens. Grid boundaries split patterns, and 2D RoPE addressing saturates during counting when objects outnumber available tokens ($K > M$). (3) Across turns. Re-encoding a zoomed crop in isolation resets its positional origin and changes its token scale, making it harder to relate the crop to the full scene. These findings motivate two training-free components. Spectrum-Matched Resizing (SMR) uses the image's spatial spectrum to bring fine detail into the encoder's passband. Context-Preserving Inspection (CPI) returns each enlarged crop together with the full working image in the same turn. ResVision (SMR+CPI) combines the two for agentic inference. Across 29 MM400 benchmarks (11,221 items), SMR raises Macro-29 by 0.73-2.66 percentage points over native-resolution Direct inference. On the same metric, ResVision scores 1.50-4.83 points above the existing VISTA baseline, reaching 79.20% on Kimi-K3, 77.84% on Qwen3.8-Flash-Next, 75.45% on GLM-5.3-Flash, and 74.93% on DeepSeek-V4.1-Flash.
