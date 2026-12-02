---
title: "What if ...? Interventional Resimulation of Physical Interactions from Video"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02444"
tags: ["物理反事实重仿真", "视频生成", "3D力干预"]
---

# What if ...? Interventional Resimulation of Physical Interactions from Video

提出端到端视频域物理重仿真，支持3D力扰动、反事实物体移除与新视角渲染，并构建四元组数据集。

[阅读原文](https://arxiv.org/abs/2612.02444)

## 内容

arXiv:2612.02444v1 Announce Type: new
Abstract: Humans can mentally rewind a physical scene to envision altered outcomes or new viewpoints. Yet existing controllable video models typically steer motion from a static frame or with 2D cues that leave ongoing momentum ambiguous, while physics-based pipelines rely on test-time 3D reconstruction or external simulators. We study physical scene resimulation from video through an end-to-end approach that generates alternative physical outcomes and novel views directly in the video domain. Since real-world ground truth for alternative futures cannot be recorded, we construct a synthetic dataset of video tetrads pairing each dynamic multi-object scene across four settings: the original rollout, a random-time 3D force perturbation, the prior removal of an interacting object, and synchronized novel viewpoints. With this supervision, we propose a framework that couples observed-clip conditioning with explicit control for 3D force intervention and counterfactual object removal, while encoding relative camera poses to re-render full dynamic scenes from new camera views. Extensive benchmarks and human studies demonstrate clear improvements in physical accuracy, counterfactual consistency, and cross-view dynamics, alongside zero-shot generalization to real-world videos. Together, these capabilities provide a video-based interface for exploring alternative outcomes and views of an observed physical scene.
