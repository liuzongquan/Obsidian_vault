---
title: "Explicit Regional Representations For Video Quality Assessment"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.36978"
tags: ["视频质量评估", "区域表示", "QRH"]
---

# Explicit Regional Representations For Video Quality Assessment

提出质量相关热图QRH作为显式区域表示，用于视频质量评估分片采样与微调，提升多数指标。

[阅读原文](https://arxiv.org/abs/2610.36978)

## 内容

arXiv:2610.36978v1 Announce Type: new
Abstract: End-to-end video quality assessment (VQA) methods leave the regional evidence underlying their predictions largely implicit. We introduce an explicit pixel-level regional representation for VQA, instantiated as a Quality-Relevance Heatmap (QRH) that combines localized degradation evidence with perceptual priors under vision-language model guidance, without requiring pixel-level annotations. We apply QRH to existing VQA models through two deterministic fragment-sampling strategies: distribution-preserving sampling approximates the original sampler's QRH-score distribution without retraining, while quality-aware sampling prioritizes regions with high QRH scores and is paired with fine-tuning. Experiments with DOVER on multiple benchmarks show that the former closely approximates predictions averaged over random samples, while the latter improves most evaluated metrics across popular VQA benchmarks. These results support explicit regional representations as a useful interface for downstream VQA.
