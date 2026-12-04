---
title: "BuildScale: Sense, Infer, Propagate - A Multimodal Framework for Large-Scale Building Attribute Mapping"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 68
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04698"
tags: ["建筑属性制图", "VLM伪标签", "Orange County"]
---

# BuildScale: Sense, Infer, Propagate - A Multimodal Framework for Large-Scale Building Attribute Mapping

BuildScale用可靠性模型筛选VLM伪标签训练地理分类器，七区域建筑功能macro-F1达0.536优于穷举推理。

[阅读原文](https://arxiv.org/abs/2612.04698)

## 内容

arXiv:2612.04698v1 Announce Type: new
Abstract: Building-level semantic attributes are essential for urban analysis, but existing labels remain sparse, limiting conventional supervised learning. Vision--language models (VLMs) can infer building attributes from imagery, yet exhaustive inference is costly and naive propagation can amplify labeling errors. We introduce BuildScale, a reliability-aware sparse-to-dense framework that uses VLM predictions as selective supervision for large-scale building attribute mapping. BuildScale estimates the correctness of street-view VLM predictions using a learned reliability model that combines answer-space confidence, overhead imagery support, and OpenStreetMap priors. Trained on a small human-audited set, the model selects trustworthy non-residential pseudo-labels for a hierarchical geospatial classifier, while broader VLM supervision supports residential/non-residential discrimination. At inference, valid street-view VLM predictions are retained, while a lightweight geospatial model predicts buildings without usable street-view observations. Across seven spatially held-out areas in Orange County, Florida, BuildScale achieves a building-function macro-F1 of 0.536 on 5,479 expert-annotated buildings, outperforming naive pseudo-label propagation (0.464), exhaustive VLM inference (0.428), and OSM-only learning (0.364). Sparse-to-dense floor-count estimation further achieves a Spearman correlation of 0.550 with LiDAR-derived height for buildings without street-view imagery. We release a multi-source building dataset and benchmark with aligned imagery, geographic attributes, reference annotations, and a common evaluation protocol. Source code: https://github.com/whyan2000/BuildScale.
