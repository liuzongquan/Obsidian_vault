---
title: "OSLA: Observation-Aware Local Alignment and Cross-Scene Relation Learning for Any-Scenario Person Re-Identification"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28083"
tags: ["OSLA", "行人重识别", "跨场景"]
---

# OSLA: Observation-Aware Local Alignment and Cross-Scene Relation Learning for Any-Scenario Person Re-Identification

提出观测感知局部对齐与跨场景关系学习，WHU-MARS上Rank-1较UAD提升约5%。

[阅读原文](https://arxiv.org/abs/2611.28083)

## 内容

arXiv:2611.28083v1 Announce Type: new
Abstract: Any-Scenario Person Re-Identification (AS-ReID) aims to retrieve identities across spectral modalities and aerial-ground viewpoints using a unified model. However, changes in viewpoint and spectrum can make local correspondences unreliable, while conventional sampling may omit cross-camera positive relations needed for training. To address these challenges, we propose OSLA, an observation-aware framework built on supervised CLIP-ReID that combines Local Identity Alignment (LIA) and Cross-Scene Relation Learning (CSR). Specifically, LIA uses historical identity observations and competing-identity information to select reliable cross-scene local correspondences while allowing unmatched regions. Local-to-global distillation transfers identity knowledge from correctly classified historical local features into the global representation. CSR couples observed-cell sampling with spectrum-grouped ranking to jointly organize and optimize cross-camera relations. Sampling across two cameras and two spectra provides same- and cross-spectrum positives, while ranking constrains positive-negative scores separately by gallery spectrum on the final retrieval descriptor. Both modules operate only during training, preserving the original visual encoder and retrieval descriptor at inference. Experiments on WHU-MARS-1000 and WHU-MARS-2337 demonstrate that OSLA achieves absolute Rank-1 gains of 5.0% and 4.8% over UAD, respectively, under the AS-ReID protocol. The code will be available.
