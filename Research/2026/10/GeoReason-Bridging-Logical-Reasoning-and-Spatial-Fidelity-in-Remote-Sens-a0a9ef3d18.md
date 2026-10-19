---
title: "GeoReason: Bridging Logical Reasoning and Spatial Fidelity in Remote Sensing Segmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-10-19T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.23416"
tags: ["GeoReason", "遥感分割", "定位链式推理"]
---

# GeoReason: Bridging Logical Reasoning and Spatial Fidelity in Remote Sensing Segmentation

提出GeoReason，用预置先验将分割token前置为空间锚点，并用位置感知CoT与PTA损失保持空间保真。

[阅读原文](https://arxiv.org/abs/2610.23416)

## 内容

arXiv:2610.23416v1 Announce Type: new
Abstract: Multimodal Large Language Models (MLLMs) have significantly advanced instruction-driven perception through the "Embedding-as-Mask" paradigm. However, extending this capability to Remote Sensing (RS) reasoning segmentation remains exceptionally challenging under cluttered geographical contexts and extreme scale variations, often leading to Spatial Fidelity Degradation and Target Misidentification. We identify a critical yet underexplored bottleneck: the sequential alienation of the segmentation token [SEG] from its initial visual grounding within the autoregressive generation paradigm. Produced only at the end of long reasoning chains, [SEG] relies on visual evidence that has been progressively diluted by linguistic abstraction and autoregressive noise. This information decay is particularly catastrophic for RS targets with minuscule pixel footprints, where even marginal fidelity loss leads to localization failure. To address these bottlenecks, we propose GeoReason, a novel framework designed to fortify logical deduction and preserve spatial integrity. First, we introduce an Anticipatory Prior mechanism that injects the [SEG] token directly into the initial user query, shifting it from a terminal output to a primary condition. This paradigm shift transforms the token into a persistent spatial anchor, preventing information decay during long-form linguistic inference. Second, we enhance visual reasoning via a Location-aware Chain-of-Thought (CoT) that enforces coarse-to-fine localization using bounding boxes, coupled with a Latent Patch-to-Token Alignment (PTA) Loss that explicitly aligns the latent segmentation token with physical RS textures. Extensive experiments demonstrate that GeoReason consistently outperforms state-of-the-art methods on the Earthreason and RRSIS-D benchmarks. Code is available at https://github.com/Fanc0126/GeoReason.
