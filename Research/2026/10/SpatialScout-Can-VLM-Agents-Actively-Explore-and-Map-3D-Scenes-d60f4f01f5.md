---
title: "SpatialScout: Can VLM Agents Actively Explore and Map 3D Scenes?"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.26659"
tags: ["SpatialScout", "3D建图", "VLM智能体"]
---

# SpatialScout: Can VLM Agents Actively Explore and Map 3D Scenes?

发布主动3D建图基准，最强Claude Opus 5.5平均重叠得分仅41.71%。

[阅读原文](https://arxiv.org/abs/2610.26659)

## 内容

arXiv:2610.26659v2 Announce Type: cross
Abstract: Spatial intelligence requires agents to actively acquire visual evidence and integrate observations into a coherent representation of the three-dimensional world. Yet spatial question answering offers limited evidence of whether models can construct accurate metric maps through autonomous exploration. We introduce SpatialScout, a benchmark for evaluating vision-language model (VLM) agents on active object-level 3D mapping. SpatialScout comprises 80 diverse indoor scenes containing 3,140 target objects. Given an object inventory, RGB observations, camera calibration, and camera poses, agents control a camera to explore each scene and estimate object centers in a shared coordinate frame. The task requires coordinating viewpoint selection, cross-view association, geometric estimation, and map revision under bounded interaction budgets. Evaluation jointly measures localization accuracy and target coverage through object-scale overlap scores that penalize missing predictions. Experiments with frontier VLMs reveal substantial limitations: the strongest evaluated model, Claude Opus 5.5, achieves a mean overlap score of 41.71%, with 47.23% of targets exceeding an intersection-over-union (IoU) threshold of 0.5 and only 3.25% exceeding 0.9. These results reveal a substantial gap between recovering coarse object layouts and constructing complete, precise metric maps. SpatialScout provides a quantitative testbed for developing agents that build reliable 3D spatial representations through active perception. Code is available at https://github.com/JesseZZZZZ/SpatialScout.
