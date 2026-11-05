---
title: "Bricker to BRACE: A Bracket Exposure RAW Dataset and Restoration Model for Flicker-Banding"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.29845"
tags: ["BRACE", "闪烁条纹", "RAW数据集"]
---

# Bricker to BRACE: A Bracket Exposure RAW Dataset and Restoration Model for Flicker-Banding

构建Bricker包围曝光RAW数据集并提出BRACE多帧复原模型，去除屏幕拍摄闪烁条纹。

[阅读原文](https://arxiv.org/abs/2606.29845)

## 内容

arXiv:2606.29845v3 Announce Type: replace
Abstract: Flicker-Banding (FB) arises from temporal aliasing between a camera's rolling shutter and a display's brightness modulation, degrading screen-captured image readability with color shifts and jagged patterns. Existing single-frame methods with simplified parametric stripe models cannot reliably distinguish these artifacts from genuine texture. To address this, we conduct a systematic analysis of complex FB morphologies and reveal their significant variation across exposure settings, motivating a multi-frame bracketed RAW restoration paradigm. We construct Bricker, a synthetic-real bracketed RAW dataset built via ray-tracing-based physical simulation and an automated multi-exposure capture tool. We further propose BRACE: Bracketed RAW Flicker-Banding Removal, a multi-frame restoration model that utilizes a frequency-aware banding prior and a multi-scale spatial cross-attention modulator (MSCAM) for cross-exposure spatial fusion. We also introduce the Stripe Frequency Consistency (SFC) metric to evaluate banding removal. Experiments demonstrate state-of-the-art performance on both synthetic and real benchmarks. Our dataset and code are available at: https://github.com/ZZH-qwq/BRACE
