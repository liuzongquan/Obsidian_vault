---
title: "From Signs to Sequences: Compositional Synthesis for Cuneiform Recognition Across Periods and Collections"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 75
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35319"
tags: ["楔形文字识别", "合成监督", "低资源"]
---

# From Signs to Sequences: Compositional Synthesis for Cuneiform Recognition Across Periods and Collections

提出用现有图符图像与机器可读文本合成行图像-符号序列对的组合式监督，用于楔形文字识别预训练。

[阅读原文](https://arxiv.org/abs/2611.35319)

## 内容

arXiv:2611.35319v1 Announce Type: cross
Abstract: Training data that pair cuneiform line images with sign sequences are scarce, even though isolated sign images and machine-readable texts are available separately. We introduce a compositional supervision method that combines these independently available resources. Given a normalized sign sequence from a text corpus, we sample corresponding real sign crops from a tablet-disjoint visual dictionary (augmented for rare signs) and compose them into a synthetic line image. These image-sequence pairs pre-train three recognition architectures (a CRNN, an SVTRv2-inspired CTC model, and PaddleOCR-VL) before adaptation on a limited number of annotated tablets. In the principal evaluation, sign locations come from ground-truth annotations. With a fixed sign inventory, adaptation on 100 Ur III tablets yields sign error rates (SER) of 18-25% on in-period data. Removing compositional pre-training increases error by 24-52 percentage points across architectures and evaluation domains. On natural line images cut from the tablet without stitching, compositional pre-training lowers the SVTRv2-inspired model's in-period SER from 89.2% to 52.8%. Controlled experiments further show that multi-sign sequence training provides substantially greater benefits than isolated-sign training, whereas preserving attested sign order and co-occurrence produces smaller, domain-dependent gains. Adaptation primarily improves recognition within the target period, while cross-period and cross-collection transfer remains difficult. A modular pipeline with predicted sign locations and reading order reaches 38.05% whole-side SER on reused in-period tablets, versus 68.92% for its strongest original geometric baseline; its compositionally pre-trained sequence verifier also lowers SER on source-disjoint tablets. These results show how existing Assyriological image and text collections can serve as sequence-level supervision.
