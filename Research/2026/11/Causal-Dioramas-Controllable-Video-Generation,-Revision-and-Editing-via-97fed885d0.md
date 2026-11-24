---
title: "Causal Dioramas: Controllable Video Generation, Revision and Editing via Intervention"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28098"
tags: ["Dioramas", "可控视频生成", "因果干预"]
---

# Causal Dioramas: Controllable Video Generation, Revision and Editing via Intervention

提出Causal Dioramas，将视频分解为可干预概念图，实现可控生成、反事实修改与真实视频编辑。

[阅读原文](https://arxiv.org/abs/2611.28098)

## 内容

arXiv:2611.28098v1 Announce Type: cross
Abstract: Two centuries ago, an early cinema-like theater called the Diorama could already control its scenes at will. Today's video generation models produce videos of near-cinematic quality, yet they still lack this controllability. This limitation stems from the inherent semantic gap between text and pixels, since a prompt can describe a video only coarsely and leaves its details and relations beyond control. We bring this ability to video generation with Causal Dioramas, modules that decompose a video into a concept graph of variables that can be intervened on individually. Each instruction is translated into an intervention on the concept graph, modifying the specified concepts and their dependents. A connector then conveys this intervention to the video generator, which reuses the original noise to produce a counterfactual video while preserving all other content. Building on Causal Dioramas, we develop a unified framework for controllable generation, counterfactual revision of generated videos and editing of real videos. We outperform both open-source and commercial models in controllability on T2V-CompBench, CoVEBench and OpenVE-Bench.
