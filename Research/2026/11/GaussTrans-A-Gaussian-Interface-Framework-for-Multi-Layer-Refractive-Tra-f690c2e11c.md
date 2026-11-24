---
title: "GaussTrans: A Gaussian Interface Framework for Multi-Layer Refractive Transport"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25950"
tags: ["GaussTrans", "透明介质", "高斯表面"]
---

# GaussTrans: A Gaussian Interface Framework for Multi-Layer Refractive Transport

提出GaussTrans框架，用高斯表面与场混合建模多层透明界面光传输，提升重建精度。

[阅读原文](https://arxiv.org/abs/2611.25950)

## 内容

arXiv:2611.25950v2 Announce Type: replace
Abstract: We investigate surface modeling of multi-transparent interfaces to achieve accurate light transmission. The interplay of errors in geometric structure, light paths, and observation results during the reconstruction of transparent media with a high number of layers makes this a challenging problem. Some existing techniques address the reconstruction of transparent scenes by reducing the number of layers or simplifying light paths; however, this limits their direct applicability to high-order transparent scenes. We propose GaussTrans, a compact framework for light transport in high-order transparent scenes, consisting of three components: Gaussian-Field Hybrid Surfaces, Transport-Coupled Refinement, and Primitive-Guided Implicit Intersection. Gaussian-Field Hybrid Surfaces use a hybrid approach combining Gauss surfaces and fields to reconstruct different interfaces. Transport-Coupled Refinement reduces coupling errors by evaluating the entire light path. Primitive-Guided Implicit Intersection combines primitive support regions to reduce errors in the intersection of interfaces and rays. In experiments on datasets such as RefRef, GaussTrans achieves significantly higher accuracy with relatively low spatial storage requirements.
