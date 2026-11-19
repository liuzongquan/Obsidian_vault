---
title: "Improving Zero-shot 3D Semantic Mapping in Offroad with Geometric Priors"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.24696"
tags: ["语义建图", "几何先验", "越野导航"]
---

# Improving Zero-shot 3D Semantic Mapping in Offroad with Geometric Priors

提出为每个语义类拟合球度-高程分布作为几何锚点，并与视觉基础模型预测融合，RELLIS-3D上mIoU提升6.3。

[阅读原文](https://arxiv.org/abs/2611.24696)

## 内容

arXiv:2611.24696v1 Announce Type: new
Abstract: Semantic 3D mapping is a powerful representation that enables platform agnostic mobile robot navigation in challenging offroad conditions. Current vision foundation models can accurately predict semantics zero-shot on structured scenes but performance is compromised in natural environments. On the other hand, 3D point clouds encode valuable information for discriminating semantics in scenarios where vision foundation models fail. In this work, we propose fitting a sphericity-elevation distribution for each semantic class to act as geometric anchor. Only the points with the most confident vision foundation model predictions are considered when fitting to produce high quality geometric prior distributions. The geometric prior is fused with the vision foundation model prediction to produce the final semantic mapping. The proposed prior improves SAM3 baseline by +6.3 in mIoU and +8.9 in accuracy on the RELLIS-3D dataset, and by +1.7 in mIoU and +2.1 in accuracy on the WildScenes dataset. The source code will be made public upon paper acceptance.
