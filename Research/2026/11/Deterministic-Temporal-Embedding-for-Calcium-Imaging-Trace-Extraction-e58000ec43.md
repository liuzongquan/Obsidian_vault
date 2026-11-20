---
title: "Deterministic Temporal Embedding for Calcium Imaging Trace Extraction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 66
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.26522"
tags: ["钙成像", "时序嵌入", "粒子-网格"]
---

# Deterministic Temporal Embedding for Calcium Imaging Trace Extraction

提出确定性时序嵌入框架，从钙成像序列中提取荧光迹线，无需显式细胞形状先验。

[阅读原文](https://arxiv.org/abs/2611.26522)

## 内容

arXiv:2611.26522v1 Announce Type: new
Abstract: Reliable extraction of calcium-dependent fluorescence traces in calcium imaging sequences requires identifying pixels whose fluorescence intensity reflects the same underlying cellular activity. We present a deterministic temporal embedding framework that maps pixel-wise fluorescence traces to a low-dimensional representation in which temporally coherent sources form spatially coherent regions. Starting from a fuzzy-neighborhood graph and spectral initialization, we optimize a class-balanced cross-entropy objective using exact sparse attraction and a deterministic particle-mesh decomposition of the dense repulsive interaction with sparse edge compensation, avoiding stochastic negative sampling. The resulting latent representation is spatially decoded into reliable source supports for trace extraction without imposing an explicit cellular shape prior. Experiments on synthetic and in vivo two-photon calcium imaging data demonstrate robust recovery of irregular and spatially touching sources together with efficient deterministic embedding optimization.
