---
title: "GeoLEON-CLIP: Graph-Anchored Multimodal Contrastive Learning for Geographic Region Representation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-10-26T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.32311"
tags: ["GeoLEON-CLIP", "图锚定", "地理区域表示"]
---

# GeoLEON-CLIP: Graph-Anchored Multimodal Contrastive Learning for Geographic Region Representation

以OSM图嵌入为语义锚点做三模态对比对齐，链式跨模态检索R@1@1较直接图文检索高约4.5点。

[阅读原文](https://arxiv.org/abs/2610.32311)

## 内容

arXiv:2610.32311v1 Announce Type: new
Abstract: Geographic regions are multimodal: satellite imagery captures visual morphology, text conveys human-interpretable semantics, and map structures describe urban context. Existing geospatial contrastive methods typically align image-text or image-location pairs, underusing structured map data. We introduce GeoLEON-CLIP, a graph-anchored contrastive framework that aligns three views of each H3-indexed region: an OpenStreetMap-derived graph embedding, a satellite image crop, and a textual description. Frozen pretrained LEON graph embeddings provide a semantic anchor between vision and language. Frozen graph, image, and text encoders are connected by trainable residual projection heads and trained with a symmetric tri-modal contrastive objective. Experiments show strong graph-image and graph-text alignment; graph-image retrieval achieves the best cross-modal performance in a mixed-resolution pool. To evaluate the anchoring hypothesis, we propose chained cross-modal recall $\mathrm{R}@A@B$, which routes retrieval through the graph modality and compares it with direct retrieval under a matched candidate budget. At $\mathrm{R}@1@1$, image$\rightarrow$graph$\rightarrow$text and text$\rightarrow$graph$\rightarrow$image outperform direct image-text retrieval by 4.8 and 4.4 points, respectively, despite using a single intermediate cell. Downstream probes show task-dependent gains, with the largest improvements on Airbnb and Beijing housing. These results indicate that OpenStreetMap graph structure can anchor multimodal representations combining maps, imagery, and language.
