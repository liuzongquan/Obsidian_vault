---
title: "Beyond Primitive Bloat: High-Fidelity Gaussian Splatting via Coordinate-Convolution Neural Network"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2512.12898"
tags: ["高斯溅射", "坐标卷积网络", "新视角合成"]
---

# Beyond Primitive Bloat: High-Fidelity Gaussian Splatting via Coordinate-Convolution Neural Network

证明离散高斯表示存在指数扩展瓶颈，用坐标卷积网络在粗渲染上合成残差，多基准刷新保真度SOTA。

[阅读原文](https://arxiv.org/abs/2512.12898)

## 内容

arXiv:2512.12898v3 Announce Type: replace
Abstract: Gaussian Splatting (GS) has revolutionized Novel View Synthesis (NVS) with fast training and real-time rendering, yet pushing its fidelity to arbitrary high levels remains an open challenge. We theoretically explain this barrier by proving that discrete Gaussian representations require an exponentially increasing number of primitives to raise training PSNR, which inevitably triggers optimization issues and validation overfitting. To bypass this scaling limit without primitive bloat, we formulate detail recovery as a continuous neural field over coarse renderings and prove that monotonically reducing approximation risk to zero requires jointly leveraging low-fidelity signals, local neighborhood, and coordinate queries. Guided by this result, we augment splatted renderings with an existing Coordinate-Convolution Neural Network (CCNN) that jointly convolves rendered low-fidelity signals with 2D pixel coordinate queries to synthesize residuals. Integrating CCNN into five diverse Gaussian Splatting baselines establishes new state-of-the-art fidelity across NVS benchmarks while preserving real-time rendering speeds with minimal training and storage overhead. Beyond NVS, they also consistently boost performance of 1D/2D regression and 2D super-resolution tasks.
