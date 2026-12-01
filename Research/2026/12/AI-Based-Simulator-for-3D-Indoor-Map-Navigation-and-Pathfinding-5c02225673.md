---
title: "AI-Based Simulator for 3D Indoor Map Navigation and Pathfinding"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 68
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38258"
tags: ["室内导航", "SegFormer", "3D重建"]
---

# AI-Based Simulator for 3D Indoor Map Navigation and Pathfinding

构建基于分割与2D/3D重建的室内地图导航模拟器，提供四种交互视角支持寻路与训练。

[阅读原文](https://arxiv.org/abs/2611.38258)

## 内容

arXiv:2611.38258v1 Announce Type: new
Abstract: Our study develops an AI-based simulator that transforms static indoor maps into interactive environments for navigation and wayfinding. The simulator integrates image preprocessing, semantic image segmentation, 2D and 3D reconstruction, pathfinding and interactive visualization. To address the scarcity and incompleteness of labeled real-world indoor plan datasets, we produce our own training dataset by constructing diverse structural map elements. Our segmentation model is built on a SegFormer backbone, enhanced with a deformable CNN stem, Atrous Spatial Pyramid Pooling fusion, attention-based skip connections, multiple prediction heads, and inference-time refinement. For 3D reconstruction, the predicted segmentation maps are converted into polygonal geometries and subsequently into 3D meshes, enabling interactive exploration. The simulator provides four viewing modes: Orbit, Walk, Auto-Walk and 2D Minimap. The Orbit View allows users to explore maps in both 2D and 3D through interactive rotation and zooming. The Walk View enables users to navigate and explore the 3D environment. The Auto-Walk View provides an animated walkthrough of the calculated shortest path route from the starting point to the destination. Our web-based tool aims to enhance the user experience by facilitating pathfinding, improving accessibility and supporting scenario-based training in large, complex and unfamiliar indoor environments.
