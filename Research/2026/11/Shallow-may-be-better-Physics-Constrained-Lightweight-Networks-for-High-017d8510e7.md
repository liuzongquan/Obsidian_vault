---
title: "Shallow may be better: Physics-Constrained Lightweight Networks for High-Throughput Particle Image Velocimetry"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28088"
tags: ["LIMA3", "粒子图像测速", "轻量网络"]
---

# Shallow may be better: Physics-Constrained Lightweight Networks for High-Throughput Particle Image Velocimetry

依PIV物理位移上界设计浅层网络LIMA3，589K参数匹配精度并大幅提升吞吐。

[阅读原文](https://arxiv.org/abs/2611.28088)

## 内容

arXiv:2611.28088v1 Announce Type: new
Abstract: Convolutional networks for optical flow typically adopt progressively deeper pyramidal encoders under the assumption that larger receptive fields improve motion estimation. For particle image velocimetry (PIV), however, tracer-particle displacement between frames is bounded by the acquisition geometry, allowing network depth to be derived from the physically admissible displacement rather than inherited from general-purpose architectures. Using a layer-by-layer analysis of spatial-support growth, we derive its explicit upper bound and show that deeper architectures substantially exceed the support required for PIV, compromising training stability, spatial resolution under particle loss, and inference efficiency. Based on this analysis, we develop LIMA3, a lightweight pyramidal displacement estimator with 589,000 trainable parameters. Across synthetic and experimental benchmarks, LIMA3 matches the accuracy of established learned and classical methods with at least an order of magnitude less memory and substantially higher throughput, while retaining the physically expected coarsening of spatial resolution as tracer information is lost. Its linear memory scaling enables megapixel processing within embedded memory budgets, such that LIMA3 can reach over 900 image pairs per second at $640\times480$~pixel on an RTX 5090 and 99 image pairs per second on an NVIDIA Jetson AGX Orin. The spatial-support analysis provides a transferable design principle for compact optical-flow architectures and bounded-window attention, offering an alternative to compressing oversized general-purpose networks and enabling efficient operation alongside image acquisition.
