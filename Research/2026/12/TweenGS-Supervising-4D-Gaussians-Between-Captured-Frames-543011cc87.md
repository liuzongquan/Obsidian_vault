---
title: "TweenGS: Supervising 4D Gaussians Between Captured Frames"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 71
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00762"
tags: ["TweenGS", "4D高斯", "帧间监督"]
---

# TweenGS: Supervising 4D Gaussians Between Captured Frames

TweenGS用帧间注意力插值加运动校正生成中间时刻监督，降低4D高斯在未观测时刻的重建误差。

[阅读原文](https://arxiv.org/abs/2612.00762)

## 内容

arXiv:2612.00762v1 Announce Type: new
Abstract: 4D Gaussian Splatting enables free-viewpoint, continuous-time reconstruction from multi-view video. However, its accuracy at unobserved timestamps remains below per-camera video frame interpolation for human performance. Yet, video frame interpolation cannot synthesize novel viewpoints. Motivated by this, we present $\textbf{TweenGS}$, which reduces reconstruction errors at inter-frame timestamps by leveraging inter-frame attention-based interpolation. To avoid interpolation errors from straight-line motion assumptions, we introduce $\textit{motion correction}$ which moves the pixels of the interpolated frames onto the curved paths implied by the four nearest captured frames. We then address insufficient temporal supervising using $\textit{midpoint supervision}$, fits the Gaussians of each interval to the corrected frames of every camera. Because the interpolator is needed only during training, the trained Gaussians render any viewpoint on their own. For playback, $\textit{opacity-ranked compression}$ keeps the most opaque Gaussians in a single file that a desktop GPU renders in real time. On Stage-Capture, TweenGS is more accurate than four other 4D scene representation methods at the training cameras and, on average, at held-out cameras, and is comparable to frame interpolation. On DNA-Rendering, its mean PSNR exceeds that of every method we evaluate. Project Page: https://jingong-chen.github.io/TweenGS/
