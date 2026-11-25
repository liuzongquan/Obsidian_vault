---
title: "VG3R: Video Generation Model for Feed-Forward 3D Reconstruction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28520"
tags: ["VG3R", "3D重建", "视频生成"]
---

# VG3R: Video Generation Model for Feed-Forward 3D Reconstruction

论文提出 VG3R，把预训练视频生成模型改造为前馈3D重建模型，无需迭代去噪且速度快数倍。

[阅读原文](https://arxiv.org/abs/2611.28520)

## 内容

arXiv:2611.28520v2 Announce Type: replace
Abstract: Video generation models are widely used as 3D priors for novel view synthesis and 3D scene generation. Fine-tuned for perception, generation models also excel at dense prediction such as depth estimation. However, methods that apply video generation models to 3D reconstruction either predict depth without cameras or generate geometry and estimate cameras through many iterative denoising steps, which makes them slower. In this paper, we present $\textbf{VG3R}$, which turns a pretrained video generation model into a feed-forward 3D reconstruction model. Our key observation is that such a model already captures the depth and camera motion of a video, but not in the form required for reconstruction. We introduce two components: $\textit{clip-level shift prediction}$, which corrects depth distortion caused by the unknown shift in decoded inverse depth, and a $\textit{multi-layer camera head}$, which predicts per-frame cameras parameters by combining features across transformer blocks. Using Wan2.1 as its video backbone, VG3R reconstructs a scene and estimate the camera of every frame without iterative denoising. It achieves the lowest ATE and reconstruction errors among methods built on video generation models, runs about 4 and 14 times faster than Aether and Geo4D. VG3R also demonstrates competitive depth estimation and 3D reconstruction performance compared with geometry foundation models. Project page: https://github.com/KTH-RPL/VG3R
