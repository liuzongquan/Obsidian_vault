---
title: "Pathway-Structured Privileged Distillation for Deployable Computational Pathology"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.02877"
tags: ["MoPE", " privileged蒸馏", "计算病理"]
---

# Pathway-Structured Privileged Distillation for Deployable Computational Pathology

提出通路专家混合MoPE，把转录组监督蒸馏到病理专家，实现仅用全切片图像的推理，在多个公开基准与两组乳腺癌队列上提升表现。

[阅读原文](https://arxiv.org/abs/2606.02877)

## 内容

arXiv:2606.02877v3 Announce Type: replace
Abstract: Integrating transcriptomics and histopathology can improve cancer risk modelling, yet practical use is constrained by the limited availability of RNA profiling in routine settings. Here we introduce Mixture of Pathway Experts (MoPE), a knowledge-distillation framework that reframes multimodal learning as privileged distillation for histology-only inference. MoPE is motivated by the partial observability between RNA profiles and whole-slide images: histology can capture morphology-linked consequences of certain molecular programmes, but cannot be expected to reconstruct the full transcriptomic state. MoPE encodes RNA-derived pathways and transfers the molecular supervision to pathway-indexed pathology experts through memory-usage alignment. Across diverse public benchmarks and two independent breast cancer cohorts, MoPE consistently improved WSI-only inference performance relative to baseline methods. Pathway-usage analyses and human-audited visual inspection provide bounded inspection of model behaviour and candidate morphology-linked readouts. These results support pathway-structured privileged distillation as a promising route to using molecular information during training while preserving RNA-free inference.
