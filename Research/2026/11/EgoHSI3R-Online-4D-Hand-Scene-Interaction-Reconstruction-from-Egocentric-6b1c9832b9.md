---
title: "EgoHSI3R: Online 4D Hand-Scene Interaction Reconstruction from Egocentric Video"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.40832"
tags: ["EgoHSI3R", "手物交互重建", "第一视角视频"]
---

# EgoHSI3R: Online 4D Hand-Scene Interaction Reconstruction from Egocentric Video

提出前馈式在线4D手-场景交互重建框架，统一估计相机、场景点图与世界坐标双手及顶点接触。

[阅读原文](https://arxiv.org/abs/2610.40832)

## 内容

arXiv:2610.40832v1 Announce Type: new
Abstract: Egocentric videos offer an abundant source of hand-scene interactions for embodied learning, which requires recovering hands, camera, and scene consistently in a shared 3D world. Existing methods focus on either camera-frame hands or world-space hand trajectories, without jointly recovering the scene pointmaps or interaction information. Building a complete reconstruction from such specialized predictions therefore typically requires per-sequence optimization. We propose EgoHSI3R, a unified feed-forward framework for online 4D hand-scene interaction reconstruction from egocentric monocular video. To jointly recover these components, it maintains a recurrent scene representation that accumulates geometric evidence over time and provides a shared world space and scale. We introduce hand-centric prompts that fuse pretrained hand priors and local scene context, while MANO vertex queries attend to scene features to predict dense per-vertex contact. These designs enable a single network to jointly estimate camera motion, dense scene geometry, world-space bilateral MANO hands, and per-vertex hand contact. Despite operating causally, EgoHSI3R achieves the lowest world-space hand joint error on ARCTIC among the evaluated methods, while offering faster inference than existing world-space hand reconstruction pipelines and competitive camera and scene reconstruction accuracy.
