---
title: "CityPedia: Mask-Grounded Concept Acquisition for Urban Visual Analysis"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00548"
tags: ["CityPedia", "城市视觉", "稀疏自编码器"]
---

# CityPedia: Mask-Grounded Concept Acquisition for Urban Visual Analysis

提出CityPedia，用稀疏自编码器构建城市视频可复用视觉概念库。

[阅读原文](https://arxiv.org/abs/2612.00548)

## 内容

arXiv:2612.00548v1 Announce Type: cross
Abstract: Urban cameras (traffic surveillance or in-vehicle dashcams) generate vast amounts of footage, creating a need for reusable representations that support retrieval and localization of new concepts without repeatedly processing the archive. Current methods either run over the archive again for each new question, or use image-level embeddings for retrieval only. CityPedia encodes each frame once into a sparse, spatially resolved visual encyclopedia that supports later queries without rerunning the image encoder. A sparse autoencoder decomposes patch tokens from a frozen vision-language model (VLM) into recurring visual atoms learned without labels. Visual examples connect these atoms to the concepts analysts wish to name and study. Given a few masked exemplars, a sparse head learns a weighted combination of atoms for each concept, while an atom co-occurrence graph improves exemplar efficiency. On three public urban datasets, CityPedia supports concept grounding and outperforms zero-shot retrieval using the same VLM's pooled embeddings on single-class and composite queries. On large-scale real-world footage from New York City traffic cameras, CityPedia enables urban analyses corroborated by third-party records and expert assessment, demonstrating the utility of its reusable representation for exploring city-scale visual archives.
