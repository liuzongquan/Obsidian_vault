---
title: "FAR-Drive: Frame-AutoRegressive Video Generation for Autonomous Driving"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 84
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.14938"
tags: ["FAR-Drive", "自动驾驶", "帧级自回归"]
---

# FAR-Drive: Frame-AutoRegressive Video Generation for Autonomous Driving

论文提出FAR-Drive帧级自回归驾驶视频生成框架，结合多视图扩散Transformer与两阶段训练，在nuScenes上保持亚秒级延迟。

[阅读原文](https://arxiv.org/abs/2603.14938)

## 内容

arXiv:2603.14938v2 Announce Type: replace
Abstract: Despite rapid progress in autonomous driving, interactive simulation remains a fundamental bottleneck. Existing closed-loop simulators generate video in multi-frame chunks to maintain short-term stability, yet this coarse granularity weakens the fine-grained interaction between agent actions and visual dynamics. Directly adopting frame-level autoregressive generation restores this interaction but sharply intensifies two challenges: long-horizon consistency and autoregressive stability under iterative self-conditioning. In this paradigm, each step is a single action-conditioned update, which also imposes strict low-latency demands since every step requires a full inference pass. In this work, we propose FAR-Drive, a Frame-level AutoRegressive video generation framework for autonomous driving, which integrates a multi-view diffusion transformer with fine-grained structured control to produce geometrically consistent multi-camera videos. At the core of our framework, we design a two-stage training strategy: (i) adaptive reference-horizon conditioning, which expands the temporal conditioning window for long-horizon consistency, and (ii) blend-forcing training, which gradually shifts from ground-truth to self-conditioned inputs to improve autoregressive stability. We further integrate system-level inference optimizations to satisfy the low-latency constraint. Experiments on nuScenes show that our method achieves state-of-the-art results among autoregressive driving video generation methods while keeping sub-second latency on a single GPU.
