---
title: "GeoFix: Geometry Fixing for 4D Consistent Generation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.14293"
tags: ["GeoFix", "4D生成", "几何一致性"]
---

# GeoFix: Geometry Fixing for 4D Consistent Generation

提出GeoFix统一框架，用单一几何奖励度量静态区域跨视角深度一致性并按视场重叠校准，在训练与推理期奖励对齐中使WorldScore 3D一致性提升39%、VBench质量分提升4%。

[阅读原文](https://arxiv.org/abs/2610.14293)

## 内容

arXiv:2610.14293v1 Announce Type: cross
Abstract: Video diffusion models increasingly serve as priors for 4D generation, but the generated videos often lack geometric consistency. Recent approaches address this through post-training by designing geometric rewards, yet this can degrade texture and fine detail, requiring auxiliary appearance rewards and careful reward balancing. To address this challenge, we propose GeoFix, a unified framework that improves geometric consistency and visual quality with a single geometric reward, applicable to both training and inference-time reward alignment. Our reward measures cross-view depth consistency in static scene regions, targeting structural inconsistencies without directly constraining appearance or penalizing valid object motion. Crucially, depth agreement increases with camera field-of-view overlap even in real videos and 4D datasets, allowing a smaller camera movement to be mistaken for better geometry. We account for this effect by calibrating the reward against the overlap-dependent trend. GeoFix achieves a 39% improvement in WorldScore 3D consistency and a 4% increase in VBench Quality Score.
