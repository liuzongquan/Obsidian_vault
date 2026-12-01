---
title: "HyperUAV: Local Hypergraph Correspondence for Weakly Aligned RGBT Object Detection in UAV Imagery"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40232"
tags: ["HyperUAV", "RGBT检测", "超图对应"]
---

# HyperUAV: Local Hypergraph Correspondence for Weakly Aligned RGBT Object Detection in UAV Imagery

提出HyperUAV，用局部对应超图建模RGBT弱对齐关联，提升无人机多模态检测鲁棒性。

[阅读原文](https://arxiv.org/abs/2611.40232)

## 内容

arXiv:2611.40232v1 Announce Type: new
Abstract: RGB-Thermal (RGBT) object detection enables reliable UAV perception under challenging conditions, yet spatial misalignment between modalities hinders effective fusion. Such misalignment makes cross-modal correspondence inherently ambiguous. However, existing methods, whether based on offset estimation or cross-modal attention, still match each location in isolation, leaving fusion prone to mismatches and background interference. To address this issue, we propose HyperUAV, a hypergraph-based RGBT detector, which models cross-modal correspondence as sets of plausible local associations rather than isolated matches. Specifically, we introduce a Local Correspondence Hypergraph (LCH), where each hyperedge connects an anchor with its local candidates in the other modality through soft incidences guided by feature affinity, spatial proximity, and shared latent prototypes. Hyperedge messages are delivered to the anchors and propagated back to the candidates, so that overlapping hyperedges allow spatially displaced features to refine one another. Furthermore, we design a Discrepancy-Conditioned Cross-Modulation (DCCM) module that injects complementary information between the re-associated features and adaptively rectifies it with sample- and channel-wise correction strength. Extensive experiments on multiple multimodal UAV datasets demonstrate that our method not only achieves state-of-the-art detection performance but also shows strong robustness to cross-modal misalignment. Code will be publicly released at https://github.com/bloomingvision/HyperUAV
