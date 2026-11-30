---
title: "Prompt-Guided Primitive Alignment for Compositional Temporal Grounding"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37220"
tags: ["PPA", "时序定位", "基元对齐"]
---

# Prompt-Guided Primitive Alignment for Compositional Temporal Grounding

提出PPA提示引导基元对齐框架，通过双向掩码建模和高斯加权提升组合时序定位。

[阅读原文](https://arxiv.org/abs/2611.37220)

## 内容

arXiv:2611.37220v1 Announce Type: new
Abstract: Compositional Temporal Grounding (CTG) aims to localize specific moments in untrimmed videos based on sentence queries containing novel compositions of known concepts, posing a significant challenge for robust vision-and-language understanding. Existing methods often exhibit coarse alignment between textual primitives and target moments and lack rich cross-modal interactions between video and language features. To overcome these limitations, we propose a Prompt-guided Primitive Alignment (PPA) framework for CTG. PPA incorporates a Bidirectional Masked Feature Modeling (BMFM) strategy that enhances cross-modal interactions by jointly reconstructing masked video tokens from textual cues and masked word tokens from visual cues via a co-attention mechanism. Furthermore, a Primitive Prompt Feature Modulation (PPFM) module is introduced to explicitly align textual primitives with target video regions through learnable Gaussian weighting, thereby improving primitive-to-moment correspondence and compositional generalization. Extensive experiments on Charades-CG and ActivityNet-CG benchmarks demonstrate that PPA achieves state-of-the-art performance with strong generalization capability to novel compositions and unseen words.
