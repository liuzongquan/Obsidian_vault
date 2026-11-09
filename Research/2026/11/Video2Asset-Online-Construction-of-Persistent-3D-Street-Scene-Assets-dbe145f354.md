---
title: "Video2Asset: Online Construction of Persistent 3D Street-Scene Assets"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.09661"
tags: ["Video2Asset", "在线3D资产", "街景重建"]
---

# Video2Asset: Online Construction of Persistent 3D Street-Scene Assets

提出在线框架Video2Asset，从多视角视频持续构建可编辑3D街景资产，nuScenes碎片率降15.4%。

[阅读原文](https://arxiv.org/abs/2611.09661)

## 内容

arXiv:2611.09661v1 Announce Type: new
Abstract: Online 3D street-scene asset construction turns multi-view video into a continually updated scene of independently editable objects. The central challenge is to accumulate partial, intermittent observations under motion and occlusion without fragmenting identities or mixing evidence across objects. To address this challenge, we propose Video2Asset, an online framework for constructing persistent 3D assets from multi-view video. Using occupancy as an intermediate representation, we construct identity-aware observations with Historical Carrier Guidance for instance decoding and an identity encoder fusing instance-aligned 3D features with multi-view appearance. Accumulated-Evidence Association compares current observations with identity, geometric, and appearance evidence accumulated within asset records to determine identity inheritance and update world-coordinate states. We instantiate meshes from an asset library using these states and combine them with an occupancy-derived static background to support scene visualization, mesh replacement, object deletion, and trajectory editing. Experiments on several datasets demonstrate improvements in temporal identity consistency and asset quality across multiple occupancy models, including a 15.4% reduction in asset fragmentation on nuScenes with SGE.
