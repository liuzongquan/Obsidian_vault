---
title: "ExQuery: Explicit Structured Query Priors for Temporal 3D Object Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.09527"
tags: ["ExQuery", "时序3D检测", "结构化查询"]
---

# ExQuery: Explicit Structured Query Priors for Temporal 3D Object Detection

提出显式结构化查询框架ExQuery，拆分语义与物理状态切片，nuScenes检测性能具竞争力。

[阅读原文](https://arxiv.org/abs/2611.09527)

## 内容

arXiv:2611.09527v1 Announce Type: new
Abstract: Sparse query-based 3D detectors commonly encode heterogeneous semantic, geometric, and motion information into unified latent queries, including when explicit 3D anchors are used. We introduce ExQuery, an explicit structured query framework for temporal 3D object detection. Each decoded query is organized into a shared semantic context slice and physical-state-specific slices for center, dimensions, orientation, and velocity. This structure is preserved from prior encoding to branch-specific regression and is reused to reconstruct temporal queries: predicted physical states are transformed by ego motion, classification scores form soft semantic priors, and the reconstructed query is fused with the stored latent instance feature through gated affine modulation. Experiments on the nuScenes benchmark show that our method achieves competitive detection performance, and ablation studies validate the effectiveness of our proposed modules.
