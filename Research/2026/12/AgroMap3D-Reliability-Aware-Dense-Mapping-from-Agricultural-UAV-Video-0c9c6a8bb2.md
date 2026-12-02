---
title: "AgroMap3D: Reliability-Aware Dense Mapping from Agricultural UAV Video"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01640"
tags: ["AgroMap3D", "无人机建图", "位姿图优化"]
---

# AgroMap3D: Reliability-Aware Dense Mapping from Agricultural UAV Video

提出可靠性感知的农业无人机视频稠密3D建图框架，按关键帧稳定性降权不可靠位姿约束。

[阅读原文](https://arxiv.org/abs/2612.01640)

## 内容

arXiv:2612.01640v1 Announce Type: new
Abstract: Dense 3D mapping from agricultural UAV video is difficult due to repetitive crop structure, weak texture, thin vegetation, and wind-driven motion, which can make visual constraints ambiguous or temporally inconsistent. We present AgroMap3D, a reliability-aware framework that uses feed-forward 3D geometry as a local provider and reconciles relative constraints through pose-graph optimization. A dual-rate reliability mechanism evaluates stability on keyframe pairs and a denser temporal stream, down-weighting unreliable pose constraints while retaining vegetation geometry. When available, an uncertain global pose cue provides metric and field-scale context, and the refined poses assemble the local geometry into a dense map. We evaluate on our AgroMap3D dataset, comprising 22 agricultural UAV sequences, and on the public GrapeSLAM dataset using synthetically degraded global pose cues derived from trajectory references. Ablations on the AgroMap3D dataset show that local geometry reduces mean aligned trajectory error relative to the degraded cue, while reliability weighting further reduces mean absolute trajectory error relative to provider confidence alone. Qualitative reconstructions illustrate the effect of pose refinement on dense-map assembly. Further project details and resources are available at https://deepplants.github.io/agromap3d/.
