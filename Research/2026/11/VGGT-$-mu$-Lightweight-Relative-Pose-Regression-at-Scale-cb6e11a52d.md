---
title: "VGGT-$\\mu$: Lightweight Relative Pose Regression at Scale"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 84
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36151"
tags: ["VGGT-μ", "相对位姿回归", "轻量重建"]
---

# VGGT-$\mu$: Lightweight Relative Pose Regression at Scale

VGGT-μ以1.2亿参数做前馈相对位姿回归，4秒重建1500帧且仅用9GiB显存。

[阅读原文](https://arxiv.org/abs/2611.36151)

## 内容

arXiv:2611.36151v1 Announce Type: new
Abstract: Estimating camera poses from a set of images is a core problem in 3D vision. Feed-forward reconstruction models, such as VGGT, tackle this problem by jointly predicting camera poses and depth maps in a single forward pass. While powerful, these models' runtime and memory requirements grow rapidly with the number of input images. In practice, many applications, such as visual localization and odometry, require only camera poses. Thus, we propose VGGT-$\mu$, a lightweight recurrent model that replaces feed-forward reconstruction with feed-forward pose regression, scaling to thousands of images thanks to low-resolution input, low parameter count, and no depth prediction. With only 120M parameters, VGGT-$\mu$ rivals its bigger brother, VGGT-$\Omega$, on pose benchmarks. Relying on relative pose regression, VGGT-$\mu$ handles disconnected view graphs while providing metric poses and information matrices for anisotropic pose averaging. For example, VGGT-$\mu$ reconstructs 1,500 frames in 4 seconds using 9 GiB of VRAM, whereas VGGT-$\Omega$ runs out of memory and $\pi^3$ is less accurate despite requiring 18 minutes and 79 GiB. Code and model weights at https://github.com/davnords/vggt-mu}{https://github.com/davnords/vggt-mu.
