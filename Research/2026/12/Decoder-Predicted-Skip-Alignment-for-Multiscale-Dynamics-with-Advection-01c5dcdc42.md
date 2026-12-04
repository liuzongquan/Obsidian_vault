---
title: "Decoder-Predicted Skip Alignment for Multiscale Dynamics with Advection"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04779"
tags: ["跳过连接", "湍流预测", "偏微分方程"]
---

# Decoder-Predicted Skip Alignment for Multiscale Dynamics with Advection

论文用解码器预测位移场对齐编码器特征，平流湍流预测的滚动误差最多降低4倍。

[阅读原文](https://arxiv.org/abs/2612.04779)

## 内容

arXiv:2612.04779v1 Announce Type: new
Abstract: A central challenge in learning the dynamics of turbulence is its multiscale nature: accurate prediction requires accounting for interactions across features of vastly different scales. Hierarchical multiresolution encoder-decoder architectures, such as convolutional U-Nets or Swin U-Nets, efficiently learn multiscale interactions by processing features at corresponding scale levels while maintaining a computational cost that scales linearly with system size. Skip connections transfer same-scale information from the encoder to the decoder. However, in time-dependent flows, advection transports structures between the input and prediction times. Encoder features derived from the input can therefore become spatially misaligned with decoder features used to reconstruct the future state. Because conventional skip connections fuse features at matching grid indices, this misalignment can hinder the transfer of relevant fine-scale information. We address this spatial mismatch directly by introducing decoder-predicted displacement fields that warp encoder feature maps, spatially aligning them with the decoder features before fusion through skip connections. We tested this proposed skip alignment on two 2D turbulent systems and one 3D system with advection across settings with single-state and multiple future-state predictions, as well as data-supervised and equation-supervised training. Skip alignment substantially reduces rollout error and enables efficient PDE training on Kolmogorov flow without data supervision. For data-supervised Kolmogorov flow forecasting, it reduces model rollout error by up to a factor of four, and an aligned model with 16 hidden channels outperforms an unaligned model with 64 channels.
Code for the skip-aligned models is available upon request.
