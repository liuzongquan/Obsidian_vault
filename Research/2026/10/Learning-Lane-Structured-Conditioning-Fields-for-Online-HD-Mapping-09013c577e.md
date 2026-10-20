---
title: "Learning Lane-Structured Conditioning Fields for Online HD Mapping"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.25284"
tags: ["Lane Field", "在线HD地图", "BEV调制"]
---

# Learning Lane-Structured Conditioning Fields for Online HD Mapping

提出稠密BEV车道场表示Lane Field，通过特征调制与形变注意力引导提升在线高精地图车道段感知。

[阅读原文](https://arxiv.org/abs/2610.25284)

## 内容

arXiv:2610.25284v1 Announce Type: new
Abstract: High-definition maps provide critical structural information for downstream autonomous driving tasks. Recent methods increasingly rely on external priors to improve prediction accuracy and robustness. Yet, existing prior representations expose a trade-off: dense rasters are easy to integrate but ignore certain map geometric properties, while sparse vectors preserve geometric structure but require dedicated encoders and are difficult to plug into existing architectures. Moreover, external priors can be inaccurate, costly to acquire, or difficult to maintain, motivating a structural representation that can provide geometric guidance while remaining learnable and broadly applicable. We address this limitation with the Lane Field, a dense BEV-aligned geometric representation that encodes local lane structure at each spatial location and can be either predicted from onboard observations or constructed from external map priors. Building on this representation, we introduce a plug-and-play framework that enhances online HD mapping through two complementary mechanisms: BEV feature modulation, which injects lane-structured cues into latent BEV features, and deformable attention guidance, which steers query sampling toward the underlying lane geometry. We primarily evaluate our method on OpenLane-V2, showing that conditioning BEV features and guiding deformable attention with local lane geometry enables our framework to consistently improve existing methods and achieve state-of-the-art performance on lane segment perception. Project page: https://andberto.github.io/LaneField/
