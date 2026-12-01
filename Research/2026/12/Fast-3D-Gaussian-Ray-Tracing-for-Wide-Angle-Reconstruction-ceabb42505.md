---
title: "Fast 3D Gaussian Ray Tracing for Wide-Angle Reconstruction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40342"
tags: ["高斯射线追踪", "广角重建", "3DGS"]
---

# Fast 3D Gaussian Ray Tracing for Wide-Angle Reconstruction

提出首个性能匹配3DGS的高斯射线追踪器，系统评估广角鱼眼与全景重建，并发布新数据集。

[阅读原文](https://arxiv.org/abs/2611.40342)

## 内容

arXiv:2611.40342v1 Announce Type: new
Abstract: 3D Gaussian Splatting's rasterization enables fast, high-quality novel-view synthesis, but is poorly suited to wide-angle lenses. While Gaussian ray tracing natively supports arbitrary camera models, early methods were slower, leading prior work to adapt rasterization instead. In this work, we present the first Gaussian ray tracer to match the performance of the original 3DGS method and, building on this advance, revisit wide-angle Gaussian reconstruction through ray tracing. Our generic method surpasses state-of-the-art rasterizers specialized for wide-angle fisheye benchmarks while supporting arbitrary lens distortion models, and outperforms omnidirectional methods by training directly on unstitched dual-fisheye inputs. We further use it to systematically evaluate more complex lens distortion functions, and find that accounting for non-central parallax can substantially improve reconstruction in scenes with near-field occluders. To demonstrate this, we introduce a new dataset of seven circular fisheye scenes. Our results suggest that ray tracing is not only a natural fit, but also a practical solution for wide-angle Gaussian reconstruction. All code and data will be released upon publication.
