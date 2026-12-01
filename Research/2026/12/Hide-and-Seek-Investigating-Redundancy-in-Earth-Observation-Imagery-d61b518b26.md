---
title: "Hide and Seek: Investigating Redundancy in Earth Observation Imagery"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.13524"
tags: ["遥感影像", "空间冗余", "推理效率"]
---

# Hide and Seek: Investigating Redundancy in Earth Observation Imagery

研究对地观测影像的空间冗余，用丢块可在约4倍更少算力下保持98.5%性能。

[阅读原文](https://arxiv.org/abs/2603.13524)

## 内容

arXiv:2603.13524v2 Announce Type: replace-cross
Abstract: The growing availability of Earth Observation (EO) data and recent advances in Computer Vision have driven rapid progress in machine learning for EO, producing domain-specific models at ever-increasing scales. Yet this progress risks overlooking fundamental properties of EO data that distinguish it from other domains. We argue that EO data exhibit a multidimensional redundancy (spectral, temporal, spatial, and semantic) which has a more pronounced impact on the domain and its applications than what current literature reflects. Following this hypothesis, we conduct a systematic, domain-specific investigation focusing on spatial redundancy and examine its existence, consistency, and practical implications across four semantic factors of EO variability. Using patch dropping to exploit it, we find that spatial redundancy is both substantial and pervasive: exploiting it yields comparable performance ($\approx98.5\%$ of baseline) at a fraction of the computational cost ($\approx4\times$ fewer GFLOPs), at both training and inference. Crucially, these gains are consistent across tasks, geospatial locations, sensors, ground sampling distances, and architectural designs; suggesting that spatial redundancy is a structural property of EO data rather than an artifact of specific experimental choices. These results lay the groundwork for more efficient, scalable, and accessible large-scale EO models. Code and implementation details are available at: https://github.com/Orion-AI-Lab/RedundancyInvestigationEO.
