---
title: "Towards progressive whole-slide image analysis with multi-scale pyramidal network, a pathologist inspired approach"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.01951"
tags: ["MSPN", "全切片图像", "多实例学习"]
---

# Towards progressive whole-slide image analysis with multi-scale pyramidal network, a pathologist inspired approach

提出模拟病理医生多尺度阅片的多尺度金字塔网络MSPN，仅单张高倍输入即可稳定提升MIL表现。

[阅读原文](https://arxiv.org/abs/2602.01951)

## 内容

arXiv:2602.01951v3 Announce Type: replace
Abstract: Pathologists make a low power assessment followed by limited but targeted higher power evaluation of regions of interest as the standard approach in gold-standard clinical histopathological reporting. Multiple-instance Learning (MIL) is commonly used for slide-level predictions in computational pathology and approaches using multi-scale features have been developed. However, existing multi-scale MIL methods typically rely on inflexible multi-magnification inputs and computationally expensive architectures. We therefore conceptualise a more efficient MIL method that is explicitly designed to mimic the efficient gold-standard human pathologist approach to multi-scale assessment. In this paper, we propose the Multi-scale Pyramidal Network (MSPN), a generalisable module for attention-based MIL. MSPN introduces progressive multi-scale whole-slide image analysis using only a single high-magnification input. It consists of (1) grid-based remapping that aggregates high-magnification features to derive spatially-aware coarse feature maps, and (2) the Coarse Guidance Network (CGN) that learns coarse contexts. We take MSPN as a generalisable module to 4 attention-based frameworks and benchmark on 11 clinically relevant tasks across 10 publicly available datasets with 2 foundation models. Our results demonstrate that by modelling the human pathologist paradigm in slide evaluation, MSPN consistently improves MIL across the compared configurations and is competitive on performance against 8 state-of-the-art multi-scale models while remaining lightweight and accessible in a manner that may increase implementability into under-resourced clinical systems.
