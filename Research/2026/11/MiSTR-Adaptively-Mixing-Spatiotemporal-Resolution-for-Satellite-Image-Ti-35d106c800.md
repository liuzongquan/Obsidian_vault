---
title: "MiSTR: Adaptively Mixing Spatiotemporal Resolution for Satellite Image Time Series"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36536"
tags: ["MiSTR", "卫星时序", "混合时空分辨率"]
---

# MiSTR: Adaptively Mixing Spatiotemporal Resolution for Satellite Image Time Series

MiSTR先低分辨率全图预测再稀疏高分辨率精修，在五类卫星图像时序任务取得更优计算性能权衡。

[阅读原文](https://arxiv.org/abs/2611.36536)

## 内容

arXiv:2611.36536v1 Announce Type: new
Abstract: Earth Observation (EO) satellites continuously collect image time series, capturing changes and context at multiple temporal and spatial scales, from multi-year growth across whole forests, through seasonal cycles in individual crop fields, to sudden floods along a single riverbank. Current models encode these inputs at a single, fixed spatiotemporal resolution. One size does not fit all tasks: high resolution may be inefficient, low resolution may be inaccurate, and in reality the level of detail needed varies across space and time. We thus propose Mixed Spatiotemporal Resolution (MiSTR) for accurate and efficient adaptive computation of transformers for EO. First, a full low-resolution pass provides coarse features and predictions, and selects where and when higher resolution is needed. Then, a sparse high-resolution pass adds tokens at the selected spatiotemporal points to refine the predictions. Across five datasets spanning crop-type segmentation (PASTIS, PLANTEUR), biomass (BioMassters) and yield regression (YieldSAT), and flood detection (GEOID-Flood), MiSTR achieves a better computation--performance tradeoff than fixed-resolution processing, and outperforms token merging, adaptive tokenization, and feature upsampling methods developed for RGB images and videos. On long-series flood tracking, MiSTR outperforms fixed-resolution processing with $7\times$ less computation. Code is available at https://github.com/timgzhou/MiSTR.
