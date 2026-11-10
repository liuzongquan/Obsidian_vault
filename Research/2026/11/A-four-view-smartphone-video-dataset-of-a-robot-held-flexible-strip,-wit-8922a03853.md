---
title: "A four-view smartphone video dataset of a robot-held flexible strip, with camera poses and a 3D LaGSplat baseline"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.09959"
tags: ["LaGSplat", "多视角视频", "柔性物体"]
---

# A four-view smartphone video dataset of a robot-held flexible strip, with camera poses and a 3D LaGSplat baseline

发布四视角智能手机视频数据集记录机械臂驱动柔性条，提供相机位姿，并用LaGSplat取得26-33 dB留出视角渲染PSNR。

[阅读原文](https://arxiv.org/abs/2611.09959)

## 内容

arXiv:2611.09959v1 Announce Type: new
Abstract: This note describes a multi-view video dataset of a deformable object driven by a measured input, with the measured pose of every camera, and a first 3D result obtained on it with LaGSplat. LaGSplat learns from video a low-dimensional latent state that is both the generalized coordinate of a learned dissipative Lagrangian and the conditioning variable of a Gaussian Splatting decoder; fitting the decoder in 3D calls for synchronized multi-view footage, which the original paper only had from synthetic renderings. Here a robot arm moves a flexible strip by oscillating along a one-dimensional path, and four iPhones, three fixed and one handheld, film it for ten minutes. The videos are synchronized, the cameras are posed from the scene, and the position of the gripper is given per frame as the input of the system. LaGSplat fitted on this data with the gripper acceleration as a forcing term renders held-out views at 26 to 33 dB PSNR and runs as a real-time interactive demo in a web browser. Dataset, checkpoints and training code are public.
