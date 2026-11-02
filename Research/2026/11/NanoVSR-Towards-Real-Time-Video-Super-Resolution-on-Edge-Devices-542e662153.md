---
title: "NanoVSR: Towards Real-Time Video Super-Resolution on Edge Devices"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.10495"
tags: ["NanoVSR", "视频超分", "边缘设备"]
---

# NanoVSR: Towards Real-Time Video Super-Resolution on Edge Devices

提出面向边缘设备的全卷积视频超分NanoVSR，在Jetson Orin NX上以28.64 dB PSNR达27.2 FPS。

[阅读原文](https://arxiv.org/abs/2607.10495)

## 内容

arXiv:2607.10495v3 Announce Type: replace
Abstract: Recent Video Super-Resolution (VSR) methods rely heavily on transformers and explicit optical flow, creating computational overhead and custom operations that hinder deployment on hardware accelerators like TensorRT. To address this, we introduce NanoVSR, a scalable, fully convolutional architecture designed for resource-constrained edge devices. Using structural reparameterization, NanoVSR collapses into standard convolutions during inference, ensuring seamless hardware compatibility and negligible runtime overhead. Furthermore, despite lacking explicit motion compensation, it maintains competitive restoration quality by implicitly learning spatio-temporal alignments through progressive training. Evaluated on the REDS4 benchmark, NanoVSR demonstrates an exceptional balance between accuracy and computational efficiency, significantly improving the trade-off for compact architectures. Our NanoVSR-644k baseline yields 28.64 dB PSNR while delivering 27.2 FPS on the NVIDIA Jetson Orin NX 16GB (25W), offering massive speed gains over heavier models. The scaled NanoVSR-1.7M variant reaches 29.15 dB with a throughput of 19.58 FPS, providing superior, edge-optimized upscaling. Code is available at https://github.com/filippawlicki/nanovsr.
