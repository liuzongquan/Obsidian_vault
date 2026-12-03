---
title: "RC-GeoCP: Geometric Consensus for 4D Radar--Camera Collaborative Perception"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.00654"
tags: ["RC-GeoCP", "4D雷达", "协同感知"]
---

# RC-GeoCP: Geometric Consensus for 4D Radar--Camera Collaborative Perception

提出RC-GeoCP利用4D雷达几何共识进行BEV特征选择与融合，在V2X-Radar上以少63.8%通信量保留98.6%稠密AP。

[阅读原文](https://arxiv.org/abs/2603.00654)

## 内容

arXiv:2603.00654v5 Announce Type: replace
Abstract: In industrial transport, vehicles and roadside units must select which bird's-eye-view (BEV) features to share over bandwidth-limited links. Camera depth errors can misplace confident responses. Across agents, 4D radar observations of the same object provide a common geometric reference for its location. In existing methods, motion-guided attention can downweight stationary targets, while early averaging obscures which agent provides spatial support. The receiver may then spend bandwidth on misplaced features and give them undue weight during fusion. To address this challenge, we propose RC-GeoCP. First, Geometric Structure Rectification (GSR) uses local radar to ground image features in BEV. Each neighbor shares foreground confidence and radar support maps before feature transmission. Next, Uncertainty-Aware Communication (UAC) combines receiver demand with confidence and radar support from the same neighbor at each cell. It uses the resulting geometric consensus score to request the highest-ranked cells on each link. Finally, the Consensus-Driven Assembler (CDA) reuses this score to weight sources at each cell during fusion. With common radar--camera inputs, RC-GeoCP achieves the highest BEV average precision (AP) among the evaluated methods on the V2X-Radar test set and the V2X-R validation set. On V2X-Radar, sparse exchange retains 98.6\% of dense validation AP@0.7 with 63.8\% fewer bytes per link, while on V2X-R, it retains 99.1\% with 69.3\% fewer bytes per link.
