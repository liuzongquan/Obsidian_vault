---
title: "UniCaMo: Unified Camera and Motion Control for Video Diffusion Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.00810"
tags: ["UniCaMo", "相机运动控制", "视频扩散"]
---

# UniCaMo: Unified Camera and Motion Control for Video Diffusion Models

论文提出UniCaMo统一框架，用3D轨迹构建运动一致噪声实现视频扩散模型的相机与物体运动联合控制，仅需轻量LoRA微调。

[阅读原文](https://arxiv.org/abs/2611.00810)

## 内容

arXiv:2611.00810v1 Announce Type: new
Abstract: We present \textbf{UniCaMo}, an unified framework for joint control of camera and object motion in image-and-text-to-video diffusion models. Given a reference image, text prompt, sparse 3D object trajectories, and a 3D camera trajectory, UniCaMo constructs motion-consistent input noise that directly encodes the desired motion. Our 3D-grounded noise construction combines reference-derived noise propagation with a spherical Gaussian noise representation for newly revealed regions, providing a simple and effective motion prior without requiring reconstruction of unseen scene geometry. UniCaMo requires no architectural modifications or dedicated control modules and can be adapted using lightweight LoRA fine-tuning with low training data volume. Experiments on standard controllable video generation benchmarks demonstrate state-of-the-art motion controllability and high visual quality with minimal inference overhead.
