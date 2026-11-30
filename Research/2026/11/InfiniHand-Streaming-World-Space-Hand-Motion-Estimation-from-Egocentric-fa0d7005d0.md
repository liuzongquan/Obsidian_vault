---
title: "InfiniHand: Streaming World-Space Hand Motion Estimation from Egocentric Video"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.35743"
tags: ["InfiniHand", "手部动作估计", "流式重建"]
---

# InfiniHand: Streaming World-Space Hand Motion Estimation from Egocentric Video

提出端到端流式框架，从第一视角视频联合重建手部与相机轨迹，ARCTIC上PA-MPJPE降低42.4%。

[阅读原文](https://arxiv.org/abs/2609.35743)

## 内容

arXiv:2609.35743v2 Announce Type: replace
Abstract: World-space hand motion reconstruction from egocentric video requires recovering 3D articulated hand geometry while tracking camera egomotion. Existing approaches often cascade independent hand reconstruction modules with standalone camera tracking or geometric reconstruction systems, resulting in error accumulation, complex pipelines, and severe computational overhead. To address these limitations, we present InfiniHand, an end-to-end streaming feed-forward framework that reconstructs articulated hands while jointly predicting hand locations and camera trajectories directly from uncalibrated egocentric video. InfiniHand integrates persistent spatiotemporal memory with hand-centered visual features, explicitly coupling camera motion with local hand geometry within a unified architecture. We train InfiniHand in two progressive stages by first learning robust camera-space hand priors and then extending to streaming world-space reconstruction. Extensive evaluations demonstrate that InfiniHand outperforms state-of-the-art baselines on in-domain benchmarks, reducing PA-MPJPE by 42.4% on ARCTIC compared with ViDiHand while mitigating world-space drift. Furthermore, InfiniHand generalizes robustly to in-the-wild videos and operates at 11.90 FPS, delivering more than twice the throughput of HaWoR.
