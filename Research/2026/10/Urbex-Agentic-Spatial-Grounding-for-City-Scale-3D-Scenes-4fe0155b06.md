---
title: "Urbex: Agentic Spatial Grounding for City-Scale 3D Scenes"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.18356"
tags: ["Urbex", "城市场景3D定位", "空间搜索"]
---

# Urbex: Agentic Spatial Grounding for City-Scale 3D Scenes

提出Urbex，将城市级3D定位建模为VLM主动空间搜索并用强化学习优化工具使用策略，在CityRefer上取得最佳Hit@1与IoU且速度更快。

[阅读原文](https://arxiv.org/abs/2610.18356)

## 内容

arXiv:2610.18356v1 Announce Type: cross
Abstract: City-scale 3D grounding is commonly formulated as candidate ranking, which requires precomputed instance proposals and becomes inefficient in large outdoor scenes. We propose Urbex, an agentic vision-language framework that instead casts grounding as active spatial search. Urbex represents a city-scale 3D scene as an interactive multi-view environment, allowing a VLM agent to query landmarks, zoom into local regions, render oblique views, and commit a grounded bounding box. We optimize this tool-use policy with reinforcement learning on CityRefer, using smooth localization rewards and lightweight shaping rewards for efficient exploration. Experiments show that Urbex achieves the best Hit@1 and IoU on CityRefer, supports candidate-free grounding without ground-truth boxes, and is substantially faster than the strongest city-scale ranking baseline. Zero-shot results on STPLS3D-Refer further indicate improved cross-scene robustness.
