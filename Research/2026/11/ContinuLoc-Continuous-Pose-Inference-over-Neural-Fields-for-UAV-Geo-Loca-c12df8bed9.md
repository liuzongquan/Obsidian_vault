---
title: "ContinuLoc: Continuous Pose Inference over Neural Fields for UAV Geo-Localization"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 71
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.29276"
tags: ["ContinuLoc", "UAV定位", "语义神经场"]
---

# ContinuLoc: Continuous Pose Inference over Neural Fields for UAV Geo-Localization

提出ContinuLoc把地理参考地图编码为可连续查询的语义神经场，将定位变为连续4DoF位姿优化并发布ContinuScenes基准。

[阅读原文](https://arxiv.org/abs/2611.29276)

## 内容

arXiv:2611.29276v1 Announce Type: new
Abstract: Cross-view UAV geo-localization involves three design choices: how to represent the UAV observation, how to represent the geo-referenced map, and how to infer pose from their interaction. The dominant paradigm organizes the map as a discretized 2DoF candidate library, coupling map representation to pose inference and thus bounding spatial localization precision by candidate sampling resolution. We decouple map representation from pose inference by encoding the geo-referenced map as a continuously queryable semantic neural field, enabling localization to be formulated as explicit optimization over a continuous 4DoF pose space parameterized by 2D ground position, in-plane heading, and viewing scale. Pose hypotheses are evaluated on demand using global descriptors in a shared semantic feature space, bypassing the sampling bottleneck of retrieval. We learn 4DoF pose-sensitive visual representations under full 4DoF supervision provided by ContinuScenes, a multi-city benchmark with dense near-nadir UAV imagery and complete pose annotations. Inference proceeds hierarchically, progressing from broad pose-space coverage to adaptive concentration on high-compatibility regions. Experiments demonstrate substantial gains over representative localization paradigms under progressively stricter 4DoF accuracy criteria.
Code is available at https://github.com/ZhouWeikun/ContinuLoc/
