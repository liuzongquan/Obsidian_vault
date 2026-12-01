---
title: "SplatScout: Query-Driven Part-Level Referring Segmentation in Gaussian Scenes"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.37098"
tags: ["SplatScout", "部件级分割", "高斯场景"]
---

# SplatScout: Query-Driven Part-Level Referring Segmentation in Gaussian Scenes

提出查询驱动闭环方法SplatScout，让VLM主动选视角并指导高斯场景部件级指代分割，在PartRef-ScanNet++上mIoU达0.538。

[阅读原文](https://arxiv.org/abs/2610.37098)

## 内容

arXiv:2610.37098v2 Announce Type: replace
Abstract: Existing referring segmentation methods on Gaussian scenes primarily target whole objects, relying on segmenter-generated candidates from which a vision-language model (VLM) selects. In such a two-stage process, the candidates may omit fine-grained parts needed as targets or cues for identifying objects. We introduce SplatScout, a query-driven, closed-loop approach that places perception under VLM control. The model actively selects views, directs segmentation, and inspects rendered 3D results to refine its predictions. For part-level evaluation, we introduce PartRef-ScanNet++, comprising 261 manually verified queries across 12 ScanNet++ scenes with mesh-derived ground truth. On PartRef-ScanNet++, SplatScout achieves 0.538 mIoU, substantially outperforming existing methods. Ablations demonstrate the benefits of iterative refinement, while comparisons across VLM backbones show that SplatScout makes fuller use of stronger VLMs. SplatScout also achieves higher scores on four existing referring benchmarks. Code and the PartRef-ScanNet++ benchmark are available at https://github.com/kaust-violab/SplatScout.
