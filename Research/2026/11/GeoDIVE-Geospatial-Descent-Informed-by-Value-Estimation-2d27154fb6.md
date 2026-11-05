---
title: "GeoDIVE: Geospatial Descent Informed by Value Estimation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.05697"
tags: ["GeoDIVE", "地理搜索", "多分辨率"]
---

# GeoDIVE: Geospatial Descent Informed by Value Estimation

提出GeoDIVE，以价值估计引导多分辨率卫星图库最佳优先搜索，10%编码成本匹配穷举。

[阅读原文](https://arxiv.org/abs/2611.05697)

## 内容

arXiv:2611.05697v1 Announce Type: new
Abstract: Finding specific objects, structures, and spatial patterns supports critical work in agriculture, infrastructure planning, environmental monitoring, and disaster response. These features, however, are often dispersed across very large regions and span dramatically different spatial scales, which defines a search space that is costly to embed, maintain, and search naively. We introduce GeoDIVE, a model that treats a multiresolution satellite image gallery as a forest and uses best-first traversal to determine which tiles to encode. At each visited node, a lightweight model then predicts an optimistic estimate of the best query similarity hidden among its descendants using the query and subtree representations. In evaluations with image and open-vocabulary text queries, GeoDIVE matches exhaustive search at 10% of the encoding cost for image queries and leads all tested baselines at every budget in both modalities. To support future evaluation of multiscale geospatial search, we also release object-level image and text queries for Git-10M, constructed from Microsoft building footprints and OpenStreetMap polygons with VLM-generated captions. Source code and models will be made publicly available.
