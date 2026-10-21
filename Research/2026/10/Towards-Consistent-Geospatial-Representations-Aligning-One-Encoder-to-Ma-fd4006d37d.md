---
title: "Towards Consistent Geospatial Representations: Aligning One Encoder to Many Foundation Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.28313"
tags: ["GeoMixture", "地理基础模型", "表征对齐"]
---

# Towards Consistent Geospatial Representations: Aligning One Encoder to Many Foundation Models

提出Pangaea-Latents与GeoMixture，将单ViT对齐多个地理空间基础模型表征。

[阅读原文](https://arxiv.org/abs/2610.28313)

## 内容

arXiv:2610.28313v1 Announce Type: new
Abstract: Geospatial foundation models (GFMs) differ widely in pretraining objective, modality and resolution, and none leads across benchmarks. We ask whether their representations are complementary, and whether a single encoder can inherit that complementarity. We introduce Pangaea-Latents, an extension of the Pangaea benchmark providing frozen embeddings of $5$ GFMs over its $11$ datasets, along with reproduced baselines, and find GFM embeddings to be neither redundant nor disjoint. We then propose GeoMixture, a preliminary framework to align a ViT to several GFMs per dataset through a multi-representation alignment (mREPA) objective. Our encoder ties the best GFM in average rank across nine Pangaea datasets, trading peak performance for cross-task consistency.
