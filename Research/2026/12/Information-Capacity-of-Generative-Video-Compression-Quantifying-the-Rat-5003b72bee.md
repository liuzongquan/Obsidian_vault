---
title: "Information Capacity of Generative Video Compression: Quantifying the Rate-Compute Exchange at Identical Quality"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.27493"
tags: ["生成式视频压缩", "信息容量", "率-算力权衡"]
---

# Information Capacity of Generative Video Compression: Quantifying the Rate-Compute Exchange at Identical Quality

定义生成式视频压缩的信息容量指标，量化同等画质下算力对码率的替代关系。

[阅读原文](https://arxiv.org/abs/2609.27493)

## 内容

arXiv:2609.27493v2 Announce Type: replace
Abstract: Under the AI Flow framework, communication networks distribute intelligence across devices, edge servers, and cloud clusters, and computation at the receiver becomes a resource that can substitute for transmitted bits. Generative video compression (GVC) embodies this exchange by sending compact tokens with ultra-low bitrate and letting a generative decoder synthesize the video. To quantify such exchange, we define information capacity (IC) as the negative logarithmic slope along an iso-quality contour, namely the fraction of rate saved per fractional increase in compute at identical quality. IC is dimensionless and unit-invariant, thus enabling an architecture-agnostic comparison. It forms a field over the operating plane, locating where additional denoising steps are worth their cost. For two GVC decoders with adjustable test-time compute, a rate-compute power law fits DISTS with mean error below 3%, which is used for analytical IC derivations. IC varies across five datasets and two decoders, and the median local IC ratio of a 14B decoder versus a 1.3B decoder is 9.3 at the systems' respective grid centers.
