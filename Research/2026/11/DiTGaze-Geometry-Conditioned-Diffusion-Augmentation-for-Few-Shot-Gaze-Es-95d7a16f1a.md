---
title: "DiTGaze: Geometry-Conditioned Diffusion Augmentation for Few-Shot Gaze Estimation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2511.11231"
tags: ["DiTGaze", "视线估计", "扩散增强"]
---

# DiTGaze: Geometry-Conditioned Diffusion Augmentation for Few-Shot Gaze Estimation

DiTGaze将3D高斯渲染改为几何条件扩散Transformer做视线数据增强，ETH-XGaze生成误差降4.1%，9张校准图时误差降0.73度。

[阅读原文](https://arxiv.org/abs/2511.11231)

## 内容

arXiv:2511.11231v2 Announce Type: replace-cross
Abstract: Accurate person-specific gaze estimation benefits from labeled user data, but collecting images that densely cover gaze directions is burdensome. We present DiTGaze, a calibration-efficient augmentation system that follows a two-stream 3D Gaussian Splatting backbone and reformulates its convolutional rendering stage as a geometry-conditioned latent Diffusion Transformer (DiT). A learnable projection and frozen VAE bridge rasterized Gaussian features to latent tokens, while timestep and identity/expression conditioning are integrated through Adaptive Layer Normalization. Intermediate yaw-pitch sampling densifies gaze supervision, and an orthogonality constraint reduces interference between gaze, pose, and expression. On ETH-XGaze, DiTGaze reduces generator-level gaze error by 4.1 percent relative to GazeGaussian. In our runs of the expanded downstream protocol, it ranks first at every calibration budget from one to nine real images; the repeated primary comparison at N = 9 reduces subject-level estimator error by 0.73 degrees and improves 14 of 15 identities (p < 0.001). These results connect the proposed generator changes to statistically supported few-shot personalization gains.
