---
title: "SpatialScout-V2: Can VLM Agents Actively Explore Real-World 3D Scenes and Localize Objects?"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.26177"
tags: ["SpatialScout-V2", "主动探索", "3D物体定位"]
---

# SpatialScout-V2: Can VLM Agents Actively Explore Real-World 3D Scenes and Localize Objects?

将主动建图基准扩展到100个真实住宅场景，七个前沿VLM中六个全目标平均IoU低于20%。

[阅读原文](https://arxiv.org/abs/2611.26177)

## 内容

arXiv:2611.26177v1 Announce Type: new
Abstract: Spatial intelligence requires agents to acquire visual evidence and integrate partial observations into coherent three-dimensional representations. We introduce SpatialScout-V2, which extends SpatialScout's active mapping task from simulation to real residential scenes through three advances: real visual observations, preservation of original scene content, and interactive exploration of recorded views. Built from 100 homes in Realsee3D, the benchmark covers 3,171 target objects across 29 categories. Given a fixed target inventory, agents autonomously select recorded viewpoints and viewing directions, integrate calibrated RGB observations, and iteratively estimate and revise object centers within a fixed interaction budget. We evaluate the localization accuracy and completeness of object-center maps using mean IoU, IoU-threshold hit rates, and target coverage. Evaluating seven frontier vision-language models (VLMs), we find that six achieve an all-target mean IoU below 20\%. Even the best-performing model, Claude Opus 5.5, reaches only 22.52\%, with just 18.36\% of targets exceeding an IoU of 0.5. Further analysis shows that broad submission coverage can coexist with limited localization accuracy, while target omissions further reduce overall scores. These results highlight substantial challenges in constructing accurate and complete object-center maps through active exploration of real scenes.
