---
title: "Isekai3D SDG: A Platform for Diverse Synthetic Gameplay Visual Data"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.03626"
tags: ["Isekai3D", "合成数据", "虚幻引擎"]
---

# Isekai3D SDG: A Platform for Diverse Synthetic Gameplay Visual Data

Isekai3D平台分离仿真与采集，基于虚幻引擎批量生成带帧级标注的合成游戏画面数据。

[阅读原文](https://arxiv.org/abs/2611.03626)

## 内容

arXiv:2611.03626v1 Announce Type: new
Abstract: We present Isekai3D Synthetic Data Generation (SDG), a platform for simulating and capturing synthetic 3D gameplay for research in vision and world models, neural graphics, gameplay agents, and other applications. The platform combines reusable environment and character assets with Unreal Engine plugins in a two-stage workflow. First, world simulation generates gameplay while recording the world state, character movements, actions, and camera tracks needed for replay. Second, the recorded simulation is replayed to capture selected outputs, such as rendered video, images, and depth maps, at a specified resolution and frame rate under selected rendering and camera configurations. Separating simulation from capture allows the same recorded gameplay to produce multiple output variants without repeating the original simulation. Visual outputs are accompanied by frame-aligned camera, character, and action metadata. The platform uploads generated data directly in a training-friendly format, reducing intermediate storage, preparation time, and manual processing. This report describes the design of our overall system, including the platform's assets, plugins, and their functionality, explaining how they work together to generate diverse synthetic gameplay data.
