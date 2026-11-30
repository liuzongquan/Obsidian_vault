---
title: "HABI-12K: A Synthetic Indoor World Dataset"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37118"
tags: ["HABI-12K", "室内场景数据集", "HABI-BENCH"]
---

# HABI-12K: A Synthetic Indoor World Dataset

发布HABI-12K合成室内数据集，含12081个场景和216万张全景图，并提出HABI-BENCH评测。

[阅读原文](https://arxiv.org/abs/2611.37118)

## 内容

arXiv:2611.37118v1 Announce Type: new
Abstract: We introduce HABI-12K, a large-scale synthetic dataset for scene-level 3D learning, comprising 12,081 indoor scenes across 15 major categories and 75 minor categories. The collection covers residential, commercial, and public spaces drawn from professionally authored interiors. To consolidate these environments, we convert scenes from heterogeneous sources, including 3ds Max and Unity, into a common Blender format, enabling consistent scene processing, rendering, and geometric annotation. An agent-in-the-loop pipeline supports scene-specific repairs, camera trajectory planning, and deterministic quality checks. Along continuous camera trajectories, we render 2.16 million path-traced panoramas paired with metric ray depth, world-space shading normals, and exact camera poses. Full-sphere observations allow perspective views with different orientations and fields of view to be sampled at the same camera positions without additional rendering, supporting flexible input configurations across tasks. We further introduce HABI-BENCH, which evaluates geometry models and view synthesis models on 117 test scenes, measuring camera estimation, depth prediction, and novel view synthesis across scene groups and input-view budgets. The dataset is available in https://huggingface.co/datasets/Inception3D/HABI-12K.
