---
title: "PGGT-Loc: Primitive-Grounded Geometry Transformer for Feed-Forward Camera Localization"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.41833"
tags: ["PGGT-Loc", "相机定位", "前馈定位"]
---

# PGGT-Loc: Primitive-Grounded Geometry Transformer for Feed-Forward Camera Localization

提出PGGT将查询图像对齐到平面地图基元，实现前馈6DoF相机定位并在稠密与极简地图上领先。

[阅读原文](https://arxiv.org/abs/2610.41833)

## 内容

arXiv:2610.41833v1 Announce Type: new
Abstract: Camera localization methods are mostly multi-stage pipelines relying on dedicated and complex maps that are costly to construct, store, and maintain over time. Alternatively, well-structured maps that organize scenes with compact yet expressive primitives are often readily available, providing rich structural and semantic cues that humans can interpret. However, their potential for direct camera localization remains largely unexplored due to the significant modality gap between map primitives and visual observations. This motivates a new concept for localization, which estimates camera poses by grounding query observations to map primitives. In this paper, we instantiate the concept in the context of planar primitives with PGGT, the Primitive-Grounded Geometry Transformer network. Given a single query image and a set of planar map primitives, the network is trained to predict multiple localization targets for feed-forward 6-DoF camera localization that generalizes to unseen environments. With this straightforward and scalable architecture, our method pushes the state-of-the-art localization performance on both dense surface maps and minimal layout models. The code and models are available at https://github.com/3dv-casia/PGGT-Loc
