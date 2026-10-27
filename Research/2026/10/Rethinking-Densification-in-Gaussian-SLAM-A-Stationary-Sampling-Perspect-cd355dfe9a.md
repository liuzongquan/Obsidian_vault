---
title: "Rethinking Densification in Gaussian SLAM: A Stationary Sampling Perspective"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2601.00705"
tags: ["TopoGS-SLAM", "高斯泼溅", "SLAM"]
---

# Rethinking Densification in Gaussian SLAM: A Stationary Sampling Perspective

提出TopoGS-SLAM，以稳态采样与有界拓扑解耦细化与容量增长，改善高斯SLAM的内存与吞吐。

[阅读原文](https://arxiv.org/abs/2601.00705)

## 内容

arXiv:2601.00705v5 Announce Type: replace
Abstract: Gaussian Splatting enables high-fidelity differentiable SLAM by representing scenes as anisotropic Gaussian primitives. Most systems rely on residual-driven densification, which couples refinement with representation growth: accuracy saturates at a moderate primitive count, yet memory grows throughout the trajectory, degrading throughput. We introduce TopoGS-SLAM, a stationary-sampling formulation that decouples refinement from capacity through coverage-triggered Gaussian initialization and bounded-topology optimization, turning mapping into a bounded-dimensional problem with stable scaling. On standard indoor benchmarks, TopoGS-SLAM matches or surpasses densification-based pipelines in localization and reconstruction accuracy while substantially improving memory scalability and throughput, showing that iterative topology mutation is not required for accurate Gaussian SLAM in bounded-area static indoor scenes with sufficient multi-view coverage. Additional details and resources are available at this URL: https://breeze1124.github.io/topogs-slam-project-page/
