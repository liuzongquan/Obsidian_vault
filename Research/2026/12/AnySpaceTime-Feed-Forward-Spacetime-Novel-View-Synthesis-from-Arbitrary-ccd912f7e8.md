---
title: "AnySpaceTime: Feed-Forward Spacetime Novel View Synthesis from Arbitrary Observations"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04781"
tags: ["AnySpaceTime", "时空新视角", "潜在前馈"]
---

# AnySpaceTime: Feed-Forward Spacetime Novel View Synthesis from Arbitrary Observations

AnySpaceTime统一潜在前馈框架，从任意位姿与时间戳观测合成时空新视角，无需固定相机布局或同步帧。

[阅读原文](https://arxiv.org/abs/2612.04781)

## 内容

arXiv:2612.04781v1 Announce Type: new
Abstract: Space-time novel view synthesis (NVS) aims to render dynamic scenes at arbitrary viewpoints and timestamps. However, existing feed-forward dynamic NVS methods predominantly rely on explicit 4D representations and are often tailored to specific capture setups (e.g., monocular videos or synchronized rigs), whereas latent-based method remains largely confined to static scenes. In this paper, we propose \textbf{AnySpaceTime}, a unified latent-based feed-forward framework jointly trained across diverse capture interfaces to synthesize novel views from arbitrary posed, timestamped observations. Our design stems from a key observation: under mixed-time inputs, a pretrained static NVS latent space preserves static scene structure and source-anchored dynamic states while exhibiting low-rank temporal variations. Retaining this pretrained backbone for strong 3D priors, we introduce a lightweight motion branch that factorizes target-time latent residuals into scene-shared motion bases and source-local coefficients, and render the updated latents from the target pose via a LoRA-adapted decoder. Trained solely with RGB supervision, AnySpaceTime requires no fixed camera layouts, synchronized or contiguous frames, or auxiliary annotations (e.g., depth, optical flow, or 3D motion). Across monocular, synchronous, and asynchronous multi-view benchmarks, a single unified model generalizes to unseen scenes and irregular observations, outperforming dynamic NVS baselines while preserving static NVS quality.
