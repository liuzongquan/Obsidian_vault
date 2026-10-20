---
title: "Map2Vid: Embodied Navigation Video Generation with Human-Friendly Motion Control"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.25223"
tags: ["Map2Vid", "BEV地图", "导航视频生成"]
---

# Map2Vid: Embodied Navigation Video Generation with Human-Friendly Motion Control

提出Map2Vid任务，以BEV地图为控制生成具身导航视频，并构建10万序列、61个室内场景数据集。

[阅读原文](https://arxiv.org/abs/2610.25223)

## 内容

arXiv:2610.25223v1 Announce Type: new
Abstract: Controllable video generation has recently achieved impressive visual quality, yet existing control paradigms remain poorly suited to embodied navigation. Text prompts are spatially ambiguous, while camera-trajectory control relies on low-level motion specifications that are unintuitive for human users and difficult to manipulate. In this work, we introduce Map2Vid, a novel task that reformulates embodied navigation video generation as a BEV-map-to-video synthesis problem, together with a large-scale benchmark for systematic evaluation. By using BEV maps, which provide a visual representation of global scene layout and intended navigation routes, Map2Vid enables human-friendly navigation video generation. To support this task, we construct a dedicated dataset with over 100K navigation sequences across 61 indoor scenes, each paired with egocentric videos, BEV maps, camera trajectories and language instructions. We further develop a unified framework that integrates multiple control signals, together with a curriculum training strategy that progressively weakens non-map inputs, enabling flexible inference under both full conditioning and map-only input. Extensive experiments across multiple foundation generation models demonstrate that controllable navigation video generation via BEV map is a viable and promising direction.
