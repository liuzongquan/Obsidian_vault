---
title: "MotionX: Motion Deblurring through Exposure Decomposition"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00266"
tags: ["MotionX", "运动去模糊", "曝光分解"]
---

# MotionX: Motion Deblurring through Exposure Decomposition

提出MotionX，通过曝光分解从单张模糊图像估计中心时刻清晰图像。

[阅读原文](https://arxiv.org/abs/2612.00266)

## 内容

arXiv:2612.00266v1 Announce Type: cross
Abstract: A motion-blurred photograph records average appearance over an exposure, whereas deblurring asks what the scene looked like at its center. We present MotionX, which estimates both quantities from a single RGB image. At each pixel, it predicts a mean color and a positive piecewise function whose learned segment widths describe when appearance changes. Normalizing the function by its analytic integral gives it the predicted mean before clipping. Sharp subframes supervise values at individual times, and their averages supervise intervals of the same function. One backbone evaluation supplies all parameters for a single center-image readout. Among the five generative-prior methods compared, MotionX achieves the lowest DISTS on GoPro, HIDE, and RealBlur-R. On one NVIDIA RTX A6000, mean latency is 0.810 s on GoPro and 0.436 s on RealBlur-R, the lowest among six timed implementations. We also introduce BlurScope for controlled evaluation. There, reading the exposure center improves PSNR by 2.046 dB over the model's jointly trained RGB reference.
