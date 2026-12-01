---
title: "VPRef: A Cross-Domain Benchmark for Referring Remote Sensing Image Segmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.16486"
tags: ["VPRef", "遥感分割", "跨域基准"]
---

# VPRef: A Cross-Domain Benchmark for Referring Remote Sensing Image Segmentation

构建首个跨域指代遥感图像分割基准VPRef，含39789个三元组，并给出基于SAM3和LoRA的参数高效适配基线。

[阅读原文](https://arxiv.org/abs/2609.16486)

## 内容

arXiv:2609.16486v2 Announce Type: replace
Abstract: Rapid advancements in vision-language models have propelled Referring Remote Sensing Image Segmentation (RRSIS) to the forefront of Earth observation. However, practical deployments suffer severe performance degradation under a coupled dual-drift paradigm: visual domain drift from cross-spatial-resolution mismatches and spectral variations, alongside textual drift from unconstrained, variable user-input granularities. To mitigate these bottlenecks, this paper establishes the first cross-domain RRSIS benchmark, designated as the Vaihingen-Potsdam Referring (VPRef) dataset, comprising 39 789 languageimage-annotation triplets organized into a three-tier linguistic hierarchy. Building upon this benchmark, we develop a tailored parameter-efficient domain adaptation baseline anchored on the Segment Anything Model 3 (SAM3) via Low-Rank Adaptation (LoRA). Our framework counteracts visual distribution discrepancies through pseudo-label-driven self-training and addresses textual drift via random multi-granularity text prompt mixing. Crucially, the distribution of empirical metrics across ablative variants suggests that the two adaptation strategies affect metrics differently: cross-modal semantic robustification drives fine-grained semantic invariance, while pseudo-label propagation governs macro-scale spatial grid alignment. Extensive benchmarks demonstrate that the proposed framework achieves competitive cross-domain segmentation boundaries while modifying merely 1.09% of the foundational parameter footprint, establishing a robust baseline for future multi-modal remote sensing domain adaptation research. The dataset and code will be available at https://github.com/quanweiliu/VPRef.
