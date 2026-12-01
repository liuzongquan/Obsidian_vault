---
title: "Is Endpoint Matching All You Need for Lane Topology Reasoning?"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.41044"
tags: ["TopoReach", "车道拓扑", "OpenLane-V2"]
---

# Is Endpoint Matching All You Need for Lane Topology Reasoning?

提出OpenLane-V2 Reachability设定与TopoReach，跨路口无共享端点时推理车道拓扑。

[阅读原文](https://arxiv.org/abs/2611.41044)

## 内容

arXiv:2611.41044v1 Announce Type: new
Abstract: Lane topology reasoning infers the relations among lane centerlines and traffic elements detected in multi-view images. Existing benchmarks, however, annotate centerlines through intersections, so connected lanes always share endpoints, reducing topology reasoning to endpoint matching. To counter this shortcut, we replace the centerlines inside intersections with direct connections and refer to this setting as OpenLane-V2 Reachability (OLR). This restores topology reasoning, as the topology score now centers on connections across intersections, which share no endpoints. We also propose TopoReach, whose pair head decides each connection from the features and relative pose of the two lanes rather than from endpoint distance. Its end-aware refinement corrects lane ends, topology-preserving assignment keeps connected lanes matched, and approach-guided association links lanes with traffic elements. TopoReach achieves state-of-the-art performance on OLR. Given the same ground-truth lanes, it still predicts connections with the highest accuracy, so its lead comes from the reachability decision rather than from better lane detection. We will publicly release OLR and our code.
