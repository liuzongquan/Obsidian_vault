---
title: "ATLAS: Learning to Adapt LVLM Attention for Reasoning Video Segmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.24783"
tags: ["ATLAS", "LVLM注意力", "推理视频分割"]
---

# ATLAS: Learning to Adapt LVLM Attention for Reasoning Video Segmentation

提出ATLAS，将LVLM多层多头多模态注意力经轻量U-Net融合为定位热图，结合SAM2实现推理视频分割。

[阅读原文](https://arxiv.org/abs/2610.24783)

## 内容

arXiv:2610.24783v1 Announce Type: new
Abstract: Reasoning Video Object Segmentation (RVOS) aims to localize and segment objects referred to by natural-language expressions throughout a video. Although large vision-language models (LVLMs) implicitly encode localization cues in their attention maps, these attentions are often noisy, diffuse, and scattered across layers, heads, and modalities, limiting their direct use for segmentation. Existing methods typically rely on handcrafted attention-selection heuristics or computationally expensive attention refinement. We propose ATLAS, an attention adaptation framework that learns to transform raw LVLM attentions into object-centric localization cues. ATLAS treats attentions from all layers, heads, and modalities as structured features, combining high-resolution frame-level attentions that capture spatial information with low-resolution video-level attentions that encode temporal context. A lightweight U-Net equipped with temporal attention and FiLM-based modulation fuses these complementary representations to generate coarse segmentation heatmaps, which are propagated across the video using SAM2. Extensive experiments on challenging referring and reasoning video segmentation benchmarks show that ATLAS outperforms existing frozen-backbone methods. Code and models are available at \url{https://hamidreza-136.github.io/atlas/}.
