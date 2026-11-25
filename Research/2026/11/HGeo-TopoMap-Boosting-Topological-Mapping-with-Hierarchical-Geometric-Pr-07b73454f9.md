---
title: "HGeo-TopoMap: Boosting Topological Mapping with Hierarchical Geometric Priors"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.21281"
tags: ["拓扑地图", "中心线检测", "OpenLane-V2"]
---

# HGeo-TopoMap: Boosting Topological Mapping with Hierarchical Geometric Priors

提出分层几何先验学习框架HGeo-TopoMap，在OpenLane-V2中心线与车道段基准上提升拓扑建图精度。

[阅读原文](https://arxiv.org/abs/2607.21281)

## 内容

arXiv:2607.21281v2 Announce Type: replace
Abstract: Topological maps provide essential road structure and connectivity information for autonomous driving. However, accurate centerline modeling remains challenging due to the lack of explicit visual markings and the insufficient exploitation of geometric regularities in existing methods. To address these challenges, we propose HGeo-TopoMap, a hierarchical geometric prior learning framework that integrates road-structure guidance and geometric consistency into centerline instance decoding. Specifically, a Geometric Adaptive Learning (GAL) module introduces spatially adaptive cross-attention to incorporate road structure priors derived from inverse perspective mapping, where distance-aware attention biases guide instance queries toward spatially relevant structural information. Furthermore, we develop a hierarchical centerline decoding strategy that progressively predicts instance centers and their constituent points, facilitating the learning of geometric orientations and spatial configurations. Building upon this structured representation, a Geometric Consistency Learning (GCL) module imposes layer-wise contrastive supervision on matched instance queries using geometric groupings, exploiting geometric relationships among centerline instances to regularize instance representations and improve centerline detection. By jointly exploiting spatial structural guidance and instance-level geometric regularities, HGeo-TopoMap enhances centerline detection and topology reasoning. Extensive experiments on the OpenLane-V2 centerline and lane segment benchmarks demonstrate improved topological mapping accuracy. Meanwhile, the proposed method demonstrates stable performance under the robustness benchmark. The source code and model weights will be made publicly available at https://github.com/lynn-yu/HGeo-TopoMap.
