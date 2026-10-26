---
title: "OmniSpace: Efficient Geometry Awareness for Autonomous Vehicles MLLMs"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-10-26T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.22617"
tags: ["OmniSpace", "自动驾驶MLLM", "几何推理"]
---

# OmniSpace: Efficient Geometry Awareness for Autonomous Vehicles MLLMs

OmniSpace用相机位姿注入器与多视角极线注意力，让MLLM仅凭2D观测实现几何空间推理。

[阅读原文](https://arxiv.org/abs/2606.22617)

## 内容

arXiv:2606.22617v3 Announce Type: replace
Abstract: Multimodal Large Language Models (MLLMs) have achieved remarkable performance on 2D visual tasks, yet enhancing their spatial intelligence for real-world applications such as Autonomous Vehicles (AV) remains an open challenge. Existing geometry-aware MLLMs typically rely on auxiliary 3D models at inference time, introducing pipeline complexity and the risk of cascading failures. In this paper, we present OmniSpace, a simple yet effective plug-and-play paradigm for geometry-aware spatial reasoning from purely 2D observations. Motivated by our finding that current MLLMs are bottlenecked by weak cross-view correspondence and depth estimation, OmniSpace introduces a Camera Pose Injector, a Multi-view Epipolar Attention module, and a 3D Geometric Distillation objective that jointly address these two limitations by transferring geometric knowledge into the model. Extensive experiments show that OmniSpace surpasses existing methods on planning benchmarks (nuScenes, Bench2Drive), risk detection (nuInstruct), language (Omnidrive), and generalization (DriveBench).
