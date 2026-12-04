---
title: "BLIP-3D: Fully Open Recipe and Data for Unified Text-to-3D and Image-to-3D Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04855"
tags: ["BLIP-3D", "文生3D", "开放数据集"]
---

# BLIP-3D: Fully Open Recipe and Data for Unified Text-to-3D and Image-to-3D Generation

BLIP-3D统一文本/图像/多视图到3D生成，开源64.6万真实与48.2万合成资产，图生3D在60%对比中被偏好。

[阅读原文](https://arxiv.org/abs/2612.04855)

## 内容

arXiv:2612.04855v1 Announce Type: new
Abstract: Generating 3D assets from text, images, or multiple views requires reconciling semantic understanding with geometric precision. Yet existing 3D generators largely specialize in individual input modalities, and it remains unclear how to unify them without sacrificing generation quality. We introduce BLIP-3D, a unified model for text-to-3D, image-to-3D, and multi-view-to-3D generation. BLIP-3D conditions a shared native 3D generator on complementary vision-language and dense visual representations. To train it, we release two datasets: BLIP3D-Real, 646K real assets sampled from Sketchfab and Software Heritage that we filter, clean, and annotate with multi-granularity captions and per-part material descriptions, and BLIP3D-Synthetic, 482K new synthetic assets for concepts that real collections lack. Beyond unifying these tasks, we systematically investigate the representations, architectures, and data needed for unified 3D generation. Our analysis reveals that dense visual features are essential for geometric fidelity, while vision-language representations improve material generation and compositional understanding. Surprisingly, text and images largely share the same generative computations, but fusing the stages of 3D generation offers little benefit over a cascaded architecture. Across three tasks, BLIP-3D outperforms strong open baselines: in image-to-3D it improves geometry and all seven material metrics, and annotators prefer it in 60% of comparisons, against 22% for the next model; in text-to-3D it is closest to the reference objects, preferred in 67% of comparisons, and binds attributes to the right parts in 90% of compositional prompts, against 58% for TRELLIS-text; and with four unposed views it raises opposite-side similarity from .804 to .858. We release weights, data, benchmark, and code.
