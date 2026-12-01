---
title: "Reduce Tokens, Refine Semantics: Training-Free Acceleration of Vision-Language Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.27700"
tags: ["RefineV", "视觉Token压缩", "VLM加速"]
---

# Reduce Tokens, Refine Semantics: Training-Free Acceleration of Vision-Language Models

提出免训练框架RefineV，将视觉Token压缩与语义校准结合，在LLaVA-NeXT-7B上剪掉94.4%视觉Token仍保留96.4%性能。

[阅读原文](https://arxiv.org/abs/2607.27700)

## 内容

arXiv:2607.27700v2 Announce Type: replace
Abstract: Long visual token sequences impose substantial inference costs on large vision-language models (VLMs), motivating methods that reduce visual tokens while preserving semantic fidelity. Existing methods primarily focus on pruning or compressing redundant tokens without sufficiently examining whether the resulting compact representations remain semantically consistent with the full visual input. Reducing an N-token sequence to K tokens can discard, dilute, or misassign critical visual cues, causing semantic drift that compromises visual understanding. We introduce RefineV, a training-free framework that couples token reduction with semantic refinement by calibrating compact visual representations before reasoning. RefineV comprises two complementary modules.Perturbation-Robust Calibration Anchoring selects compact anchors with stable model-side influence across multiple perturbation directions. Confidence-Gated Token Calibration then screens residual tokens according to attribution reliability and injects qualified signals into the anchors, refining their representations without increasing the token budget.Extensive evaluations across diverse VLM architectures and benchmarks show that RefineV outperforms state-of-the-art visual token reduction baselines in overall performance. On LLaVA-NeXT-7B, RefineV retains 96.4% of full-token performance while pruning 94.4% of visual tokens. Across the evaluated settings, it achieves up to a 2.30 times end-to-end inference speedup over unpruned models.
