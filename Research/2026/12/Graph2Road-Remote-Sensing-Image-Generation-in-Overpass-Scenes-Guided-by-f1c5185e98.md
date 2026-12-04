---
title: "Graph2Road: Remote Sensing Image Generation in Overpass Scenes Guided by Road Graphs"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05330"
tags: ["Graph2Road", "路网图", "遥感生成"]
---

# Graph2Road: Remote Sensing Image Generation in Overpass Scenes Guided by Road Graphs

提出Graph2Road，以路网图引导扩散生成立交场景遥感影像，保持道路拓扑。

[阅读原文](https://arxiv.org/abs/2612.05330)

## 内容

arXiv:2612.05330v1 Announce Type: new
Abstract: Overpasses are among the most complex structures in road networks, yet paired satellite imagery and road graphs of overpass scenes remain scarce, as multilevel occlusion makes road graph annotation costly. Generating satellite imagery from road graphs offers a scalable alternative, but existing remote sensing generators rely on two dimensional conditions such as masks and edge contours, which cannot distinguish a crossroad from an overpass sharing the same footprint. In this paper, we propose Graph2Road, a framework that generates remote sensing imagery of overpass scenes guided by road graphs, whose explicit connectivity resolves this topological ambiguity. First, we construct RoadGen, a dedicated dataset centered on overpasses that pairs satellite images with road masks, local road graphs, and captions. Second, we design the Graph Spatial Encoder (GSE), which encodes local road trajectories and crossing connectivity into edge and relation tokens that participate in the joint attention of a diffusion transformer. Third, since road graphs do not specify which road passes above, we propose Overpass Structure Optimization (OSO), a crossing weighted preference optimization method that steers the generator toward physically plausible overpass structures. Experiments show that Graph2Road generates more realistic overpass-scene imagery and preserves road-network topology more faithfully than state-of-the-art methods.
