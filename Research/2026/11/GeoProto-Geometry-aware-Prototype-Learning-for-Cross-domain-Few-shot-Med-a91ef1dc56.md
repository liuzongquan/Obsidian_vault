---
title: "GeoProto: Geometry-aware Prototype Learning for Cross-domain Few-shot Medical Image Segmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.10885"
tags: ["GeoProto", "医学图像分割", "几何先验"]
---

# GeoProto: Geometry-aware Prototype Learning for Cross-domain Few-shot Medical Image Segmentation

提出几何感知原型增强GeoProto，用器官内部几何序位区分相似外观区域，实现跨域少样本分割。

[阅读原文](https://arxiv.org/abs/2605.10885)

## 内容

arXiv:2605.10885v2 Announce Type: replace
Abstract: Cross-domain few-shot medical image segmentation (CD-FSMIS) requires a model to generalise simultaneously to novel anatomical categories and unseen imaging domains from only a handful of annotated examples. Rather than suppressing domain-specific signals as most existing approaches do, we present a new perspective that exploits human anatomical structure as a stable reference for reliable matching under domain shift: despite drastic appearance changes across domains, the interior geometry of each organ, from boundary to centroid, remains consistent across individuals. In our proposed GeoProto, the core component, Geometry-Aware Prototype Enrichment (GAPE), augments each local appearance prototype with a learned geometric offset encoding its ordinal position within the organ's interior, so that regions with similar appearance but distinct anatomical strata become separable. These strata are predicted by an auxiliary Ordinal Shape Branch (OSB) trained under an ordinally consistent objective that enforces smooth, monotonic variation across adjacent interior strata, requiring no annotation beyond standard binary masks. Extensive experiments across seven datasets spanning three evaluation settings demonstrate that GeoProto achieves state-of-the-art performance.
