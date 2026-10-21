---
title: "SplatFlux: Feed-Forward 4D Gaussian Reconstruction and Generation from Video Latents"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.28257"
tags: ["SplatFlux", "4D高斯", "视频重建"]
---

# SplatFlux: Feed-Forward 4D Gaussian Reconstruction and Generation from Video Latents

SplatFlux从视频潜空间前馈解码4D高斯，支持重建与条件生成。

[阅读原文](https://arxiv.org/abs/2610.28257)

## 内容

arXiv:2610.28257v1 Announce Type: new
Abstract: This work presents SplatFlux, a feed-forward latent-to-4DGS framework for both video-based 4D reconstruction and conditional 4D generation. Our key observation is that observed videos and conditionally generated content can be represented in the same pretrained video latent space, allowing both tasks to be formulated as latent-to-4DGS decoding. To construct compact and temporally coherent 4D scenes, SplatFlux introduces a static-dynamic decoupled 4D Gaussian representation that explicitly predicts dynamic probabilities for Gaussian primitives. This representation separates static scene structures from moving regions, enabling complete 4D scene construction in a feed-forward manner through static aggregation and dynamic motion interpolation. To learn static-dynamic decomposition and dynamic Gaussian motion without costly annotations, we further develop an auxiliary distillation strategy that provides pseudo dynamic masks and optical-flow cues. Extensive experiments across 3D and 4D reconstruction and generation demonstrate that SplatFlux achieves state-of-the-art performance.
