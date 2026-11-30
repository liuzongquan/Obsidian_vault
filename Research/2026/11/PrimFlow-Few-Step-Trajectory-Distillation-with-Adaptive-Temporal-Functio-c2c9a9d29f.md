---
title: "PrimFlow: Few-Step Trajectory Distillation with Adaptive Temporal Function Parameterization"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.27146"
tags: ["PrimFlow", "少步蒸馏", "时间函数参数化"]
---

# PrimFlow: Few-Step Trajectory Distillation with Adaptive Temporal Function Parameterization

提出用轻量辅助网络学习自适应时间函数的少步轨迹蒸馏方法PrimFlow，在多个骨干与2/4步设置上更优。

[阅读原文](https://arxiv.org/abs/2610.27146)

## 内容

arXiv:2610.27146v2 Announce Type: replace
Abstract: How to compress the hundreds of network evaluations required by diffusion and flow models to generate content into only a few steps while maintaining generation quality is an important concern in industry. Trajectory distillation enables a few-step model to fit the ODE trajectory obtained by integrating the teacher's multistep dynamics through a single backbone computation, providing an effective approach to few-step generation. Existing methods typically use temporal function parameterization (TFP), in which the backbone predicts parameters of a predefined temporal trajectory function. These designs generally express only trajectories with particular structures; even fully optimizing their learnable parameters does not guarantee an accurate fit to an arbitrary teacher trajectory. We introduce PrimFlow, which extracts shared latent features with one backbone forward pass and uses a lightweight auxiliary network conditioned on query time to learn an adaptive temporal function, relaxing this restriction. Text-to-image experiments on FLUX.2-Klein-base-9B and Qwen-Image-20B show better overall performance across multiple evaluation metrics, backbones, and 2/4 backbone-evaluation settings.
