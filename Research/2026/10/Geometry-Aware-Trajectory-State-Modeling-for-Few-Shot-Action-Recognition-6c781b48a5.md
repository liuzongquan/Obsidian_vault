---
title: "Geometry-Aware Trajectory State Modeling for Few-Shot Action Recognition"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.38482"
tags: ["GeoTRAM", "轨迹建模", "少样本动作识别"]
---

# Geometry-Aware Trajectory State Modeling for Few-Shot Action Recognition

提出几何感知的2.5D轨迹状态建模框架GeoTRAM，在Something-Something等五个少样本动作识别基准上提升。

[阅读原文](https://arxiv.org/abs/2610.38482)

## 内容

arXiv:2610.38482v1 Announce Type: new
Abstract: Few-shot action recognition (FSAR) requires representations that expose discriminative motion dynamics from only a few labeled videos. Recent trajectory-based methods leverage long-term point tracks for explicit temporal correspondence, but often treat trajectories as carriers of sampled visual features or summarize their motion with compact 2D displacement-based descriptors. We instead view an action as the ordered evolution of 2.5D trajectory states and their local geometric interactions. Based on this view, we introduce GeoTRAM, a geometry-aware trajectory state modeling framework for FSAR. GeoTRAM lifts sparse tracks into 2.5D trajectories, where StateMotion models ordered intra-trajectory state evolution and RelMotion captures state-conditioned local interactions through time-varying relative geometry and motion. Quality-filtered spectral sampling provides more reliable trajectory initialization; complementary semantic, motion, and depth cues are separately refined and preserved for joint spatio-temporal modeling; action-guided reweighting and top-$\rho$ trajectory selection support complementary frame- and trajectory-level matching. Experiments on five FSAR benchmarks demonstrate strong gains on the motion-centric Something-Something benchmarks while maintaining competitive performance on more appearance-driven benchmarks and a favorable accuracy--efficiency trade-off.
